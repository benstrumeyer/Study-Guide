# Shell / Bash Cheatsheet

## The one screen

```bash
#!/usr/bin/env bash
set -euo pipefail                 # exit on error / unset var / pipe failure — always on

# ---- quoting: the #1 source of bugs ----
name="Ben Strumeyer"
echo $name                        # WRONG: word-splits -> "Ben" "Strumeyer" as 2 args
echo "$name"                      # RIGHT: always double-quote expansions
for f in *.txt; do echo "$f"; done   # glob unquoted (must expand), var quoted

# ---- expansions ----
echo "${name}"                    # parameter expansion
echo "${name:-default}"           # use default if unset/empty
echo "${name:?must be set}"       # error out if unset
echo "$(date +%F)"                # command substitution
echo "$((2 + 3 * 4))"             # arithmetic
echo file{1,2,3}.txt              # brace expansion -> file1.txt file2.txt file3.txt
echo *.md **/*.md                 # glob (globstar needs: shopt -s globstar)

# ---- conditionals ----
[[ -f "$f" && -r "$f" ]] && echo "readable file"   # [[ ]] is bash-native, prefer over [ ]
[[ "$x" == prod* ]] && echo "matches glob pattern"
if (( count > 0 )); then echo "nonzero"; fi         # (( )) for arithmetic tests

# ---- loops & functions ----
for i in {1..3}; do echo "$i"; done
while read -r line; do echo "$line"; done < file.txt
greet() { local name="$1"; echo "hi, $name"; }       # local scopes the var to the function
greet "Ben"; echo "exit code: $?"

# ---- arrays ----
arr=(one two "three four")
echo "${arr[1]}"                  # -> two
echo "${arr[@]}"                  # all elements, each preserved
echo "${#arr[@]}"                 # length

# ---- pipes, redirection, process substitution ----
grep -c error app.log > count.txt         # stdout to file
cmd 2>&1 | tee log.txt                    # merge stderr into stdout, tee to file+screen
diff <(sort a.txt) <(sort b.txt)          # process substitution: treat cmd output as a file

# ---- the toolbelt ----
grep -rn "TODO" src/                      # recursive, line numbers
sed -n '2,4p' file.txt                    # print lines 2-4
awk -F, '{print $1}' data.csv             # field 1, comma-delimited
find . -name "*.log" -mtime +7 -delete    # find + act, no ls-parsing needed
echo *.log | xargs -I{} mv {} archive/    # or: find ... -print0 | xargs -0 ...
sort -k2 -n file.txt | uniq -c            # sort by field 2 numeric, count dupes
cut -d: -f1 /etc/passwd                   # field 1, colon-delimited
jq '.items[] | .name' data.json           # pull a field out of JSON
```

**Three answers that separate senior from junior:** unquoted `$var` undergoes word-splitting and glob expansion, so `rm $file` can silently delete the wrong thing or explode into multiple args — quote by default, unquote only when you deliberately want splitting; a pipeline runs each stage in a **subshell**, so `cmd | while read x; do count=$((count+1)); done` leaves the outer `count` untouched — use `set -o pipefail` to catch failures mid-pipe, and process substitution or `shopt -s lastpipe` when you need the loop's side effects to survive; and `set -euo pipefail` is not a magic safety net — `-e` doesn't fire inside `if`/`&&`/`||` conditions or command substitutions, so real scripts still need explicit exit-code checks at the points that matter.

---

*Full reference below.*

## Quoting rules

