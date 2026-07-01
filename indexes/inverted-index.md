---
title: Inverted Index Internals (Full-Text Search)
type: note
status: canonical
created: 2026-06-14
tags:
  - type/note
  - topic/data-structures
  - topic/search
---

# Inverted Index Internals

A full-text search index maps from **terms** (words or tokens) to **posting lists** (sorted lists of document IDs, and optionally positions within documents). This structure is the backbone of Elasticsearch, Lucene, Solr, and Postgres full-text search.

## Tokenization Pipeline

Before any term enters the index, raw text passes through an **analysis chain**. The chain is a pipeline of functions:

`Analyzer::Analyze(field_name, text, token_stream)` is the entry point. It first calls `CharFilter::Filter(text)` which normalizes characters — stripping HTML tags, expanding ligatures, mapping smart quotes to ASCII quotes. The output goes to `Tokenizer::Tokenize(filtered_text, token_stream)`, which splits the text into raw tokens. A `StandardTokenizer` splits on Unicode whitespace and punctuation boundaries using rules derived from the Unicode standard's `Unicode::IsWordChar(codepoint)`. A `WhitespaceTokenizer` splits only on `char::is_whitespace(c)`. An `EdgeNGramTokenizer` emits prefixes of each token (for prefix autocomplete).

The token stream then passes through zero or more **TokenFilters** in sequence: `LowercaseFilter::Filter(token_stream)` calls `Unicode::ToLower(token)` on each token. `StopFilter::Filter(token_stream, stopword_set)` calls `StopwordSet::Contains(token)` and drops matching tokens. `SnowballStemmer::Filter(token_stream)` calls the language-specific `Stemmer::Stem(token)` which applies algorithmic suffix-stripping rules to reduce words to their stem forms.

The final output is a stream of `(term, position, start_offset, end_offset)` tuples.

## Posting Lists

A **posting list** for term T is a sorted array of **postings**, where each posting is at minimum a document ID and may also include:

- **Term frequency** — how many times T appears in the document
- **Position list** — the list of positions within the document where T appears, enabling phrase queries
- **Payload** — arbitrary bytes attached to each position

Posting lists are stored compressed. The document IDs are stored as **delta-encoded varints**: instead of storing raw doc IDs [7, 42, 100], the deltas [7, 35, 58] are stored, and each delta is encoded as a variable-length integer via `VarInt::Encode(delta, output)`. Positions within a document are also delta-encoded relative to the previous position.

Lucene uses additional compression: **Frame Of Reference (FOR)** encoding packs a block of 128 delta-encoded integers into the minimum number of bits required to represent the largest value in the block, via `ForEncoder::Encode(block[128], output)`. **SIMD-BitPacking** accelerates this on modern CPUs.

## Building the Index (Indexing Path)

In Lucene, documents are first accumulated in an in-memory **IndexWriter** buffer, similar to an LSM MemTable.

`IndexWriter::AddDocument(document)` calls `DocumentsWriter::UpdateDocument(document, analyzer)`. This calls the analysis chain described above for each indexed field, producing a `(term → [(doc_id, position),...])` map stored in `TermsHash` — an in-memory hash of `BytesRefHash` buckets, one per term, each containing a growing `PostingsArray`.

`PostingsArray::AddPosting(doc_id, freq, positions)` appends to per-term byte slices backed by a `ByteBlockPool`, which allocates large chunks (`ByteBlockPool::AllocSlice`) and hands out sub-slices to each term's posting data stream.

When the in-memory buffer exceeds its RAM budget (`IndexWriterConfig::setRAMBufferSizeMB`), `DocumentsWriter::Flush()` is called. This calls `TermsHashPerField::Flush(termsWriter, state)` for each field, which sorts all terms in the hash via `BytesRefArray::sort(comparator)` and iterates them in order. For each term, the postings data is finalized: `PostingsConsumer::FinishDoc()` and `TermConsumer::Finish()` write the compressed posting list to disk via `BlockTreeTermsWriter`, which builds a B-Tree-like structure over the sorted terms (the **terms dictionary**) mapping each term to its posting list's file offset and length.

The result is a **Lucene segment** — an immutable set of files including the terms dictionary (`.tim`/`.tip`), the posting lists file (`.doc`, `.pos`, `.pay`), stored fields (`.fdt`/`.fdx`), and norms (`.nvd`/`.nvm`).

## The Query Path

`IndexSearcher::Search(query, n)` is the entry point. The query is first passed to `IndexSearcher::Rewrite(query)` which expands query-time constructs (e.g., a `WildcardQuery` is rewritten into a `BooleanQuery` of `TermQuery` alternatives found by iterating the terms dictionary).

For a simple `TermQuery(field, term)`, `TermQuery::createWeight(searcher, scoreMode, boost)` is called, producing a `TermWeight`. When `TermWeight::Scorer(context)` is called for each segment, it calls `TermsEnum::SeekExact(term)` on the segment's terms dictionary reader. This does a B-Tree lookup in the `.tim` file to find the term's metadata, then `PostingsReader::PostingsEnum(termsEnum, flags)` opens an iterator over the compressed posting list.

The `PostingsEnum::nextDoc()` function reads the next document ID by decoding the next delta-varint pair from the posting list file via `DataInput::readVInt()` and adding it to the running doc ID. For phrase queries, `ExactPhraseScorer` additionally calls `PostingsEnum::nextPosition()` on each term's posting list simultaneously, advancing them in lockstep to find positions that satisfy the phrase constraint.

Scoring is computed via `Similarity::computeNorm` and `BM25Similarity::score(freq, norm)`. BM25 computes score = IDF * (freq * (k1+1)) / (freq + k1 * (1 - b + b * fieldLength / avgFieldLength)). IDF is precomputed from `TermStatistics::docFreq` and `CollectionStatistics::maxDoc` via `BM25Similarity::idf(docFreq, docCount)`.

## Segment Merging

Just as LSM Trees compact SSTables, Lucene merges segments. `MergePolicy::findMerges(mergeSource, segmentInfos)` — typically `TieredMergePolicy::findMerges` — groups segments by size tier and returns a set of `OneMerge` candidates. `IndexWriter::Merge(merge)` opens `MergeReader` iterators over each segment's documents, calls `SegmentMerger::Merge()` which iterates all live doc IDs (consulting the deletion bitset `Bits::get(doc_id)`) and writes merged fields, norms, and posting lists into a new segment.

Posting list merging is done by `FreqProxTermsWriter::merge(mergeState)`, which opens a `MultiTermsEnum` across all segments' terms dictionaries and does a k-way merge (exactly like LSM compaction's MergingIterator) to produce a single sorted term sequence with merged, re-compressed posting lists.