| Form | Behavior |
|---|---|
| `"$var"` | expand var, no word-splitting, no glob expansion — default choice |
| `$var` | expand, then word-split and glob-expand the result — rarely what you want |
| `'literal'` | nothing expands, not even `$var` |
| `"it's a $var"` | double quotes still expand `$var`, `` ` `` , `$()`, `$(())` |
| `$'...'` | ANSI-C quoting — interprets `\n`, `\t` escapes |

## Expansions

```bash
${var}                # basic
${var:-default}       # default if unset or empty (doesn't assign)
${var:=default}       # default AND assign
${var:?msg}           # error and exit if unset/empty
${var:+alt}           # alt value if var IS set
${#var}                # length of string
${var#prefix}         # remove shortest matching prefix
${var##prefix}        # remove longest matching prefix
${var%suffix}         # remove shortest matching suffix
${var%%suffix}        # remove longest matching suffix
${var/old/new}        # replace first match
${var//old/new}       # replace all matches
${var^^} ${var,,}     # uppercase / lowercase all

$(command)            # command substitution (preferred over `backticks`)
$((1 + 2))             # arithmetic expansion
$((n++))               # arithmetic side effects work too

echo {a,b,c}           # brace list -> a b c
echo {1..5}             # brace range -> 1 2 3 4 5
echo {01..05}           # zero-padded -> 01 02 03 04 05

*        # any chars, not dotfiles      ?        # one char
[abc]    # char class                   [!abc]   # negated class
**       # recursive glob (needs: shopt -s globstar)
```

## Test / conditionals

```bash
[[ -f path ]]   # regular file exists      [[ -d path ]]   # directory exists
[[ -e path ]]   # exists (any type)        [[ -L path ]]   # symlink
[[ -r/-w/-x ]]  # readable/writable/executable
[[ -z "$s" ]]   # empty string             [[ -n "$s" ]]   # nonempty string
[[ "$a" == "$b" ]]                          [[ "$a" != "$b" ]]
[[ "$a" == pattern* ]]                      # glob match (only inside [[ ]])
[[ "$a" =~ ^[0-9]+$ ]]                      # regex match, captures in ${BASH_REMATCH[@]}
[[ "$a" && "$b" ]]                          # -a/-o are deprecated; use && / ||

(( a > b ))         # arithmetic comparison
(( a == b ))        # note: single = inside (( )) also works for comparison
```

Prefer `[[ ]]` (bash builtin, no word-splitting surprises, supports `&&`/`||`/regex) over POSIX `[ ]`. Use `(( ))` for numeric comparisons — `[[ 10 > 9 ]]` is a *string* compare and gives the wrong answer.

## Loops

```bash
for f in *.txt; do echo "$f"; done
for i in {1..10}; do echo "$i"; done
for ((i = 0; i < 10; i++)); do echo "$i"; done

while [[ -f lockfile ]]; do sleep 1; done
while read -r line; do echo "$line"; done < file.txt   # -r: don't mangle backslashes
until (( n >= 5 )); do ((n++)); done

break; continue          # standard loop control
```

## Functions

```bash
greet() {
  local name="$1"          # local: scope to function, don't leak to caller
  local greeting="${2:-hi}"
  echo "$greeting, $name"
  return 0                 # exit codes only: 0-255, use echo/stdout for real return values
}
result=$(greet "Ben" "hey")   # capture output via command substitution
```

`$1 $2 ...` positional args, `$@` all args (quote as `"$@"` to preserve boundaries), `$#` arg count, `$0` script name.

## Arrays

```bash
arr=(one two three)
arr+=(four)                    # append
echo "${arr[0]}"                # index
echo "${arr[@]}"                # all elements as separate words
echo "${arr[*]}"                # all elements as one string (IFS-joined)
echo "${#arr[@]}"                # length
for x in "${arr[@]}"; do echo "$x"; done   # always quote "${arr[@]}" in loops

declare -A map=( [a]=1 [b]=2 )   # associative array
echo "${map[a]}"                  # -> 1
for k in "${!map[@]}"; do echo "$k=${map[$k]}"; done
```

## Exit codes & set -euo pipefail

```bash
set -e            # exit immediately on any command's nonzero exit
set -u            # error on unset variable reference
set -o pipefail   # a pipeline's exit code is the rightmost FAILING command, not just the last
set -x            # print each command before running it (debug trace)

command; echo "$?"        # $? = last command's exit status (0 = success)
grep -q pattern file || echo "not found"   # || runs only on nonzero exit
mkdir dir && cd dir                          # && runs only on success
```

`-e` does NOT fire for commands that are part of a condition (`if cmd`, `cmd && x`, `cmd || x`), or inside `$(cmd)` used as an assignment target in some contexts. Don't rely on it blindly — check exit codes explicitly where it matters.

## Redirection & file descriptors

```bash
cmd > file          # stdout to file (truncate)
cmd >> file         # stdout to file (append)
cmd 2> file          # stderr to file
cmd > file 2>&1      # both to same file (order matters: 2>&1 AFTER the > file)
cmd &> file          # bash shorthand for both
cmd < file           # stdin from file
cmd 2>/dev/null      # discard stderr
exec 3< file         # open fd 3 for reading; read it with: read -u 3 line
```

## Pipes & process substitution

```bash
cmd1 | cmd2 | cmd3                     # stdout of each feeds stdin of next
diff <(sort a.txt) <(sort b.txt)       # process substitution: fake file from a command's output
cmd > >(tee out.log)                    # output substitution
```

## Subshells vs current shell

```bash
( cd /tmp && ls )        # runs in a subshell — cwd change doesn't affect the parent
count=0
cat file | while read -r line; do ((count++)); done   # WRONG: pipeline runs in a subshell, count stays 0
while read -r line; do ((count++)); done < file        # RIGHT: input redirection, no subshell
shopt -s lastpipe                                        # alt fix: last pipe stage runs in current shell
```

## grep

```bash
grep -n "pattern" file          # line numbers
grep -r "pattern" dir/          # recursive
grep -i "pattern" file          # case-insensitive
grep -v "pattern" file          # invert match
grep -E "a|b" file              # extended regex (alternation, +, ?)
grep -c "pattern" file          # count matching lines
grep -l "pattern" *.txt         # just filenames that match
```

## sed

```bash
sed -n '2,5p' file              # print lines 2-5 only (-n suppresses default print)
sed 's/foo/bar/' file           # replace first match per line
sed 's/foo/bar/g' file          # replace all matches per line
sed -i 's/foo/bar/g' file       # edit in place (macOS needs: sed -i '' ...)
sed '/^#/d' file                 # delete comment lines
```

## awk

```bash
awk '{print $1}' file                  # first whitespace-delimited field
awk -F, '{print $2}' file.csv          # custom delimiter
awk '{sum += $1} END {print sum}' f    # accumulate across lines
awk '$3 > 100 {print $1}' file         # filter by field value
awk 'NR==2' file                        # print line 2 by record number
```

## find + xargs

```bash
find . -name "*.log"                       # by name
find . -type f -mtime +7                   # files modified more than 7 days ago
find . -type d -empty                      # empty directories
find . -name "*.tmp" -delete               # find + delete
find . -name "*.log" -print0 | xargs -0 rm  # -print0/-0: safe with spaces/newlines in names
find . -name "*.js" -exec grep -l "TODO" {} \;   # run a command per match
```

## sort / cut / uniq

```bash
sort file                        # lexicographic
sort -n file                     # numeric
sort -k2 -t: file                # sort by 2nd field, colon-delimited
sort -r file                     # reverse
sort file | uniq                 # dedupe (input must be sorted first)
sort file | uniq -c              # count occurrences
cut -d, -f1,3 file.csv           # fields 1 and 3
cut -c1-5 file                   # characters 1-5
```

## jq

```bash
jq '.name' data.json                    # extract a field
jq '.items[]' data.json                 # iterate an array
jq -r '.name' data.json                 # -r: raw string, no quotes
jq '.items | length' data.json          # array length
jq '.items[] | select(.active)' data.json   # filter
curl -s api.example.com | jq '.data[].id'   # pipe from a real command
```

## Gotchas

- **Unquoted variables word-split and glob-expand.** `rm $file` where `$file="a b.txt"` tries to remove two files named `a` and `b.txt`. Quote everything: `rm "$file"`.
- **Never parse `ls` output.** Filenames can contain spaces, newlines, and glob characters. Use globs (`for f in *.txt`) or `find ... -print0 | xargs -0`.
- **Pipelines run each stage in a subshell.** Variables set inside a `| while read` loop vanish when the pipe ends. Redirect input instead (`< file`) or use `shopt -s lastpipe`.
- **`pipefail` changes what "failure" means.** Without it, `false | true` exits 0 (only the last command's status counts). With `set -o pipefail`, it exits nonzero if *any* stage failed.
- **`$(cmd)` strips trailing newlines**, but not embedded ones — a multi-line command output stored in a variable still needs quoting to print correctly.
- **`[[ ]]` is bash-only**; scripts starting `#!/bin/sh` may run under dash/POSIX sh where only `[ ]` and no arrays exist. Match the shebang to the features you use.
- **`local` return values don't propagate through the return code.** `local x=$(false)` reports success — `$?` is `local`'s exit status, not the command's. Split the assignment: `local x; x=$(false)` if you need to check.
