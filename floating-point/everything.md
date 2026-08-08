Floating Point. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/floating-point/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/floating-point/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/floating-point/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/floating-point/high-level-lesson.md)
5. [Binary Fractions](https://github.com/benstrumeyer/Study-Guide/blob/main/floating-point/lessons/L01-binary-fractions.md)
6. [Scientific Notation Base2](https://github.com/benstrumeyer/Study-Guide/blob/main/floating-point/lessons/L02-scientific-notation-base2.md)
7. [Ieee754 Bit Layout](https://github.com/benstrumeyer/Study-Guide/blob/main/floating-point/lessons/L03-ieee754-bit-layout.md)
8. [Why Point One Plus Point Two](https://github.com/benstrumeyer/Study-Guide/blob/main/floating-point/lessons/L04-why-point-one-plus-point-two.md)
9. [Ulps And Machine Epsilon](https://github.com/benstrumeyer/Study-Guide/blob/main/floating-point/lessons/L05-ulps-and-machine-epsilon.md)
10. [Special Values And Subnormals](https://github.com/benstrumeyer/Study-Guide/blob/main/floating-point/lessons/L06-special-values-and-subnormals.md)
11. [Rounding Modes](https://github.com/benstrumeyer/Study-Guide/blob/main/floating-point/lessons/L07-rounding-modes.md)
12. [Catastrophic Cancellation](https://github.com/benstrumeyer/Study-Guide/blob/main/floating-point/lessons/L08-catastrophic-cancellation.md)
13. [Safe Comparison And Money](https://github.com/benstrumeyer/Study-Guide/blob/main/floating-point/lessons/L09-safe-comparison-and-money.md)
14. [Precision As Design Decision](https://github.com/benstrumeyer/Study-Guide/blob/main/floating-point/lessons/L10-precision-as-design-decision.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/floating-point/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/floating-point/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/floating-point/dictionary.md)


Part 1. Index.

Floating Point, The Route Up.

Ten rungs from "0.1 + 0.2 looks broken" to architect level judgment about number representation.

Rubric Concepts Dictionary High Level Lesson

Lessons.


Part 2. Rubric.

Floating Point, Rate Yourself 1 10.

Read each level top to bottom. Your level is the highest one where every descriptor is true of you without looking anything up.

Level 1, Binary Fractions.
You know computers store numbers in binary, but you assume decimals like 0.1 store exactly.
You have seen (or a weird tail) and it felt like a bug in the language.
You could not write 0.5 or 0.25 as a binary fraction on paper.

Level 2, Knows the Layout Exists.
You can write simple values like 0.5, 0.75, 0.1 as binary fractions on paper and can say which terminate and which repeat.
You know a float is stored as sign + exponent + mantissa, though you could not decode raw bits by hand.
You can explain in one sentence why 0.1 cannot be stored exactly in binary.

Level 3, Can Decode Bits.
You can decode a float64 (or float32) from its raw bits by hand: extract sign, apply the exponent bias, restore the implicit leading 1.
You know float64 is 1 + 11 + 52 bits and float32 is 1 + 8 + 23 bits.
You can explain scientific notation in base 2 and why normalization makes the leading 1 free.

Level 4, Explains the Classic Bug.
You can walk someone through exactly why at the bit level: two rounded operands, a rounded sum, and a third rounding for the literal.
You know every finite float is exact, the error happens at conversion and at each operation, not "floats are fuzzy."
You can predict which decimal literals round trip exactly (powers of two and their sums) and which do not.

Level 5, Fluent with ULPs and Epsilon.
You can state machine epsilon for float64 (2 52) and say what it means: the gap between 1 and the next float.
You can explain that floats are not evenly spaced, the ULP doubles every binade, and what that means for large numbers.
Given a magnitude, you can estimate the absolute spacing of representable values near it.

Level 6, Knows the Edge Zoo.
You can explain NaN (and why ), ±Infinity, ±0 (and where the sign of zero is observable), and subnormals, including why subnormals exist (gradual underflow).
You know which operations produce each special value (0/0, 1/0, overflow, underflow) without running them.
You can name the default rounding mode (round to nearest, ties to even) and say why ties to even beats ties away from zero.

Level 7, Reasons About Error Propagation.
You can spot catastrophic cancellation in a formula (subtracting nearby quantities) and rewrite it into a stable form (e.g. the quadratic formula, vs ).
You know summation order matters and can explain why Kahan/pairwise summation beats naive left to right.
You can bound the relative error of a single correctly rounded operation (half an ULP) and reason about how errors compound.

Level 8, Compares Floats Correctly.
You know when on floats is safe (integer valued results in range, values copied not computed, comparison against a sentinel) and use it deliberately.
You can write a correct approximate comparison combining relative and absolute tolerance, and explain why a bare fails for both huge and tiny values.
You can articulate why "never compare floats with ==" is a myth and where the myth goes wrong.

Level 9, Chooses Number Representations.
You reflexively keep money out of binary floats: cents as integers, BigInt, or a decimal type, and you can justify which for a given system.
You know Number.MAX SAFE INTEGER is 2 53 1, why exactly 2 53 is the cliff, and what silently happens past it (e.g. JSON ids getting corrupted).
You can design an API/database schema for exact quantities and defend the choice in review.

Level 10, Architect Level Judgment.
You can choose among float64, float32, float16, and bfloat16 for an ML or numerics workload and explain the range vs precision trade (bfloat16 keeps float32's exponent, trades mantissa).
You can explain mixed precision training at a systems level: where low precision is safe, where accumulation must stay wide, and why loss scaling exists for float16 but not usually bfloat16.
You have read (or could accurately summarize) Goldberg's "What Every Computer Scientist Should Know About Floating Point Arithmetic" and can apply its error analysis to real code.
Colleagues bring you numeric bugs, and your first three hypotheses are usually right.


Part 3. Concepts.

Floating Point, The Route Up.

Ten rungs from "0.1 + 0.2 looks broken" to architect level judgment about number representation. Each rung assumes only the rungs below it. Canon: Goldberg, What Every Computer Scientist Should Know About Floating Point Arithmetic.

Rung 1, Binary Fractions.

Concepts: place value in base 2 to the right of the point; converting decimal fractions to binary by repeated doubling; which fractions terminate in binary (denominator a power of 2) and which repeat forever (0.1 = 0.0001100110011.₂); the core fact that most decimal literals cannot be stored exactly.

Handle: 0.1 is to binary what 1/3 is to decimal, a repeating fraction that has to be cut off somewhere.

Lesson: L01, Binary Fractions

Rung 2, Scientific Notation in Base 2.

Concepts: normalized scientific notation (±1.f no 2 e); sign / exponent / significand as the three things any float must store; the implicit leading 1; why normalization makes representations unique; fixed point vs floating point and why floating wins for range.

Handle: A float is just binary scientific notation frozen into a fixed number of bits.

Lesson: L02, Scientific Notation in Base 2

Rung 3, The IEEE 754 Bit Layout.

Concepts: float64 = 1 sign + 11 exponent + 52 mantissa bits; float32 = 1 + 8 + 23; exponent bias (1023 / 127) and why bias beats two's complement for comparison; decoding a float from raw hex by hand; worked bit level example (decode 0x3FE0000000000000 becomes 0.5, encode 6.25); reserved exponent patterns (all zeros, all ones) foreshadowing specials.

Handle: Sign bit, biased exponent, fraction, read left to right, add the invisible leading 1, done.

Lesson: L03, The IEEE 754 Bit Layout

Rung 4, Why 0.1 + 0.2!== 0.3.

Concepts: the exact bit patterns stored for 0.1, 0.2, and 0.3; three separate roundings (two literals, one addition) versus one (the 0.3 literal); the sum landing one ULP above the stored 0.3; every finite float is an exact rational, error lives in conversions and operations, not in the numbers; round tripping and why 17 significant digits always round trip float64.

Handle: Floats aren't fuzzy, every float is exact; it's the conversions and operations that round.

Lesson: L04, Why 0.1 + 0.2 Is Not 0.3

Rung 5, ULPs and Machine Epsilon.

Concepts: unit in the last place (ULP) as the gap between adjacent floats; machine epsilon (2 52 for float64, Number.EPSILON) as the ULP at 1.0; binades, spacing doubles at every power of 2; absolute vs relative error; spacing at 2 52 is exactly 1 (integers start skipping); 15 17 significant decimal digits for float64.

Handle: Floats are a ruler whose tick marks stretch: twice as far apart every time you cross a power of two.

Lesson: L05, ULPs and Machine Epsilon

Rung 6, The Edge Zoo: Specials and Subnormals.

Concepts: the reserved exponent patterns from Rung 3 cashed out, ±Infinity (all ones exponent, zero mantissa), NaN (all ones exponent, nonzero mantissa), quiet vs signaling NaN, why NaN!== NaN; ±0, where signed zero is observable (1/ 0 = Infinity), and why it exists; subnormals (denormals): all zeros exponent, no implicit 1, gradual underflow filling the gap around zero; overflow and underflow behavior; the subnormal performance cliff.

Handle: The two reserved exponent patterns buy you an entire zoo: infinities, NaNs, signed zero, and a gentle ramp down to nothing.

Lesson: L06, Special Values and Subnormals

Rung 7, Rounding Modes and Correct Rounding.

Concepts: the four IEEE 754 rounding modes (nearest ties to even, toward zero, toward +∞, toward ∞); why ties to even avoids statistical drift; correctly rounded basic operations, +, no, ÷, sqrt are as if computed exactly then rounded; the half ULP error bound per operation; guard/round/sticky bits as the mechanism; double rounding as a hazard; why transcendental functions (sin, exp) are not guaranteed correctly rounded.

Handle: IEEE promises each basic operation is the infinitely precise answer, rounded once, half a ULP of error, never more.

Lesson: L07, Rounding Modes and Correct Rounding

Rung 8, Catastrophic Cancellation and Error Propagation.

Concepts: benign vs catastrophic cancellation, subtracting nearby values promotes old rounding error to relative prominence; classic cases and stable rewrites: the quadratic formula, x² y² vs (x+y)(x y), variance via the naive sum of squares formula; error accumulation in loops; summation order, pairwise summation, Kahan compensated summation; why floating addition is not associative and what that means for parallelism and reproducibility.

Handle: Subtraction doesn't create error, it strips away the correct digits and leaves the old error wearing the crown.

Lesson: L08, Catastrophic Cancellation

Rung 9, Comparing Floats and Exact Domains.

Concepts: when === is safe (values assigned not computed, integer arithmetic within range, sentinel checks); why bare absolute epsilon fails at both scale extremes; combined relative + absolute tolerance comparison; ULP distance comparison; exact integer arithmetic in floats up to 2 53, Number.MAX SAFE INTEGER and the 2 53 cliff (JSON ids, database keys); money: cents as integers, BigInt, decimal types (arbitrary precision decimal libraries, SQL DECIMAL/NUMERIC) and how to pick; keeping exactness at system boundaries (APIs, schemas, serialization).

Handle: Floats hold every integer up to 2 53 exactly, inside that fence compare with ==; outside it, or with money, change representations, not tolerances.

Lesson: L09, Safe Comparison, Safe Integers, and Money

Rung 10, Precision as a Design Decision.

Concepts: the format zoo compared, float64, float32, float16 (IEEE binary16), bfloat16 (float32's 8 bit exponent, 7 bit mantissa): range vs precision trade; why ML training tolerates low precision but demands range (gradients), making bfloat16 the training workhorse; mixed precision training, low precision multiply, wide accumulate, master weights in float32; loss scaling for float16 and why bfloat16 mostly skips it; non associativity and run to run reproducibility on GPUs; picking a representation per workload (simulation vs graphics vs ML vs finance); Goldberg's paper as the canon and how to apply its error analysis in review.

Handle: Precision is a budget: spend mantissa bits where errors compound, spend exponent bits where magnitudes swing, and write the choice down.

Lesson: L10, Precision as a Design Decision


Part 4. High Level Lesson.

Floating Point, The High Level Lesson: One Idea, Ten Superpowers.

This is the whole ladder in one self contained file, written for the ear. You should be able to listen to any Part cold, with nothing else open, and come away holding the rung's core mental model, the mechanism underneath it, one worked example you can replay in your head, and a few self quiz questions to test yourself against. The ten Parts mirror the ten rungs of the concepts ladder, and they build strictly: binary fractions before bit layout, bit layout before the famous 0.1 plus 0.2 bug, spacing and rounding before cancellation, and everything before the architect level judgment call of picking a representation.

The one idea underneath all of it: a computer stores a real number by choosing the closest value it can build out of a fixed number of powers of two, and then it never tells you it rounded. Everything else in this guide is a consequence of that one compromise, which fractions survive it exactly, how the rounding gets encoded in bits, why two numbers that look equal on paper compare unequal in code, how error grows or shrinks depending on what you do next, and when the right answer is to stop using floats at all.

Canon on the shelf: David Goldberg's 1991 paper, What Every Computer Scientist Should Know About Floating Point Arithmetic, still the deepest, most quoted treatment of this material, and the paper every serious numerics discussion eventually cites.

Part 1, The Repeating Fraction (binary fractions and why most decimals don't fit).

The Handle: zero point one is to binary what one third is to decimal, a repeating fraction that has to be cut off somewhere.

Start with a fact you already trust: one third, written in decimal, is zero point three repeating, forever. Not a calculator glitch, a structural fact about the number three and the number ten. Decimal happens to write halves, quarters, fifths, and tenths cleanly, but thirds, sixths, and sevenths never terminate no matter how many digits you're willing to write.

Binary has exactly the same disease, just with a different guest list. Binary is completely comfortable with one half, one quarter, one eighth, any fraction whose denominator is a pure power of two, because those are literally what its place values are built from. Ask binary to write down one tenth, though, which is what the decimal literal zero point one means, and it behaves exactly like decimal trying to write one third: an infinite repeating pattern, zero zero one one, forever.

The rule that decides which fractions terminate and which repeat is the same rule in every base: a fraction terminates in base b only if, once reduced to lowest terms, its denominator's prime factors are a subset of b's prime factors. Decimal's prime factors are two and five, so anything built from halves and fifths, one half, one fifth, one tenth, one twentieth, terminates instantly. Binary's only prime factor is two. That's a much smaller club. One tenth needs a factor of five in its denominator, and binary has no way to clear that factor, ever, at any bit width. So zero point one, zero point two, zero point three, zero point seven, completely ordinary decimal numbers, are all repeating fractions in binary, and more bits never fixes that. More bits only gets you closer, the same way writing more digits of zero point three three three three never actually reaches one third.

This is not a computer limitation. It is not a bug in any particular language. It is a fact about which primes live in which base, and it is the single fact underneath nearly every "floating point is broken" bug report you will ever read.

Worked example. Suppose your storefront charges ten cents for a digital sticker and you store the price as a decimal dollar amount, zero point one zero. Convert zero point one to binary by repeated doubling: multiply by two, write down whether you crossed one, keep the remainder, and repeat. Zero point one times two is zero point two, write zero, remainder zero point two. Zero point two times two is zero point four, write zero, remainder zero point four. Zero point four times two is zero point eight, write zero, remainder zero point eight. Zero point eight times two is one point six, write one, remainder zero point six. Zero point six times two is one point two, write one, remainder zero point two, and there's the tell: remainder zero point two showed up already, back at step two. The process has entered a cycle and will repeat zero zero one one forever. So ten cents, in binary, is zero point zero zero zero one one zero zero one one repeating, never exact, at any bit width you choose. The instant that dime becomes a float, it is already not quite a dime.

Self quiz.
One: why does zero point one terminate instantly in decimal but repeat forever in binary? State the rule, not just the fact. (Answer: a fraction terminates in base b only when its reduced denominator's prime factors are all factors of b; one tenth is one over two times five, and decimal has both two and five as factors, so it terminates, while binary only has two and can never clear the five.)
Two: will storing a repeating binary fraction with more bits, say, doubling the mantissa width, ever make it exact? (Answer: no, more bits only shrink the gap between the stored value and the true value, they never close it to zero for a fraction that structurally repeats; termination and precision are different properties.)
Three: predict, without doing the doubling algorithm, whether one eighth of a cent terminates in binary, and justify it from the denominator's prime factors. (Answer: yes, eight is two cubed, only twos in the denominator, so it terminates exactly, in three bits.)

Part 2, The Frozen Snapshot (scientific notation in base two).

The Handle: a float is just binary scientific notation, frozen into a fixed number of bits.

You already know scientific notation from decimal: six point two five times ten to the third instead of six thousand two hundred fifty. Pick it so there's exactly one nonzero digit before the point, and every number gets one unambiguous spelling. Binary does the identical trick with powers of two instead of powers of ten: any nonzero binary number can be written as plus or minus one point something, times two to some exponent. Six point two five in binary is one hundred ten point zero one, and normalized that becomes one point one zero zero one times two to the power two.

That normalized form hands you exactly three things a float needs to store, and nothing more: a sign, for plus or minus; an exponent, for how far to shift the point, which sets the overall magnitude; and a significand, sometimes called the mantissa, for the digits after the leading one, which set the precision within that magnitude. And here's the free lunch normalization buys you: because you always force exactly one nonzero digit before the point, and in binary the only nonzero digit is one, that leading one is always one. It never needs to be stored. It's implicit, free precision, for nothing, just by insisting on a canonical form. Every format built on this idea, including IEEE 754, banks that implicit bit.

This is also where floating point earns its name, in contrast with fixed point. A fixed point format nails the radix point at one spot, say, always two digits after it, like cents, which is perfect for money but terrible for anything that swings across many orders of magnitude, because you either waste bits on range you don't need or run out of range entirely. Floating point lets the exponent slide the point wherever the number needs it, so the same format comfortably holds a stock price of one hundred fifty dollars and an exchange rate of zero point zero zero zero one three, spending its precision bits relative to each number's own size rather than to a fixed decimal position.

Worked example. Normalize a share price of one hundred fifty dollars and twenty five cents, one hundred fifty point two five, into binary scientific notation. In binary, one hundred fifty point two five is ten zero one zero one one zero point zero one, work it out and you get one thousand fifty and one quarter, matching. Normalized, slide the point left past every digit until only one bit remains in front: one point zero zero one zero one one zero zero one times two to the power seven, since shifting the point seven places recovers the original magnitude. Sign is positive. Exponent is seven. Significand, after the implicit leading one, is zero zero one zero one one zero zero one. Three fields, one price, no ambiguity, and the format never had to store that leading one at all.

Self quiz.
One: what are the three fields every float stores, and which one determines overall magnitude versus which determines precision within that magnitude? (Answer: sign, exponent, and significand; the exponent sets magnitude by choosing the power of two, the significand sets precision by supplying the digits after the implicit leading one.)
Two: why is the leading one before the binary point never stored? (Answer: normalization forces exactly one nonzero digit before the point, and in binary the only nonzero digit is one, so it's always one and therefore implicit, storing it would waste a bit every single time.)
Three: why does floating point beat fixed point for a portfolio that holds both penny stocks and prices in the thousands? (Answer: fixed point spends the same absolute precision everywhere, so it either wastes bits at small magnitudes or runs out of range at large ones; floating point's sliding exponent spends precision relative to each value's own size, covering both ranges with one format.)

Part 3, Sign, Exponent, Fraction (the IEEE 754 bit layout, decoded by hand).

The Handle: sign bit, biased exponent, fraction bits, read left to right, add back the invisible leading one, done.

IEEE 754 takes Part 2's three fields and nails down exactly how many bits each one gets, for two sizes that matter most. Float64, what most languages call a double, spends one bit on sign, eleven bits on exponent, and fifty two bits on the fraction, sixty four bits total. Float32, a single, spends one bit on sign, eight on exponent, twenty three on fraction, thirty two bits total. In both cases the stored fraction is everything after Part 2's implicit leading one, so float64 actually carries fifty three bits of real precision, and float32 carries twenty four.

The exponent field has one wrinkle worth sitting with: bias. You need to represent both very large and very small magnitudes, meaning the true exponent needs to go negative sometimes, but comparing two's complement negative numbers bit for bit doesn't sort the same way unsigned integers do, and hardware wants floats to sort like integers when possible. The fix is to store the exponent with a constant added to it, so the stored value is always non negative. For float64 that constant is one thousand twenty three; for float32 it's one hundred twenty seven. To recover the true, mathematical exponent, you always subtract the bias back off the stored field. Read the stored exponent bits as a plain unsigned integer, subtract one thousand twenty three for a double, and that's the real power of two.

Put the pieces together and decoding any float64 becomes a fixed four step recipe: read the sign bit, zero is positive, one is negative. Read the next eleven bits as an unsigned integer and subtract one thousand twenty three to get the true exponent. Read the remaining fifty two bits as the fraction, stick an implicit one in front of the binary point, and you have the significand. Multiply significand by two to the true exponent, apply the sign, done.

Worked example. Decode the float64 bit pattern that a trading system stores for an interest rate expressed as the raw value six point two five, hex 4019000000000000. Split it: sign bit is zero, so positive. The next eleven bits are 100 0000 0001, as an unsigned integer that's one thousand twenty five; subtract the bias of one thousand twenty three and the true exponent is two, meaning the value sits between four and eight. The remaining fifty two fraction bits start 1001 followed by forty eight zeros: the leading bit contributes one half, and the fourth bit contributes one sixteenth, so the fraction contributes one half plus one sixteenth, which is nine sixteenths. Add the implicit leading one and the significand is one and nine sixteenths, or one point five six two five. Multiply by two to the power two, four: one point five six two five times four is exactly six point two five. Same four steps every time: sign, then biased exponent minus bias for the true power of two, then implicit one plus fraction bits for the significand, then multiply.

Self quiz.
One: why does IEEE 754 store a biased exponent instead of a plain two's complement signed exponent? (Answer: a biased, always non negative exponent field lets the hardware compare two floats' magnitudes using ordinary unsigned integer comparison on the raw bits, which two's complement negative exponents wouldn't sort correctly against positive ones without special casing.)
Two: how many bits of real precision does a float64 carry, counting the implicit bit, and why isn't that number just fifty two? (Answer: fifty three, the fifty two stored fraction bits plus the implicit leading one that normalization guarantees but never stores.)
Three: what four numbers do you need to fully decode any float64 bit pattern, in order? (Answer: the sign bit; the stored exponent as an unsigned integer; the bias to subtract, one thousand twenty three; and the fraction bits to place after an implicit leading one in the significand.)

Part 4, Three Roundings Versus One (why 0.1 + 0.2 is not 0.3).

The Handle: floats aren't fuzzy, every float is an exact number; it's the conversions and the operations that round.

Every finite float is not an approximation the way a bent ruler is approximate, it is an exact rational number, full stop, with a specific, terminating decimal expansion you could write out completely if you had the patience. What's imprecise isn't the float. It's the moment a decimal literal like zero point one gets converted into the nearest float64, that's a rounding event, and the moment two floats get combined by an operation like addition, that's another rounding event. "Floating point error" doesn't live inside any number. It lives at those crossings.

Walk the classic case. The literal zero point one parses to the nearest representable float64, which happens to sit slightly above true one tenth. The literal zero point two also parses slightly above true two tenths. Add those two stored floats together and the exact mathematical sum, which itself is not a representable float64, gets rounded once more to the nearest one, a third rounding event. Meanwhile the literal zero point three, parsed completely separately for comparison, rounds slightly below true three tenths, one single rounding event on that side. Three independent roundings on the left of the comparison, one on the right. There was never a mathematical guarantee those two paths would land on the same bit pattern, and here they don't, they land one tick apart, on neighboring floats, so the equality check correctly reports false.

The general shape of the bug, worth keeping as a reflex: count the roundings on each side of any comparison. Literal parses count as one each; every arithmetic operation counts as one more. If the counts differ, expect inequality by default, it takes a coincidence for differently rounded paths to converge on the identical bit pattern, and coincidences aren't something you get to rely on.

Worked example. A shopping cart adds a ten cent sticker and a twenty cent sticker as raw floating point dollar amounts and compares the running total against thirty cents before applying a "free item over thirty cents" promotion. Zero point one zero parses to a float slightly above the true tenth; zero point two zero parses to a float slightly above the true fifth; adding those two stored floats gives an exact sum that itself needs rounding to the nearest float64, landing one tick above the float that zero point three zero parses to on its own. The comparison "does the cart total equal thirty cents" evaluates false even though, in a customer's head, ten cents plus twenty cents is obviously thirty cents. The promotion silently fails to trigger, not because addition is broken, but because the left side of the comparison paid for three roundings and the right side only paid for one, and nothing forced those paths to reconverge.

Self quiz.
One: is the bug in this example caused by the addition operation itself being imprecise? (Answer: no, addition is correctly rounded, computing the exact sum of whatever the two stored floats actually are and rounding that exact sum once; the discrepancy was already baked in by the earlier, separate roundings of the two literals.)
Two: why does zero point five plus zero point two five equal zero point seven five exactly, with no such surprise? (Answer: all three values are exact sums of powers of two, one half, one quarter, three quarters, so none of them round at parse time and there's no rounding count mismatch to produce a discrepancy.)
Three: what's the first diagnostic question to ask when a float comparison surprises you? (Answer: count the independent rounding events, one per literal parsed, one per arithmetic operation, on each side of the comparison; an unequal count predicts inequality before you look at a single digit.)

Part 5, The Stretching Ruler (ULPs and machine epsilon).

The Handle: floats are a ruler whose tick marks stretch, twice as far apart every time you cross a power of two.

Call the gap between one float and its very next representable neighbor a ULP, unit in the last place. Near one, for float64, that gap is roughly two to the minus fifty two, an almost absurdly fine tick mark. But that spacing is not constant across the whole number line, and this is the part people miss: because the significand always has the same number of bits, and the exponent is what sets magnitude, the absolute gap between adjacent floats doubles every time you cross a power of two. Near one, the gap is tiny. Near one thousand, it's roughly a thousand times bigger. Near one million, bigger still. The tick marks on this ruler stretch as you move outward, even though the relative precision, the gap as a fraction of the value itself, stays roughly constant everywhere.

That constant relative precision has a name: machine epsilon, the ULP at exactly one point zero. For float64 it's two to the minus fifty two, about two times ten to the minus sixteen, call it fifteen to seventeen significant decimal digits of precision, which is the practical ceiling on how many decimal digits of a float64 value actually mean anything. One consequence worth internalizing early: at two to the fifty second, the ULP becomes exactly one, and past that point float64 starts skipping integers entirely, a cliff Part 9 turns into a hard rule about safe integer arithmetic.

Worked example. A payroll system accumulates a company's total quarterly revenue, a float64 sitting around eight hundred million dollars, adding daily transactions one at a time. At eight hundred million, the ULP, the smallest possible gap between representable values, is roughly one sixteenth of a cent, comfortably finer than a penny, so individual transactions still register cleanly. Now imagine the same accumulator tracking a national economy's running total near eight hundred trillion dollars instead. At that magnitude the ULP has stretched to roughly one sixteenth of a dollar, a single penny transaction added to that total can vanish entirely, rounded away because it's smaller than the gap between adjacent representable floats at that scale. Same operation, same code, wildly different outcome, purely because the ruler's tick marks stretched between the two magnitudes.

Self quiz.
One: define ULP in your own words, and explain why it isn't a fixed number of dollars or a fixed decimal value across all magnitudes. (Answer: a ULP is the gap between a float and its next representable neighbor; because the significand has a fixed bit width and the exponent sets magnitude, that gap scales with magnitude, it doubles at every power of two, so a ULP near one is nothing like a ULP near a trillion.)
Two: what is machine epsilon, specifically, and what does it tell you? (Answer: the ULP at exactly one point zero, roughly two times ten to the minus sixteen for float64, it's the standard yardstick for float64's relative precision, roughly fifteen to seventeen significant decimal digits.)
Three: why would a running total accumulated over a full year at a very large magnitude start silently ignoring small transactions, even with no bugs in the addition logic? (Answer: at large magnitudes the ULP has stretched past the size of the small transaction, so adding it to the running total rounds to the same float it started at, the transaction is mathematically real but smaller than the representable gap at that scale.)

Part 6, The Edge Zoo (specials, subnormals, and signed zero).

The Handle: the two reserved exponent patterns buy you an entire zoo, infinities, NaNs, signed zero, and a gentle ramp down to nothing.

Part 3 mentioned the exponent field has reserved patterns. Cash them in now. When every exponent bit is one, you leave ordinary float territory. If the fraction bits are all zero, you get infinity, positive or negative depending on the sign bit, the result of, say, dividing a positive number by zero, or overflowing past the largest representable magnitude. If the fraction bits are anything other than zero, you get NaN, not a number, the result of an operation with no sensible real answer, like zero divided by zero, or infinity minus infinity. NaN carries one famously surprising property: it never equals anything, including itself, a direct consequence of IEEE's comparison rules, and the reason every language ships a dedicated "is this NaN" check instead of trusting equality.

When every exponent bit is zero instead, you get the other reserved pattern, and it buys you two things. First, signed zero, positive zero and negative zero are distinct bit patterns that both mean "zero" for comparison purposes, but behave differently in edge cases like one divided by negative zero, which gives negative infinity instead of positive infinity, preserving the sign information that would otherwise be lost. Second, subnormals, numbers so close to zero that the implicit leading one Part 2 promised you is dropped, trading precision for the ability to represent values gradually shrinking all the way down to true zero instead of falling off a cliff the instant you pass the smallest normal float. This is called gradual underflow, and it exists specifically so that subtracting two very close, very small numbers doesn't jump straight from "a real answer" to "zero" with nothing in between.

Worked example. A revenue per customer dashboard divides total revenue by customer count. On a day with genuine revenue but zero active customers, a data pipeline bug, say, the division produces positive infinity rather than crashing, which is arguably correct: the mathematical limit really does blow up. But a separate widget computes "average revenue per customer" minus "prior period average revenue per customer" when both periods had zero customers, giving infinity minus infinity, and IEEE defines that as NaN, not zero and not infinity, because there's no principled real number answer to "unboundedly large minus unboundedly large." If that NaN quietly flows into a sum feeding next month's forecast without an explicit check, the forecast silently becomes NaN too, since any arithmetic touching NaN produces NaN, a poisoning effect that spreads until someone notices the dashboard has gone blank.

Self quiz.
One: what distinguishes the bit pattern for infinity from the bit pattern for NaN, given both use the all ones exponent? (Answer: infinity has an all zero fraction field; any nonzero fraction with the all ones exponent is NaN instead.)
Two: why does evaluate to false in essentially every language? (Answer: IEEE 754 defines NaN as unordered with respect to every value, including itself, so no comparison operator, including equality, ever returns true when either operand is NaN; that's why languages provide a dedicated is NaN check instead.)
Three: what problem do subnormals solve, and what do they cost to solve it? (Answer: they let values shrink gradually toward zero instead of jumping straight from the smallest normal float to zero, preventing subtraction of two very close small numbers from producing a nonsensical jump to exact zero; the cost is giving up the implicit leading one, so subnormals carry less precision than normal floats of the same size, and many CPUs handle them notably slower.)

Part 7, Half a Tick, Never More (rounding modes and correct rounding).

The Handle: IEEE promises each basic operation is the infinitely precise answer, rounded once, half a ULP of error, never more.

IEEE 754 defines four rounding modes, but one dominates in practice: round to nearest, ties to even. Round to the closest representable float; if a result sits exactly halfway between two representable floats, break the tie by choosing whichever one has an even last bit, rather than always rounding up or always rounding down. Ties to even matters because always rounding up introduces a slow, statistically detectable upward drift across millions of operations, a real problem in financial aggregation over large batches, while ties to even keeps the drift statistically neutral, rounding up about as often as it rounds down. The other three modes, toward zero, toward positive infinity, toward negative infinity, exist for specific needs like interval arithmetic, where you deliberately want a guaranteed conservative bound in one direction.

The much bigger promise, and the one worth remembering forever, is this: the four basic operations, addition, subtraction, multiplication, division, plus square root, are correctly rounded. That means the hardware doesn't take shortcuts or approximate the approximate; it behaves as if it computed the exact, infinite precision mathematical result and then rounded that single exact result to the nearest representable float, just once. The error introduced by any one basic operation is therefore bounded at half a ULP, no more, ever, a guarantee, not a rule of thumb. The mechanism underneath is extra hidden bits, guard, round, and sticky bits, that hardware carries through an operation before the final rounding decision, so the rounding is based on the true exact value, not a pre truncated approximation of it. Notably, this correct rounding guarantee does not extend to transcendental functions like sine, cosine, or exponential, those are allowed slightly more slack, which is why different math libraries can disagree in the last bit or two on the same input.

Worked example. A billing system computes two point one two five percent monthly interest on an account and needs to round the result to the nearest cent, where the raw computed value lands exactly halfway between two representable cent amounts, say, exactly between two dollars and twelve cents and two dollars and thirteen cents. Round half up would always push to two dollars thirteen; round half down would always push to two dollars twelve. Ties to even looks at which of the two candidate values has an even final digit, twelve is even, thirteen is odd, and rounds to two dollars and twelve cents. Run that same halfway tie scenario across ten thousand accounts in a batch, and round half up would systematically overcharge the whole batch by a predictable amount every cycle, while ties to even keeps the aggregate rounding bias close to zero, because roughly half the ties land on an even value below and half land on an even value above.

Self quiz.
One: what does "correctly rounded" guarantee about basic operations like addition, and what does it explicitly not guarantee about transcendental functions? (Answer: basic operations behave as if the exact infinite precision result were computed and then rounded once to the nearest float, bounding the error at half a ULP; transcendental functions like sine or exponential are not required to meet that same one rounding bound, so results can differ slightly across implementations.)
Two: why does round to nearest ties to even beat always round up for a large batch of financial computations? (Answer: always round up introduces a systematic, one directional statistical bias that compounds across many operations; ties to even splits ties roughly evenly between rounding up and down, keeping the aggregate bias near zero.)
Three: what hidden hardware mechanism lets an operation round correctly instead of rounding twice, once to truncate, once to round? (Answer: guard, round, and sticky bits, extra bits of precision carried through the computation before the final rounding decision, ensuring the rounding is based on the true exact intermediate result rather than an already truncated approximation of it.)

Part 8, The Crown of Old Error (catastrophic cancellation).

The Handle: subtraction doesn't create error, it strips away the correct digits and leaves the old error wearing the crown.

Here's the mechanism, stripped to its essence: when you subtract two floating point numbers that are close in value, the leading digits, the ones both numbers agree on, cancel out. What's left is dominated by whatever rounding error each number already carried from earlier computations, because that error doesn't cancel; it was different in each number to begin with. The result can be almost entirely noise, even though the subtraction itself was performed with IEEE's usual half ULP correctness. This is catastrophic cancellation, and it is one of the few places where floating point error transitions from "background hum you can mostly ignore" to "the dominant term in your answer."

Contrast that with benign cancellation, subtracting two numbers that are close in value but exact, with no prior rounding error riding along, which is perfectly fine and loses nothing. The danger is specific to subtracting values that already carry accumulated error, and the classic fix is always the same shape: rewrite the computation so you never subtract two nearly equal, already imprecise quantities in the first place. Textbook cases: the naive quadratic formula, which can catastrophically cancel when one root is much smaller than the other, fixed by an algebraically equivalent rearrangement; computing variance via the "sum of squares minus square of the sum" formula, which subtracts two large, close numbers and is notoriously unstable, fixed by a two pass or streaming formula that never forms that difference; and summing a long list of floats in the naive left to right order, where a compensated technique like Kahan summation tracks the rounding error lost at each step and feeds it back in, keeping accumulated error from dominating.

Worked example. A trading desk computes a single stock's variance across a year of daily returns using the textbook shortcut: average of the squared returns, minus the square of the average return. Both terms are computed independently, each carrying its own small rounding error from thousands of prior additions, and both terms happen to be close in magnitude when the stock's actual variance is small, a low volatility name. Subtracting them cancels the leading, correct digits that both terms share, and what survives is dominated by the accumulated rounding noise from each term's own computation, the reported variance can come out negative, which is mathematically impossible for a true variance and an unmistakable sign that cancellation ate the answer. The stable fix computes the variance directly, as the average of squared deviations from the mean in a second pass over the data, never forming a subtraction of two large near equal sums, the correct digits never get the chance to cancel because the computation never brings two close, already imprecise quantities together.

Self quiz.
One: what's the difference between benign and catastrophic cancellation? (Answer: benign cancellation subtracts close values that are themselves exact, losing nothing; catastrophic cancellation subtracts close values that already carry rounding error from earlier computation, so the surviving digits are dominated by that old error rather than by a real answer.)
Two: why can the naive sum of squares variance formula produce a negative number, which is mathematically impossible for a real variance? (Answer: it subtracts two independently computed, close in magnitude quantities that each carry their own accumulated rounding error; the subtraction cancels the correct shared digits and leaves the mismatched error terms, which can tip the result below zero even though a true variance never can be.)
Three: what's the general fix pattern for catastrophic cancellation, independent of which specific formula is failing? (Answer: rewrite the computation algebraically so it never subtracts two nearly equal, already imprecise quantities, restructure the formula, use a two pass approach, or use a compensated summation technique that tracks and reinjects the lost rounding error.)

Part 9, The Fence at Two to the Fifty Third (safe comparison and money).

The Handle: floats hold every integer up to two to the fifty third exactly, inside that fence, compare with equality; outside it, or with money, change representations, not tolerances.

The reflex "never compare floats with equality" is half right and applied too broadly. The real rule has two branches. Branch one: a float that was never touched by arithmetic, a plain assignment, a sentinel check, a value round tripped intact through serialization, carries no rounding error to worry about, and comparing it with equality is not just safe, it's the correct choice; reaching for a fuzzy tolerance there is itself a bug, because it can wrongly call genuinely different exact values "equal." Branch two: a float that was computed, summed, multiplied, accumulated across a loop, does carry rounding error, and now you need a tolerance, but a single fixed absolute tolerance fails at both ends of the scale, because Part 5 already showed you the ruler's tick marks stretch. The fix is a combined relative plus absolute tolerance: scale the allowed gap to the magnitude of the values being compared, with a small absolute floor so values near zero don't get an impossible, ever shrinking relative bar.

There's a hard cliff worth memorizing on its own: float64's fifty three bits of significand, fifty two stored plus the implicit one from Part 2, mean every integer from zero up to two to the fifty third is representable exactly, with ordinary integer addition and subtraction inside that range producing exact results, no rounding at all. Past that fence, the ULP becomes two or larger, and consecutive integers start silently colliding into the same float. This bites hardest at system boundaries, a sixty four bit database identifier or a nanosecond timestamp serialized as a JSON number, which has exactly one numeric type and it's float64, can lose distinctness the instant it crosses that boundary, with no error thrown, just a quietly wrong value on the other side.

And then there's money, which isn't really a tolerance problem at all, it's a representation problem. Part 1 already showed that a dime doesn't terminate in binary; that error is baked into a currency value the instant it becomes a float, before any comparison or even any arithmetic runs. No amount of clever tolerance tuning recovers a digit that rounding already discarded at the moment of conversion. The fix is to stop storing money as floats: keep cents as integers, use an arbitrary precision integer type once amounts might exceed the safe integer fence, or use a dedicated decimal type that stores base ten digits exactly instead of approximating them in binary.

Worked example. An invoicing system totals a nineteen dollar ninety nine cent line item plus a one cent processing fee, expecting exactly twenty dollars even, and separately needs to track a customer's lifetime order count, currently at nine quadrillion and climbing toward the safe integer fence. Stored as raw floating point dollars, nineteen point nine nine plus zero point zero one can produce a value that prints with visible trailing digit garbage instead of a clean twenty point zero zero, because both nineteen point nine nine and zero point zero one are themselves already rounded approximations before the addition even runs. Rewritten as integer cents, one thousand nine hundred ninety nine plus one, the addition is exact integer arithmetic with zero rounding anywhere, landing precisely on two thousand cents, formatted as twenty dollars even. Meanwhile the lifetime order counter, if it ever crosses two to the fifty third and gets serialized as a plain JSON number, risks silently colliding with its neighbor value on the way to a client, the fix there is serializing it as a string or an arbitrary precision integer type at that boundary, not a tighter comparison tolerance.

Self quiz.
One: why is comparing two plain assigned float variables with equality the correct choice rather than a risky one? (Answer: neither value passed through an operation that could round, so they hold identical exact bit patterns if they're supposed to be equal; wrapping the comparison in a tolerance function would risk calling genuinely different exact values equal, which is a bug of its own.)
Two: what specifically breaks past two to the fifty third for float64, and why can't a comparison tolerance fix it? (Answer: the ULP grows to two or more, so consecutive integers become indistinguishable, the exact information is lost at the moment of storage, before any comparison happens, so no tolerance can recover a distinction that never survived into the bits.)
Three: why does a smaller, tighter comparison tolerance not fix money bugs? (Answer: the error in a currency value like ten cents is introduced at the moment it's converted into a binary float, not during comparison or arithmetic, no tolerance can recover a digit that rounding already discarded at conversion time; the fix is to stop using floats for money at all.)

Part 10, Spending the Bit Budget (precision as a design decision).

The Handle: precision is a budget, spend mantissa bits where errors compound, spend exponent bits where magnitudes swing, and write the choice down.

By this point you've seen the fundamental trade every format makes: more significand bits buys more precision at a given magnitude; more exponent bits buys a wider range of magnitudes; and for a fixed total bit budget, you can't max out both at once. Float64, with its eleven exponent bits and fifty two significand bits, spends heavily on precision and is the default choice whenever accumulated error across many operations is the risk to manage, general purpose computation, scientific simulation, anything financial that hasn't been moved to integer cents or a decimal type. Float32, with eight exponent bits and twenty three significand bits, trades precision for half the memory footprint and roughly double the throughput on hardware built for it, graphics, and increasingly the storage format for machine learning weights where full float64 precision would be wasted budget.

Two sixteen bit formats matter for a very specific reason: machine learning training. Float16, IEEE's binary16, spends five bits on exponent and ten on significand, decent precision but a genuinely narrow range, which turns out to be dangerous for training, because gradients in deep networks routinely swing across many orders of magnitude and float16 overflows or underflows them, historically requiring a workaround called loss scaling to keep gradient values inside float16's narrow representable range. Bfloat16 takes a different cut of the same sixteen bits: eight exponent bits, identical range to float32, and only seven significand bits, sacrificing precision to keep the range that float16 lacked. That trade turns out to match what training actually needs: gradients care enormously about not overflowing or vanishing, and tolerate surprisingly coarse precision in exchange, which is why bfloat16 became the default workhorse for training modern large models, typically paired with a full float32 "master copy" of the weights that absorbs the tiny per step updates precisely, while the low precision copy handles the bulk of the multiply heavy forward and backward passes.

The judgment call this whole ladder has been building toward is simple to state and easy to get wrong under time pressure: name what property your computation actually needs, wide dynamic range, tight relative precision, exact decimal correctness, minimal memory footprint, and pick the format that spends its finite bit budget on exactly that property, then write the reasoning down next to the choice, because the next engineer won't have climbed this ladder and will need the "why," not just the "what."

Worked example. A fintech platform runs two very different numeric workloads side by side: a general ledger that must reconcile to the penny across millions of transactions, and a fraud detection model that scores transactions in real time using a neural network. The ledger has zero tolerance for accumulated error and no meaningful dynamic range problem, amounts stay within a few orders of magnitude of each other, so it belongs nowhere near a binary float at all; it's built on integer cents or a decimal type, per Part 9, precisely because "precision budget" isn't even the right question when exactness is a hard requirement. The fraud model, by contrast, trains on millions of examples where internal gradient values can swing from tiny to enormous between layers, and a training run that overflows or underflows silently produces a model that quietly fails to learn, so it trains in bfloat16, trading away significand bits the model doesn't much need for the exponent range that keeps training numerically stable, while a float32 master copy of the weights absorbs the small per step updates precisely enough that they don't get lost to rounding.

Self quiz.
One: for a fixed bit budget, what's the fundamental trade off between exponent bits and significand bits? (Answer: exponent bits buy dynamic range, how large or small a magnitude the format can represent, while significand bits buy precision at a given magnitude; spending more on one leaves fewer for the other.)
Two: why does bfloat16 favor float32's wide exponent range over float16's extra precision, specifically for training neural networks? (Answer: gradients during training swing across many orders of magnitude and are prone to overflow or underflow, which is a range problem; bfloat16 keeps float32's eight exponent bits to survive that swing, accepting fewer significand bits because training tolerates coarser precision far better than it tolerates numeric overflow or vanishing gradients.)
Three: for a general ledger that must reconcile exactly to the penny, why is the right move not "pick the highest precision float available" but something else entirely? (Answer: no binary float, no matter how many significand bits it has, exactly represents most decimal cent values, because Part 1's repeating fraction problem doesn't go away with more bits, the correct move is changing representation entirely, to integer cents or a decimal type, rather than trying to out budget an error that binary floats can never fully eliminate.)

TL;DR, the whole ladder in one breath.

A float stores the closest value it can build from a fixed number of powers of two, and most ordinary decimal fractions, including nearly every price you'll ever type, don't fit that mold exactly, the same way one third never fits decimal exactly. IEEE 754 nails that idea into sixty four or thirty two bits as sign, biased exponent, and fraction, banking an implicit leading one for free. Every stored float is itself exact; the famous zero point one plus zero point two surprise comes from counting three independent roundings on one side of a comparison against one on the other, not from arithmetic being broken. Float spacing, the ULP, stretches by a factor of two at every power of two, which is why a fixed absolute tolerance always fails somewhere and machine epsilon only describes precision near one. Two reserved exponent patterns buy infinities, NaN, signed zero, and gradually shrinking subnormals. Every basic operation is correctly rounded to within half a ULP, with ties broken toward the even neighbor to avoid statistical drift. Subtracting two close, already imprecise values is where old rounding error becomes the dominant, catastrophic term in your answer, restructure the formula rather than fight it after the fact. Compare freshly assigned or exact integer floats with equality; compare computed floats with a relative plus absolute tolerance; never compare money at all, change its representation to integer cents, an arbitrary precision integer, or a decimal type instead. And precision itself is a budget: float64 for accumulated general computation, float32 for memory bound bulk work, bfloat16 when your workload needs float32's dynamic range but tolerates coarse precision, like training a neural network. Every choice on this ladder is the same choice, over and over, at a different altitude: name what property the computation actually needs, and spend the bit budget on exactly that.


Part 5. Binary Fractions.

Binary Fractions.
0.1 is to binary what 1/3 is to decimal, a repeating fraction that has to be cut off somewhere.

Tier: 1/10 Binary Fractions Lesson handle:

Intuition.

You already know a number that decimal can't write down exactly: 1/3. Ask a calculator for it and you get 0.333333333. forever. Decimal has no problem with 1/2 (0.5) or 1/4 (0.25), but 1/3 just won't terminate, no matter how many digits you're willing to write. You round it off somewhere and move on with your life.

Binary has the exact same problem, just with a different set of "easy" fractions. Binary is comfortable with 1/2, 1/4, 1/8, any fraction whose denominator is a power of two. But ask binary to write down 1/10 (which is what the decimal literal means), and it behaves exactly like decimal trying to write 1/3: an infinite repeating pattern that never resolves.

This is the single fact underneath almost every "floating point is broken" bug report you will ever see. Not a bug. Not a rounding glitch introduced by some careless implementation. A structural consequence of which prime numbers happen to divide your base. Once this clicks, stops being spooky and starts being obvious, but that's a later rung. This rung is just about learning to read and write fractions in base 2, so the later rungs have solid ground to stand on.

What's actually happening.

Place value, extended past the point. In decimal, the digits to the right of the decimal point represent negative powers of 10: the first digit after the point is the 1/10 place, the second is the 1/100 place, the third is 1/1000, and so on. means 4 no (1/10) + 3 no (1/100) + 7 no (1/1000).

Binary works identically, just with negative powers of 2 instead of negative powers of 10. The first digit after the binary point (called a "radix point" when you're not assuming base 10) is the 1/2 place, the second is the 1/4 place, the third is 1/8, the fourth is 1/16:

So means 1 no (1/2) + 1 no (1/4) = 0.5 + 0.25 = 0.75 in decimal. means 1 no (1/2) + 0 no (1/4) + 1 no (1/8) = 0.5 + 0.125 = 0.625.

Converting decimal to binary: repeated doubling. To turn a decimal fraction into binary, you don't divide, you multiply by 2 repeatedly and read off whether you cross the 1.0 boundary each time. The algorithm:
Take your fraction (start with just the part after the decimal point, e.g. 0.625).
Multiply by 2.
If the result is ≥ 1, write down a and subtract 1 (keep the remainder). If the result is 1, write down a.
Repeat with the remainder until it hits exactly 0 (or you give up because it never will).

Worked example, convert 0.625 to binary:

Reading the digits top to bottom. Check it against the table above: 1 no (1/2) + 0 no (1/4) + 1 no (1/8) = 0.625. Matches.

Now the fraction that actually matters for this whole guide, convert 0.1 to binary:

The remainder 0.2 showed up twice, which means the process has entered a cycle, it will repeat forever. So:

0.1 in decimal = 0.0001100110011001100110011.₂ (repeating), often written 0.0(0011)₂

It never terminates. Not because of some computer limitation, it's a property of the number 1/10 itself in base 2, the same way 1/3 never terminates in base 10.

Which fractions terminate and which repeat. There's a clean rule, and it's the same rule in every base: a fraction terminates in base b if and only if, when reduced to lowest terms, its denominator's only prime factors are prime factors of b.
Base 10's prime factors are 2 and 5. So 1/2, 1/4, 1/5, 1/8, 1/10, 1/20, 1/25. all terminate in decimal, because their denominators only contain 2s and 5s. But 1/3, 1/6, 1/7, 1/9, 1/11. never terminate, because 3, 7, 11 aren't factors of 10.
Base 2's only prime factor is 2. So only fractions whose denominator is a pure power of 2, 1/2, 1/4, 1/8, 1/16, 1/1024, 3/8, 7/128, terminate in binary. Everything else, including 1/5 and 1/10 (both of which terminate fine in decimal!), repeats forever in binary.

This is why 0.1, 0.2, 0.3, 0.7, all completely ordinary, exact decimal numbers, are all repeating fractions in binary. They involve a factor of 5 in the denominator (0.1 = 1/10 = 1/(2 no 5)), and binary has no way to represent a fifth exactly, just like decimal has no way to represent a third exactly.

A fraction terminates in a base only if its denominator's prime factors are a subset of the base's prime factors, binary's only prime factor is 2, so it's far pickier than decimal.

The core consequence. Base 10 has two prime factors (2 and 5), so it can exactly represent any fraction built from halves and fifths. Base 2 has exactly one prime factor (2), so it can only exactly represent fractions built from halves. That's a much smaller club. Most of the decimal literals programmers type, prices, percentages, tax rates, are members of decimal's club but not binary's. When a computer stores one of these as a float, it isn't storing 0.1; it's storing the closest value it can build out of powers of 1/2, which is close to 0.1 but not equal to it. Every downstream "floating point weirdness" bug traces back to this gap.
Common misconception: "Binary can't represent 0.1 because computers only have finite memory." False, the finiteness of memory is a real constraint later (it's why the value gets truncated at some number of bits), but it's not the root cause. Even with infinite memory, 0.1 would still require infinitely many binary digits to write exactly, for the same reason 1/3 requires infinitely many decimal digits no matter how much paper you have. The problem is which primes are in the denominator, not how much storage you own.

The workflow (copy this).

A repeatable procedure for reasoning about any decimal fraction before you ever look at a spec sheet or a debugger:
Reduce the fraction to lowest terms. Write the decimal number as a fraction and simplify. = 1/10. = 3/4. = 3/5.
Factor the denominator. 10 = 2 no 5. 4 = 2². 5 = 5.
Check: does the denominator contain only 2s? If yes, it terminates in binary, stop, you're done, no repeating fraction danger.
3/4: denominator is 2², only 2s. Terminates. (0.75 = 0.11₂, exact.)
If the denominator has any other prime factor (3, 5, 7.), it repeats in binary. No amount of bits will make it exact, you should expect a small representation error whenever this value is stored as a float.
1/10: denominator is 2 no 5, has a 5. Repeats. (0.1 is never exact in binary, at any precision.)
3/5: denominator is 5. Repeats. (0.6 is never exact in binary.)
If you need the actual bit pattern, run repeated doubling (multiply by 2, peel off the integer part, repeat) until the remainder hits 0 (terminates) or you recognize a remainder you've already seen (repeats, note the repeating block).

This lets you predict, before writing a single line of code, which of your literals are going to be "exact" in a float and which are going to carry silent representation error.

Produce the artifact.

Do the conversions by hand, don't reach for a converter tool. The goal is that repeated doubling becomes a reflex.
Convert 0.375 to binary by repeated doubling. Show every step (the multiply, the digit written, the remainder). State whether it terminates and after how many digits.
Convert 0.2 to binary by repeated doubling. Carry it out until you detect the repeat, then write the answer using the repeating block notation (e.g. style). State which remainder value tipped you off that it was cycling.
Without doing the doubling algorithm, use the denominator factoring rule from the workflow to predict, for each of these, whether it terminates in binary: 1/16, 1/3, 7/8, 1/6, 9/10, 5/32. Justify each with the prime factors of the denominator.
Sanity check one prediction from step 3 (pick one you predicted terminates, and one you predicted repeats) by actually running repeated doubling on it and confirming your prediction held.

If you can do all four without a calculator, this rung is solid.

Pitfalls.
Confusing "terminates in decimal" with "terminates in binary." These are unrelated claims about the same number. 0.1 terminates instantly in decimal (one digit!) and never terminates in binary. There's no correlation, decimal friendliness tells you nothing about binary friendliness.
Assuming more bits eventually makes a repeating binary fraction exact. It doesn't. 0.1 in binary repeats 0011 forever regardless of whether you keep 10 bits or 10 million bits after the point. More bits only get you closer, never exact. This matters later when you learn float64 keeps 52 fraction bits, that's a very good approximation of 0.1, not a perfect one.
Forgetting that fractions like 3/8 terminate even though 8 isn't a power of 10. The rule is about the base you're converting into, not the base you started counting in. 3/8 is "ugly" in the sense of not being a "round" decimal feeling number, but its denominator (8 = 2³) is pure powers of 2, so it's one of the easy cases in binary, it terminates in exactly 3 bits.
Doing the doubling algorithm on the whole number instead of just the fractional part. Repeated doubling only operates on the fraction (the part after the decimal point). Convert any integer part separately using ordinary integer to binary conversion, then glue the two halves together at the radix point.
Stopping the doubling process too early on a repeating fraction and calling it "the answer." If you multiply 0.1 by 2 six times and stop, you have an approximation, not "the binary form of 0.1." Be precise in your own head about the difference between "I truncated this" and "this terminated."

Terms used.
Place value, the idea that a digit's contribution to a number's value depends on its position (which power of the base it multiplies).
Radix point, the base agnostic term for "decimal point"; the marker separating the integer part of a number from its fractional part, regardless of what base you're in.
Base / radix, the number of distinct digits a positional number system uses (10 for decimal, 2 for binary).
Terminating fraction, a fraction whose base b representation has finitely many nonzero digits after the radix point.
Repeating fraction, a fraction whose base b representation goes on forever, eventually settling into a repeating block of digits.
Repeated doubling, the algorithm for converting a decimal fraction to binary: multiply by 2, record whether the result crosses 1, keep the remainder, repeat.
Lowest terms, a fraction reduced so numerator and denominator share no common factors (e.g. 2/4 reduced to 1/2).

Going deeper.
Try the same denominator factoring rule on a base you don't normally think in, like base 12 (duodecimal) or base 3. Base 12's prime factors are 2 and 3, so it can exactly represent thirds, something neither decimal nor binary can do. This is a useful exercise for really internalizing that "0.1 doesn't work in binary" is not a defect of binary, it's just binary having a smaller set of primes than decimal.
The next rung (L02, Scientific Notation in Base 2) takes this exact fact, that most binary fractions repeat, and asks: given that a computer only has a finite number of bits, what actually gets stored when the "true" value never terminates? That's where normalized scientific notation and the idea of a fixed width significand come in.
Goldberg's What Every Computer Scientist Should Know About Floating Point Arithmetic (the canonical reference for this whole guide) opens with essentially this same base conversion argument before it ever discusses IEEE 754, it's worth reading section by section as you climb this ladder.

Check yourself.
Why does 0.1 terminate instantly in decimal but repeat forever in binary? State the rule, not just the fact.
Without running the doubling algorithm, predict whether 11/16 terminates in binary, and say how many bits it would take if so.
What's the flaw in this reasoning: "float64 uses 52 bits after the point, so it can represent 0.1 exactly as long as the repeating pattern fits in 52 bits"?
Convert 0.1875 to binary by hand using repeated doubling.
Name one fraction that terminates in decimal but not binary. Then explain why the reverse case, terminates in binary but not decimal, can never happen.

Answers
A fraction terminates in base b only when its denominator (in lowest terms) has no prime factors other than the prime factors of b. 0.1 = 1/10 = 1/(2 no 5). Decimal's prime factors are 2 and 5, so 1/10 terminates instantly. Binary's only prime factor is 2, and 1/10 has a factor of 5 in its denominator that binary can never clear, so it repeats forever, no matter how many bits you use.
11/16: denominator 16 = 2⁴, only 2s. It terminates, in at most 4 bits after the radix point.
It's false regardless of bit count: 0.1's binary repeating pattern  never terminates, there is no number of bits, 52 or otherwise, after which the remainder hits exactly zero. 52 bits gives a very close approximation, not an exact value. The "flaw" is the assumption that a long enough finite prefix of a repeating fraction eventually equals the fraction; it never does, it only approaches it.
0.1875 no 2 = 0.375 becomes 0, remainder 0.375. 0.375 no 2 = 0.75 becomes 0, remainder 0.75. 0.75 no 2 = 1.5 becomes 1, remainder 0.5. 0.5 no 2 = 1.0 becomes 1, remainder 0 (stop). Result. (Check: 1/8 + 1/16 = 0.125 + 0.0625 = 0.1875. Correct.)
Terminates in decimal but not binary: 0.1 (= 1/10, denominator has a factor of 5, which decimal has but binary lacks). The reverse can never happen because binary's only prime factor (2) is also one of decimal's prime factors (2 and 5), anything binary can terminate, decimal can terminate too. Binary terminating fractions are a strict subset of decimal terminating fractions, never the other way around.

TL;DR.
Binary place values right of the radix point are negative powers of 2 (1/2, 1/4, 1/8, 1/16.), just as decimal's are negative powers of 10.
Convert a decimal fraction to binary with repeated doubling: multiply by 2, peel off whether you crossed 1, keep the remainder, repeat until the remainder is 0 (terminates) or repeats a prior value (cycles forever).
A fraction terminates in base b iff its denominator's prime factors are all factors of b. Decimal's factors are 2 and 5; binary's only factor is 2.
Consequence: any fraction needing a factor of 5 in its denominator, 0.1, 0.2, 0.3, 0.7, and most "ordinary" decimal numbers, repeats forever in binary and can never be stored exactly, at any bit width.
More bits never turn a repeating binary fraction into an exact one, they only approximate it more closely.
This is a property of the numbers and the base, not a bug, not a memory limitation, and not specific to any programming language or hardware.
This gap between "the decimal literal I typed" and "the nearest value binary can actually hold" is the root cause explored across the rest of this guide, starting with how that nearest value gets encoded (Rung 2) and what happens when you do arithmetic on it (Rung 4).


Part 6. Scientific Notation Base2.

Scientific Notation in Base 2.
A float is just binary scientific notation frozen into a fixed number of bits.

Tier: 2/10 Scientific Notation in Base 2 Lesson handle:

Intuition.

You already know decimal scientific notation from a chemistry or physics class: 602,000,000,000,000,000,000,000 is unwieldy, so you write it as 6.02 no 10²³. One digit in front of the point, everything else pushed into the exponent. It's a trick for saying "here's a small amount of precision, and here's how far to slide the decimal point to give it the right size."

Binary scientific notation is the exact same trick, played with the only two digits binary has: 0 and 1. Instead of "one digit from 1 9, then a power of ten," it's "the digit 1, then a power of two." That's it. That single constraint, the leading digit is always 1, is the whole idea this lesson is built on, and it's what makes floating point numbers work the way they do.

Rung 1 showed you that 0.1 in binary is a fraction that never terminates: 0.0001100110011.₂ forever. This lesson doesn't touch that problem again. It answers a different, more basic question: once you have some binary fraction, terminating or not, doesn't matter, how do you package it so a fixed number of bits can hold numbers as tiny as an electron's charge and as large as the number of atoms in the universe, using the same format both times?

What's actually happening.

Fixed point's problem.

Suppose you tried to store numbers by just picking a fixed spot for the binary point, say, 16 bits for the integer part and 16 bits for the fraction part. This is called fixed point representation, and it fails at exactly the thing floats are for: range. With 16 bits of integer part you cap out around 65,535. You can never represent a googol, and you're wasting enormous precision on numbers near zero where you don't need 16 integer part bits at all. Fixed point ties your range and your precision together in a way that's wasteful at both ends.

Floating point cuts that tie. The point floats, its position is stored separately, as an exponent, instead of being nailed to one spot. That's the entire etymology of the name.

Normalized form.

Take any nonzero binary number and write it as:

Read that as: a sign, then the digit 1, then a binary point, then some fraction bits, then "times 2 to some integer power e."

This is called normalized form because there's a rule: the digit to the left of the point must be exactly 1. Not 0, not 10, not 101, always the single digit 1. You get there by sliding the binary point left or right until only one nonzero digit remains in front of it, and counting how many places you slid it, that count, with sign, becomes the exponent.

Worked example. Take the binary number (that's 6.625 in decimal, check: 4+2 = 6 for the integer part, and.101₂ = 1/2 + 1/8 = 0.625). To normalize it, slide the point left two places so only the leading remains in front:

You shifted left 2 places, so the exponent is +2. Verify: 1.10101₂ no 4 = 110.101₂. Good, normalizing doesn't change the value, it just re expresses it.

Now take a small number, (which is 3/16 = 0.1875). To normalize, you slide the point right until you hit the first 1:

Shifted right 3 places, so the exponent is −3. Verify: 1.1₂ no 2⁻³ = 1.5 no 0.125 = 0.1875. Checks out.

Two numbers, wildly different sizes, same three part shape: sign, a leading 1.fraction significand, and an exponent. That shape is what every float, from a 1970s minicomputer to a modern GPU tensor core, stores. IEEE 754 (which you'll meet bit for bit in the next lesson) is just this idea with specific bit widths nailed down.

The three things a float has to store.

Every floating point format, no matter its size, stores exactly three pieces of information:
Sign, is the number positive or negative? One bit.
Exponent, how far, and which direction, was the point slid during normalization? This determines the magnitude, roughly, "which power of two neighborhood does this number live in."
Significand (also called the mantissa), the digits after the leading 1. This determines the precision, how finely you can distinguish numbers within that neighborhood.

Normalizing a number splits it into the three fields every float format stores.

The implicit leading 1, a free bit.

Here's the detail that makes this lesson worth its own rung instead of being folded into the bit layout lesson. Since normalized form always has a leading 1 (that's the definition of normalized, you slid the point specifically to make that true), there is no need to actually store that 1 in memory. Every format can assume it's there and simply not spend a bit on it.

This is called the implicit leading bit (or "hidden bit"), and it's a genuinely clever piece of engineering: you get one extra bit of real precision for free, just by exploiting a rule you were already going to enforce. If a format has 23 stored significand bits, it actually represents 24 bits of precision, because the 1. in front doesn't need storage, it's implied by the fact that normalization guarantees it's always there.

(Small foreshadowing, not this lesson's job to resolve: this trick only works for numbers that can be normalized this way, you'll see in a later rung that numbers too small to normalize at all, called subnormals, have to give up the implicit 1 and pay for it in precision. Filed for later.)

Why normalization also buys you uniqueness.

One more payoff, easy to miss: normalized form is unique. can be written as, or, or, or, infinitely many equivalent ways to place the point. Normalization picks exactly one of them (leading digit must be 1) and throws away the rest. That means every distinct real number that's representable has exactly one bit pattern for it, no ambiguity, no two different bit patterns quietly meaning the same value. That property turns out to matter a lot for comparison and for reasoning about which numbers are exactly representable, both are stops later up the ladder.
Common misconception: "The exponent in a float just tells you the size, like counting the digits in an integer." Not quite, the exponent tells you where the binary point sits relative to the leading 1, which is a statement about which power of two range the number falls in, not a digit count. A number and its normalized exponent move together: multiply the number by 2, the exponent goes up by exactly 1, and the significand digits don't change at all. That tight coupling, magnitude lives entirely in the exponent, shape lives entirely in the significand, is the whole point of the design.

The workflow (copy this).

To normalize any binary number into by hand:
Write the number in plain binary, integer part and fractional part, with the point wherever it naturally falls.
Find the leftmost 1 in the whole number (scanning from the most significant end).
Slide the binary point so it sits immediately to the right of that leftmost 1.
Count how many places you slid it, and which direction. Sliding the point left (number was ≥ 2) gives a positive exponent. Sliding it right (number was 1) gives a negative exponent.
Write the result: followed by whatever digits are left, followed by the signed count from step 4.
Sanity check by multiplying back out, you should land on the original number.

Produce the artifact.

Normalize these four binary numbers into form by hand, then check each with the JavaScript one liner below (it uses toExponential style reasoning via manual bit tricks isn't necessary, just verify the decimal value matches before and after):
(decimal 11)
(decimal 5/32 = 0.15625)
(decimal 5.75)
(decimal −0.5)

For each, write down: sign, the normalized significand digits, and the exponent. Then convert your normalized form back to decimal by hand (significand no 2 exponent) and confirm it matches the original decimal value given above.

As a spot check in a JS console, you can confirm any decimal value's power of two neighborhood, not its full binary expansion, just which exponent it normalizes to, with:

If your hand derived exponent doesn't match, redo the normalization, you likely miscounted the shift.

Pitfalls.
Forgetting the point can slide right, not just left. People instinctively normalize large numbers fine (slide left, positive exponent) but freeze up on numbers less than 1, forgetting the point slides right and the exponent goes negative.
Off by one on the exponent count. The exponent equals the number of positions between the original point location and its new location, not the number of digits in the integer part. Recount carefully, especially when the integer part is.
Trying to "normalize" zero. Zero has no leading 1 to normalize around, it's a case scientific notation can't express in this ±1.f no 2 e shape at all. It gets a reserved encoding of its own; that's a Rung 6 topic, not something to force through this lesson's rule.
Thinking the implicit leading bit is stored somewhere clever. It isn't stored anywhere. It's not written, not read, not part of the bit pattern, it's a fact hardware and software both agree to assume because normalization guarantees it. If you go looking for it in a hex dump in the next lesson, you won't find it.
Conflating "significand" with "the whole number." The significand is only the part, the exponent is doing real, load bearing work to place that fraction at the right magnitude. A significand alone, without its exponent, tells you almost nothing about the number's size.

Terms used.
Fixed point, a representation where the binary point sits at a predetermined, unmoving position; trades range for simplicity.
Floating point, a representation where the binary point's position is itself stored (as an exponent), letting the same field widths cover both huge and tiny magnitudes.
Normalized form, the shape, where the digit before the point is required to be exactly 1.
Significand (mantissa), the part of normalized form; carries the number's precision/shape.
Exponent, the signed power of 2 that scales the significand to the number's actual magnitude.
Implicit leading bit (hidden bit), the guaranteed leading 1 in normalized form, which formats don't bother storing since it's always there.

Going deeper.
Goldberg's What Every Computer Scientist Should Know About Floating Point Arithmetic opens with exactly this normalized form setup (§1.1, "Floating Point Formats") before it ever discusses IEEE 754's specific bit widths, the general idea comes first, the standard second, same order as this ladder.
Try normalizing a few decimal numbers in base 10 first if base 2 normalization still feels unfamiliar, e.g., 45,000 becomes 4.5 no 10⁴, 0.0032 becomes 3.2 no 10⁻³. Same mechanics, more familiar digits. Then redo them in binary.
The next rung (L03) takes this exact triple and asks: given a fixed number of bits for each field, what's the actual bit for bit encoding IEEE 754 uses, including how the exponent's sign is handled (spoiler: not two's complement, a biasing trick you haven't seen yet).

Check yourself.
Why does floating point beat fixed point for representing both very large and very small numbers with the same field widths?
Normalize into form. What's the exponent, and which direction did the point slide?
What guarantee does "normalized" make about the digit immediately left of the binary point, and why does that guarantee let you skip storing it?
Two different un normalized ways of writing the same number, say = =. Why does IEEE style floating point insist on only one of these being valid?

Answers
Because the exponent field lets the binary point's position float to wherever the number needs it, so the same fixed sign/exponent/significand widths can express a tiny fraction or an astronomically large number, fixed point locks the point in one spot and can only cover one narrow range well.
=. The point slid three places to the left (from after the last to right after the leading ), so the exponent is +3.
Normalized form guarantees the digit left of the point is always exactly. Because it's guaranteed rather than merely usual, there's no information lost by not storing it, any decoder can just assume it and insert it back in.
Normalization requires the leading digit to be exactly, which rules out (leading digit ) and picks as the one valid form. Enforcing a single valid form is what makes each representable number have exactly one bit pattern, instead of many equivalent ones.

TL;DR.

A float stores three things, sign, exponent, significand, by writing the number as, where the point slides left or right until exactly one sits in front of it. That slide distance becomes the exponent; the digits left over become the significand. Because normalized form always has a leading, no format bothers storing it, it's free precision. This three field, always normalized shape is the skeleton IEEE 754 fills in with concrete bit widths in the next lesson.


Part 7. Ieee754 Bit Layout.

The IEEE 754 Bit Layout.
Sign bit, biased exponent, fraction, read left to right, add the invisible leading 1, done.

Tier: 3/10 The IEEE 754 Bit Layout Lesson handle:

Intuition.

Rung 2 gave you binary scientific notation: any nonzero number written as ±1.f no 2 e. That's a format for thinking, but it isn't a format for storing, it doesn't say how many bits the fraction gets, how many the exponent gets, or how a negative exponent is written down without a minus sign eating a bit pattern you need for something else.

IEEE 754 is the committee's answer to "okay, now put that in a fixed number of bits, in a way that every CPU, language, and file format can agree on." Once you've seen the layout, stops being an opaque hex blob and becomes a small, mechanical decoding puzzle, three fields, read left to right, one lookup table (the bias), one implicit bit you have to remember is there because it's never actually stored.

This lesson is entirely about that container: how many bits go where, why the exponent is stored with an offset instead of a sign, and how to decode and encode by hand. It does not cover what happens when the exponent field is all zeros or all ones, that's Rung 6. Right now, just notice those two patterns exist and are being held in reserve.

What's actually happening.

The three fields.

Every IEEE 754 binary float is carved into three contiguous bit fields, most significant bit first:

The two formats you'll meet constantly:

(binary16 and bfloat16 exist too, they're Rung 10's territory, not this one.)

Sign is exactly what it sounds like: 0 for positive, 1 for negative. One bit, no tricks.

Exponent is stored biased, more on why below, as an unsigned integer. For binary64 that's 11 bits, so the raw field holds 0 to 2047. Subtract the bias (1023) to get the real, signed exponent, which then ranges from 1022 to +1023 for normal numbers. (0 and 2047 are the reserved patterns from Rung 2's foreshadowing, Rung 6 owns them.)

Fraction (often called the mantissa, though that term technically includes the implicit bit too) stores the bits after the leading 1 from Rung 2's ±1.f no 2 e form. For binary64 that's 52 bits. The leading 1 itself is never written down, it's implicit, assumed, free. This is sometimes called the "hidden bit" trick, and it's why 52 stored bits buy you 53 bits of precision.

Why the exponent is biased, not signed.

Rung 2 told you the exponent needs a sign, it can be negative (for numbers smaller than 1) or positive (for numbers larger than 2). The obvious move would be two's complement, the same scheme integers use. IEEE 754 doesn't do that. It stores as a plain unsigned number instead.

The payoff is bit for bit comparability. If you take two positive floats and compare their raw 64 bit patterns as if they were plain unsigned integers, the one with the larger bit pattern is the larger float, no float specific comparison logic needed, sign bit and all lining up correctly because sign is the top bit and exponent is next, most significant first, monotonically increasing with magnitude. Two's complement exponents would break this: a negative exponent (small number) would have its top bit set, making it look numerically larger than a positive exponent (big number) when compared as raw bits. Biasing sidesteps that entirely by keeping the exponent field non negative regardless of what the real exponent is doing. Hardware comparators, sort routines, and even naive byte wise comparisons all benefit from this for free.
Common misconception: "The bias is just an implementation detail I can ignore." It isn't optional trivia, it's the reason integer comparison instructions can be reused for float comparison (same sign case), which is a real performance and simplicity win baked into the format. It's also the single most common source of off by 1023 errors when people try to hand decode a float for the first time.

The implicit leading 1.

Because every normalized binary scientific notation number looks like 1.f no 2 e (Rung 2), the leading 1 before the point is always 1 for any normal float, so IEEE 754 doesn't bother storing it. The stored fraction field holds only f, the bits after the point. When decoding, you mentally prepend "1." to the fraction bits before applying the exponent. When encoding, you normalize first, then drop that leading 1 before writing the fraction field.

This is worth exactly one to double check because it trips people up in exactly one place: subnormals (Rung 6) don't get this implicit 1, but you don't need to worry about that yet. For every number you'll decode in this lesson, the implicit 1 is there.

Decoding, step by step.

The decode pipeline: three fields feed one formula, sign flips it, exponent scales it by a power of two, fraction sets the precision.

Written as a formula for binary64:

Worked example 1: decode.

Step 1, hex to binary. Each hex digit is exactly 4 bits, so expand all 16 digits:

Step 2, carve the 64 bits into the three fields (1 / 11 / 52):

Step 3, sign: becomes positive.

Step 4, exponent field as decimal. Subtract the bias.

Step 5, fraction: all zero, so with the implicit leading 1 the significand is.

Step 6, assemble.

decodes to exactly 0.5. This is a good sanity check example precisely because 0.5 is one of the rare decimal fractions (Rung 1: denominator is a power of 2) that binary stores exactly, no rounding anywhere in this example, pure mechanics.

Worked example 2: encode.

Step 1, convert to binary (Rung 1 mechanics). (since 0.25 = 1/4 = 2⁻²). So.

Step 2, normalize to 1.f no 2 e form (Rung 2). Slide the point left 2 places.

Step 3, sign: positive, so.

Step 4, exponent: real exponent is. Biased. As 11 bit binary.

Step 5, fraction: take the bits after the leading, that's, and right pad with zeros to fill all 52 bits.

Step 6, assemble the 64 bits and regroup into hex nibbles:

encodes to. Like 0.5, this is exact, terminates in binary (Rung 1) so no rounding happens here either. (0.1 will not be so lucky, that's Rung 4.)

Reserved patterns, foreshadowed only.

Two exponent field bit patterns are carved out and never mean "a normal number at that exponent":
All zeros ( for binary64), reserved for zero and subnormals.
All ones ( for binary64, i.e. 2047), reserved for infinities and NaN.

That's the entire reserved exponent story for this lesson. What each pattern actually does, signed zero, gradual underflow, the difference between quiet and signaling NaN, is Rung 6's job. The only thing to internalize here is that the exponent field's range of 0, 2047 is not fully "normal numbers"; the two endpoints are held back on purpose, which is why normal exponents only reach 1022 to +1023 instead of 1023 to +1024.

The workflow (copy this).

A repeatable hand decode procedure for any IEEE 754 binary64 hex value:
Expand each hex digit to 4 binary bits (16 digits becomes 64 bits).
Slice off bit 1 (sign), next 11 bits (exponent field), remaining 52 bits (fraction field).
Convert the exponent field to decimal, subtract 1023.
Prepend an implicit to the fraction bits.
Compute.
Convert the binary significand to decimal (Rung 1 mechanics, in reverse).

And the mirror procedure to encode a decimal number:
Convert the number to binary (integer part + fractional part separately, Rung 1).
Normalize to (Rung 2), this gives you the real exponent and the fraction bits.
Add the bias to the real exponent, write the biased exponent as an 11 bit (or 8 bit for binary32) unsigned integer.
Write the sign bit.
Write the fraction bits (post leading 1), right padded with zeros to 52 bits (or truncated/rounded if it doesn't fit, that's Rung 7's problem, not this lesson's).
Regroup the 64 bits into hex nibbles.

Produce the artifact.

Do this by hand, then verify with a calculator or your language's bit inspection tools (e.g. in a browser console, gets you partway; Python's is cleaner).
Decode by hand using the workflow above. (Expect a small positive integer.)
Decode by hand. Note the sign bit, walk through what changes in the formula versus example 1.
Encode to its 64 bit hex representation by hand.
Encode to its 64 bit hex representation by hand.
For each of the four, verify with a tool. If any disagree, redo the field slicing step first, that's the most common hand arithmetic slip.

Write down your bias arithmetic explicitly each time  rather than doing it in your head, this is the step where off by one and sign errors creep in.

Pitfalls.
Forgetting the implicit leading 1. The stored fraction is after the point, not the whole significand. Decoding without adding the back in gives you a number roughly half of what it should be (or wildly off, depending on the exponent).
Subtracting the bias from the wrong thing. The bias applies to the exponent field's decimal value, not to the raw binary digits and not to the final answer. Compute the field's decimal value first, then subtract.
Mixing up binary32 and binary64 biases. 127 for single precision, 1023 for double precision. They are not related by a simple factor, don't try to derive one from the other, just memorize both or look them up.
Treating the fraction as a fraction bit for bit sum instead of a binary fraction. after the point means, not "1001" read as if it were four independent flags. Convert it the same way you'd convert any binary fraction (Rung 1).
Assuming hex to binary is anything other than mechanical digit substitution. Each hex digit maps to exactly 4 bits, always, with leading zeros kept. Skipping a leading zero (writing E as but as nothing instead of ) misaligns every field after it.
Confusing the reserved exponent patterns with "an error in my arithmetic." If you decode a field and get exponent bits of all s or all s, that's not a bug in your hand decoding, it's IEEE 754 deliberately routing you to the special value machinery you'll meet in Rung 6. For this lesson's purposes, just recognize the pattern and note it; don't try to interpret it yet.

Terms used.
Sign bit, single bit, 0 for positive, 1 for negative; top bit of the format.
Exponent field, the biased, unsigned representation of the power of two; 11 bits (binary64) or 8 bits (binary32).
Bias, the fixed offset (1023 for binary64, 127 for binary32) added to the real exponent before storage, and subtracted back out during decoding.
Fraction / mantissa, the stored bits after the implicit leading 1; 52 bits (binary64) or 23 bits (binary32). "Mantissa" is used loosely to mean either the fraction field or the fraction field plus the implicit 1, context disambiguates.
Implicit leading bit ("hidden bit"), the before the point in that is never stored because it's always 1 for normal numbers.
binary64 / binary32, the IEEE 754 standard's own names for what C calls double/float and JavaScript's single number type uses (always binary64) internally.
Normal number, any float whose exponent field is neither all zeros nor all ones; has the implicit leading 1. (Contrast with subnormals, Rung 6.)

Going deeper.
David Goldberg, What Every Computer Scientist Should Know About Floating Point Arithmetic (ACM Computing Surveys, 1991), the canon for this entire guide. Its early sections lay out exactly this bit layout material with the historical rationale for why IEEE 754 standardized what it did, superseding a chaotic era where every vendor had incompatible floating point formats.
The IEEE 754 2008 / 754 2019 standard itself formally defines binary16, binary32, binary64, and binary128, plus decimal floating point formats this guide doesn't cover.
Once bias and the hidden bit are second nature, Rung 4 puts this layout to work: decoding the actual stored bit patterns for 0.1, 0.2, and 0.3, and watching exactly where the extra bit of error comes from.

Check yourself.
Why does IEEE 754 store the exponent with a bias instead of using two's complement, the way signed integers do?
In the fraction field, what does the implicit leading bit represent, and why is it never actually stored?
Decode this binary64 hex value by hand. Show the sign, exponent, and fraction steps separately.
What are the two reserved exponent field bit patterns for binary64, expressed as either "all zeros" / "all ones" or as their decimal field values?
A binary32 float has an 8 bit exponent field with bias 127. If the stored (biased) exponent field reads as decimal 130, what is the real, unbiased exponent?

Answers
Two's complement would make the sign bit of the exponent conflict with bit pattern based comparison: a negative real exponent (small magnitude number) would set the exponent's top bit, making its raw bit pattern look larger than a positive exponent (large magnitude) number's pattern. Biasing keeps the exponent field non negative and monotonically increasing with the real exponent, so two same sign floats can be compared correctly by comparing their raw bits as plain unsigned integers.
It represents the leading in the normalized form from Rung 2. Since every normal float's significand starts with exactly before the point, that bit carries no information, it's always the same value, so IEEE 754 doesn't waste a bit storing it. Decoding reconstructs it by prepending to the stored fraction.
becomes binary. Sign bit = becomes negative. Exponent field = = 1023 becomes real exponent =. Fraction = all zeros becomes significand. Value =.
All zeros exponent field (decimal 0) and all ones exponent field (decimal 2047 for binary64). These are reserved for zero/subnormals and infinities/NaN respectively, full meaning covered in Rung 6. The real exponent is.

TL;DR.
Every IEEE 754 float is three fields, most significant bit first: sign (1 bit), exponent (11 bits for binary64, 8 for binary32), fraction (52 bits for binary64, 23 for binary32).
The exponent is stored biased (add 1023 for binary64, 127 for binary32) as an unsigned number, this makes same sign floats comparable by raw bit comparison, unlike two's complement would.
The fraction field stores only what comes after the implicit leading in normalized form, that bit is never stored, only assumed.
Decode formula.
decodes to exactly; encodes to exactly, both exact because both terminate in binary (Rung 1).
Hex to binary expansion is mechanical: each hex digit is exactly 4 bits, always, including leading zeros.
Two exponent field patterns are reserved, all zeros and all ones, and are not normal numbers; what they mean is Rung 6's subject, not this lesson's.
binary32's bias (127) and binary64's bias (1023) are independent constants, don't try to derive one from the other.


Part 8. Why Point One Plus Point Two.

Why 0.1 + 0.2!== 0.3.
Every float involved is an exact number, the "error" is entirely in the roundings that happen on the way in and on the way out.

Tier: 4/10 Why 0.1 + 0.2!== 0.3 Lesson handle:

Intuition.

You've seen the meme. Open a JS console, a Python REPL, almost any language with IEEE 754 floats, and type. You get. Not. People treat this as evidence that floating point math is "fuzzy," "approximate," or "broken." It's none of those things. It's the single most predictable, deterministic operation your computer performs, the same bits go in, the same bits come out, every single time, on every conforming machine, forever.

The confusion comes from conflating two different objects that happen to share the same decimal spelling: the number 0.1 that you meant, and the float that your language actually stored when you typed. Those are not the same number. The stored float is a specific, exact, knowable rational number, it just isn't exactly one tenth. From Rung 1 you already know why: 0.1 in binary is a repeating fraction, and float64 only has 52 mantissa bits to hold it, so it gets cut off and rounded. From Rung 3 you know exactly how that cutoff is encoded: sign, biased exponent, 52 bit fraction, implicit leading 1.

This lesson connects those two rungs to answer the actual question people are asking when they see: where, precisely, did the error come from, and why does it show up here and not somewhere else? The answer is that there isn't one blob of "floating point error." There are four distinct rounding events in, and you can point at each one, show its exact input and exact output, and watch the discrepancy accumulate one step at a time.

What's actually happening.

Start from a fact you already have from Rung 2 and Rung 3: every finite float64 value is an exact binary fraction, a specific rational number with a terminating binary expansion, because that's all a finite significand times a power of two can ever produce. Floats are not approximate the way a physical ruler is approximate. as stored is not "close to a tenth, give or take some fuzz", it is exactly one specific number, to infinite precision, and you could write out every one of its decimal digits if you wanted to (there are 55 of them before it terminates).

So "floating point error" doesn't live inside a float. It lives in the conversions that happen when you cross the boundary between decimal text and binary floats, and in the operations that combine floats together. Four such crossings happen in the expression:
The literal gets parsed and rounded to the nearest representable float64.
The literal gets parsed and rounded to the nearest representable float64.
Those two floats get added, and the exact mathematical sum gets rounded to the nearest representable float64.
The literal gets parsed and rounded to the nearest representable float64 (separately, for the comparison).

That's it. Four roundings, each one independently correct, IEEE 754 guarantees "round to nearest, ties to even" for parsing and for the four basic arithmetic operations (you'll get the formal guarantee in Rung 7). The surprise is entirely a matter of whether steps 1+2+3 land you on the same float that step 4 lands you on. They don't, and once you see the exact numbers, it's obvious why not.

The exact stored values.

Here is what float64 actually holds for each literal, shown to enough decimal digits that the tail becomes visible (this is the exact value, no rounding, no ellipsis needed, it terminates):

Every one of those numbers is exact, literally the value living in 64 bits of memory, decoded fully, with nothing hidden. Notice the pattern already: 0.1 rounded up past the true one tenth, 0.2 rounded up past the true two tenths, and 0.3 rounded down below the true three tenths. The true mathematical sum of the stored 0.1 and the stored 0.2 is:

That sum is a real, exact rational number, but it is not itself a representable float64, because it doesn't fit the "significand no 2 exponent" shape with only 52 mantissa bits. So the hardware does what IEEE 754 requires: it rounds that exact sum to the nearest float64. And the nearest float64 to turns out to be.which is one ULP above the float64 that the literal rounds to. Two different floats, one ULP apart, both legitimately "the closest float64 to something." One is the closest float64 to the true sum of the stored 0.1 and 0.2. The other is the closest float64 to the true decimal value three tenths. They are neighbors, not the same address, so compares two distinct bit patterns and (correctly) reports false. Printing shows because the display routine finds the shortest decimal string that round trips back to that specific float, and the shortest such string happens to need that extra to distinguish it from the neighboring float that itself would print as.

Why three roundings beats one.

The deep reason this particular pair of literals misbehaves, while, say, works perfectly, is the number of independent roundings on each side of the comparison, and whether those roundings happen to cancel or compound., and are all exactly representable (they're sums of powers of two: 1/2, 1/4, 1/2+1/4). Zero rounding error anywhere. Both sides are exact, so they're equal., and are all not exactly representable. The left side of goes through two roundings at parse time plus one rounding at addition time, three independent chances for error to accumulate in one direction. The right side goes through one rounding at parse time, a single independent rounding. There is no mathematical reason three independent roundings should land on the same float as one independent rounding of a different exact value. Sometimes they will coincide (rounding errors can cancel by luck); here they don't.

This is the general shape of the bug class: whenever you round more than once on the way to a comparison, you should expect the roundings not to cancel. It's not that addition is broken, addition of the two stored floats was computed exactly right, then correctly rounded. It's that "the float you get from parsing plus the float you get from parsing " was never mathematically guaranteed to equal "the float you get from parsing " in the first place. Expecting otherwise is expecting three independent roundings to conspire perfectly, every time, for every possible pair of decimal literals. They don't, and they can't be made to in general.

Three independent roundings on the left, one on the right, they land on adjacent, not identical, floats.
Common misconception: "0.1 + 0.2 gives 0.30000000000000004 because the computer can't do math precisely enough." False, the addition itself is exact and correctly rounded. The imprecision is entirely in converting the decimal text and into binary in the first place; the machine then adds those two specific, exact binary values perfectly and rounds the true sum correctly. If you started from the exact binary fractions 0.1 and 0.2 actually represent, IEEE addition would give you back exactly the sum shown above, with zero additional error, the arithmetic isn't the problem, the inputs already weren't 0.1 and 0.2.

Round tripping: how you know you've seen the "real" number.

One useful sanity check ties directly back to what a float actually stores. Float64 has 52 explicit mantissa bits (53 bits of precision counting the implicit leading 1), which gives roughly 15.95 decimal digits of information. The guarantee that follows is: if you print a float64 with 17 significant decimal digits, and parse that string back, you always get the identical bit pattern you started with. Seventeen digits is not a rounding target for display, it's the smallest number of digits that is always sufficient to round trip any float64 uniquely, because the gaps between adjacent float64 values are never smaller than what 17 significant digits can distinguish. (Most language runtimes actually print the shortest string that round trips, which is usually far fewer than 17 digits, that's why shows, 17 significant digits, rather than the full 55 digit exact decimal expansion above.)

This matters for this lesson because it tells you the tables above aren't an approximation or a "sufficiently precise" rendering, they are, when carried out to the terminating digit, the literal, exact contents of the float. There's nothing more precise to ask for. The float doesn't have a "real" value hiding behind the printed one; the full decimal expansion (which always terminates, because denominators are powers of two) is the real value.

The workflow (copy this).

When you (or a teammate, or a bug report) hit an unexpected float inequality like this, work it top to bottom instead of guessing:
Identify every literal and every operation between the two sides being compared. Count the roundings: one per literal parsed, one per arithmetic operation performed (each, is its own rounding event under IEEE 754).
If the counts differ on the two sides, expect inequality by default. Equality would require the roundings to cancel exactly, which is not guaranteed by anything in the standard.
Get the exact decimal expansion of each float involved, not the shortest round trip printed form. In most languages this means asking for extra digits of precision (e.g. Python's, or formatting with 20+ significant digits) rather than trusting the default print/str output, which deliberately hides the tail.
Compare the exact expansions pairwise, the way the tables above do, to see exactly where rounding pushed each value up or down relative to the "true" decimal number.
Locate the specific rounding that broke the equality, usually it's the extra arithmetic operation rounding on the side with more operations, same as steps 3 vs step 4 in the walkthrough above.
Fix the actual problem, not the symptom. The fix is never "add more digits" or "hope harder", it's picking a comparison strategy suited to the domain, which is the subject of Rung 9 (tolerance based comparison, exact integer domains, decimal types for money). This lesson's job is only to make sure you can locate the rounding, not to teach the fix.

Produce the artifact.

Build the exact value table for yourself so you're not taking the numbers above on faith, this is the same technique you'll reuse any time a float comparison surprises you.

In a language with arbitrary precision decimal conversion (Python is the easiest), run:

on a Python float performs an exact conversion, it doesn't round or approximate, it reads out the literal binary value bit for bit and expresses it in decimal. That's what produced every number in the tables above. Confirm for yourself that:
and both end in digits above the "true" value (rounded up).
ends in digits below the "true" value (rounded down).
is one ULP above, specifically, its last visible digits are where 's are, and the gap between them is exactly (one ULP at that magnitude, you'll get the general ULP formula in Rung 5).

If you don't have Python handy, any language that exposes the raw bits works too, reinterpret the float's 8 bytes as a 64 bit integer (JS: a DataView with getFloat64/setBigUint64; C: a union or memcpy into a uint64 t) and decode sign/exponent/mantissa by hand using the layout from Rung 3. Either path gets you to the same exact decimal expansions and the same one ULP gap.

Pitfalls.
Blaming "floating point precision" in the abstract. There's no generic fuzziness to blame, there is a specific, locatable rounding event. If you can't point to which literal or which operation introduced the discrepancy, you haven't actually diagnosed the bug yet.
Assuming more decimal places in the literal fixes it. Typing changes nothing; it parses to the identical float as. The rounding happens at the level of the binary representation, not the number of decimal digits you typed.
Assuming the bug is in addition. The addition step is correctly rounded, it's IEEE guaranteed to produce the float nearest the true sum of the two operands' stored values. The "error," such as it is, was already baked in before the ever ran.
Expecting to differ from by "some tiny epsilon" in a vague sense, without checking the ULP is exactly one. It's not "close but off", it is the literal adjacent float. That's a very specific, very small kind of wrong, not a vague kind. (Formalizing "one ULP" is Rung 5's job, for now just notice the gap is the smallest possible nonzero gap at that magnitude.)
Concluding all decimal fractions misbehave. is true, exactly, with zero rounding anywhere, because those three values are all sums of powers of two. The failure mode is specific to values whose binary expansion doesn't terminate, most decimal fractions, but not all.
Trying to "fix" this by rounding the comparison to N decimal places as a reflex. That's a real technique (tolerance based comparison) but it has real failure modes of its own, covered properly in Rung 9. Reaching for it here without understanding why is how you get a new bug instead of a fixed one.

Terms used.
Literal, the decimal text  you write in source code, as distinct from the binary float value it gets parsed into.
Parsing / conversion rounding, the rounding that happens once, at compile or run time, when decimal text is converted to the nearest representable float64.
Exact value (of a float), the literal, terminating decimal number that a given bit pattern represents with zero approximation; every finite float has one.
Rounding event, any single point where an infinite precision or non representable result gets snapped to the nearest representable float; parsing and each arithmetic operation are each one event.
ULP (unit in the last place), the gap between one float64 and its next adjacent representable neighbor at that magnitude; formalized fully in Rung 5, used here only informally to describe "one step away."
Round tripping, printing a float as decimal text and re parsing it, and getting back the identical bit pattern; guaranteed for float64 at 17 significant decimal digits.

Going deeper.
Read Goldberg, What Every Computer Scientist Should Know About Floating Point Arithmetic (the canon for this whole ladder), Section 1's "Rounding Error" discussion is exactly this lesson's mechanism, generalized and formalized.
Try the same exact decimal expansion technique from "Produce the artifact" on other pairs that people assume are "fine" or "broken", e.g. (three roundings vs one, different outcome than because the errors compound differently), or, and predict the result from the rounding count rule before you run it.
Every mainstream language with IEEE 754 doubles (Python, JS, Java, C, Go, Rust, Swift, C.) produces the identical bit pattern for, because IEEE 754 fully specifies parsing and addition down to the bit. This is a property of the number format, not of any particular language's math library, a fact worth having ready the next time someone claims "language X has worse float math than language Y."

Check yourself.
Why is it wrong to say the addition itself introduces rounding error?
evaluates to true. Using the rounding count reasoning from this lesson, explain why, without appealing to "those are nicer numbers."
If you saw the exact decimal expansion of a float64 print out and it didn't terminate after finitely many digits, what would that tell you about your tooling (not about the float)?
Why does printing show, specifically, why that many digits and not more or fewer?
You're told two floats compare unequal after a chain of arithmetic. What's the first thing this lesson's workflow tells you to count, before you look at a single digit?

Answers
Addition under IEEE 754 is correctly rounded: it computes the exact mathematical sum of its two operands (whatever floats those operands actually are) and rounds that exact sum to the nearest representable float64, a single, well defined rounding applied to a value that was already imprecise going in. The error in was introduced when the literals and were parsed, not by the operator, which behaved perfectly.
0.5 = 2⁻¹, 0.25 = 2⁻², and 0.75 = 2⁻¹ + 2⁻², all three are exact sums of powers of two, so all three terminate in binary and are represented with zero rounding error at parse time. With zero roundings on either side of the comparison (rather than three vs. one), there's no discrepancy to accumulate, so the comparison is exact.
It would mean the tool isn't actually decoding the exact stored value, every finite float64 is a rational number of the form significand no 2 exponent, which always has a terminating binary expansion and therefore a terminating decimal expansion too. A non terminating "exact" printout indicates the tool is still doing some form of rounding or approximation internally.
17 significant decimal digits is the number guaranteed to round trip any float64 back to its exact bit pattern, but most runtimes print the shortest decimal string that still round trips correctly, for this particular float, the shortest such string needs those 17 digits (ending in ) to distinguish it from its neighbor (the float that itself parses to), so that's what gets printed.
Count the number of independent rounding events on each side of the comparison, one per literal parsed plus one per arithmetic operation performed. Unequal counts predict you should expect inequality by default; that's the first diagnostic move, before inspecting any specific digit.

TL;DR., and are each rounded once at parse time to the nearest float64, and none of those roundings land you on the "true" decimal value, 0.1 and 0.2 both round up, 0.3 rounds down. Adding the stored 0.1 and 0.2 is computed exactly and rounded once more (three roundings total on the left), while the literal gets only its one parse time rounding on the right. Three independent roundings have no reason to land on the same float as one independent rounding of a different number, and here they don't, they land one ULP apart. Every float involved is an exact, knowable rational number; the "error" is not in any float, and not in the addition, but entirely in the two vs one mismatch of rounding events between the two sides of the comparison. Locate the roundings, don't blame vague "imprecision," and you can predict, not just observe, when this will bite you.


Part 9. Ulps And Machine Epsilon.

ULPs and Machine Epsilon.
The tick marks on the float64 ruler aren't evenly spaced, they double in width every time you cross a power of two.

Tier: 5/10 ULPs and Machine Epsilon Lesson handle:

Intuition.

Picture a tape measure where the millimeter marks near the "0" end are packed tight, but as you walk out toward "1,000,000" the marks get farther and farther apart, not randomly, but in a precise, doubling rhythm. That's float64. Near 1.0, adjacent representable numbers are about 2.22 no 10⁻¹⁶ apart. Near 1,000,000, adjacent representable numbers are about 1.16 no 10⁻¹⁰ apart, still tiny in absolute terms, but proportionally the same tightness. And near 2⁵², the gap between one float and the next is exactly 1.0, meaning float64 literally cannot represent every integer beyond that point.

Rung 4 showed you that individual floats are exact values and that rounding happens at the boundary, when you convert a decimal literal, or when an operation produces a result that doesn't land exactly on a representable value. This lesson gives you the vocabulary and the math to answer the question that naturally follows: exact to how many decimal digits, and how far off can rounding actually push a result? That vocabulary is ULP (unit in the last place) and machine epsilon. They're the ruler's tick spacing, formalized.

What's actually happening.

Binades: the ruler stretches at every power of two.

Recall from Rung 2 and Rung 3: every finite nonzero float is stored as ±1.f no 2 e, where f is the 52 bit fraction (for float64) and e is the unbiased exponent. Within a fixed exponent e, the 52 fraction bits let you count from up to in 2 52 equal steps. That entire exponent range, one power of two interval, like 1.0, 2.0) or 2.0, 4.0) or 1024.0, 2048.0), is called a binade.

Inside a binade, the spacing between adjacent floats is constant: it's. But step across a binade boundary, say from just below 2.0 into 2.0, 4.0), and the exponent increments, which doubles the spacing. This is the entire mechanism behind "the ruler stretches." It isn't a metaphor for something fuzzier underneath; it's the direct, mechanical consequence of a fixed width fraction field multiplying a doubling exponent.

Every binade holds exactly 2 52 representable floats, but each successive binade covers double the numeric range, so the gap between neighbors doubles too.

ULP: the gap between neighbors, right here.

ULP (unit in the last place) is the distance between two adjacent representable floats at a specific value. It's not one fixed number, it's a function of magnitude, because of binades. for a float64 in binade is.

Worked example, ULP at 1.0:
1.0 = 1.0000.0 no 2⁰, so e = 0.
ulp(1.0) = 2 (0 52) = 2⁻⁵² ≈ 2.220446049250313 no 10⁻¹⁶.
The very next representable float above 1.0 is 1.0 + 2⁻⁵², which in bits is 0x3FF0000000000000 with the last mantissa bit flipped to 1 (0x3FF0000000000001).

Worked example, ULP at 1024.0:
1024 = 2¹⁰, so as 1.f no 2 e it's 1.0 no 2¹⁰, e = 10.
ulp(1024.0) = 2 (10 52) = 2⁻⁴² ≈ 2.27 no 10⁻¹³.
That's roughly a thousand times coarser than ulp(1.0), because 1024 is roughly a thousand times bigger, and relative spacing holds steady across binades.

Worked example, ULP at 0.1:
0.1 in binary is 1.100110011.₂ no 2⁻⁴ (from Rung 1's repeating fraction expansion), so e = 4.
ulp(0.1) = 2 ( 4 52) = 2⁻⁵⁶ ≈ 1.39 no 10⁻¹⁷.
This is the granularity Rung 4 was implicitly relying on: the stored 0.1 is off from true 0.1 by roughly half a ULP at that magnitude, i.e., on the order of 10⁻¹⁷, which is exactly the kind of error that later got amplified into a visible 10⁻¹⁷ ish discrepancy after addition.

Machine epsilon: ULP(1.0), promoted to a named constant.

Machine epsilon is simply ulp(1.0), the gap between 1.0 and the next larger representable float. For float64 it's 2⁻⁵² ≈ 2.220446049250313 no 10⁻¹⁶, exposed in JavaScript as Number.EPSILON. For float32 it's 2⁻²³ ≈ 1.19 no 10⁻⁷ (23 mantissa bits instead of 52).

Why pin the definition to 1.0 specifically, rather than some other value? Because 1.0 is the canonical "unit magnitude", machine epsilon becomes the standard yardstick for relative error: for any normal float x, the relative spacing is between epsilon/2 and epsilon (it varies slightly depending on where x sits within its binade), so epsilon tells you, to within a factor of 2, "how fine is the grain at any given scale" without having to recompute ulp(x) from scratch every time. This is why Number.EPSILON shows up constantly in tolerance comparison code (which Rung 9 will formalize), it's a stand in for "the smallest relative distinction float64 can reliably make."
Common misconception: "Machine epsilon is the smallest representable float, or the smallest positive number greater than zero." No, that's a different, much smaller quantity (the smallest subnormal, covered in Rung 6). Machine epsilon is the gap at 1.0, not the gap at 0. Confusing the two leads to wildly wrong tolerance thresholds, using the smallest subnormal value as an equality tolerance will accept comparisons that are off by a relative error a hundred orders of magnitude too large for most computed results.

Absolute error vs. relative error.

Because binades stretch, ULP is fundamentally about relative error, not absolute error. A fixed absolute tolerance like "off by less than 0.0001" is far tighter than a single ULP at magnitude 10⁹ (so it rejects results that are only a rounding error apart) and yet spans an enormous number of representable floats near 10⁻⁹ (so it accepts results that are wildly different in relative terms). Concretely:

Notice the last column barely moves. That's the entire point of measuring error in ULPs (or equivalently, relative to epsilon) instead of in fixed absolute units: it's magnitude independent, so "this result is accurate to within 2 ULPs" means roughly the same thing whether the result is 3 or 3,000,000.

The integer cliff at 2 52.

Push the magnitude high enough and ulp(x) eventually reaches 1.0, and beyond that, keeps doubling past 1.0. Set ulp(x) = 1: means, i.e., x = 2⁵² = 4,503,599,627,370,496. At that exact binade, adjacent representable floats are exactly 1 integer apart, and every integer in 2⁵², 2⁵³) is still representable. But cross into the next binade, 2⁵³, 2⁵⁴), and ulp becomes 2, meaning only every other integer is representable, odd integers in that range simply don't exist as float64 values; they get rounded to the nearest even one.

This is why Number.MAX SAFE INTEGER in JavaScript is 2⁵³ − 1, not 2⁵³: it's the largest integer for which that integer and its neighbor are still guaranteed exactly 1 apart. Rung 9 will build directly on this fact for safe integer comparison and ID handling; the point to bank here is that the "integer cliff" isn't a special rule bolted onto floats, it's the exact same binade doubling mechanism you just derived, evaluated at one particular exponent.

Significant decimal digits.

Machine epsilon also answers a very practical question: "how many decimal digits of a float64 can I trust?" With 52 fraction bits plus the implicit leading 1, float64 carries 53 bits of relative precision. Converting. That's why float64 is described as having about 15, 17 significant decimal digits:
15 digits are always safe, any two float64 values that differ will show a difference by the 15th significant digit.
17 digits are sufficient to round trip, printing a float64 with 17 significant decimal digits and parsing it back always recovers the exact original bit pattern (this is the fact Rung 4 used when it said 17 digits always round trip; now you know it's derived from the same 53 bit precision budget, not a separate coincidence).
Digits beyond 17 are decorative, they don't correspond to any additional stored information.

float32's 24 bits of precision (23 fraction + implicit 1) gives, hence the familiar "float has about 7 significant digits" rule of thumb; that comparison is set up here and paid off in full in Rung 10.

The workflow (copy this).

When you need to reason about "how precise is this float, right here":
Find the binade. Write the value as 1.f no 2 e (Rung 2's normalized form). e is what you need.
Compute ulp(x) = 2 (e 52) for float64 (use for float32).
Convert to relative error if comparing across magnitudes: is roughly epsilon (within a factor of 2), regardless of e. This is the number to reach for when you want a magnitude independent sense of "how coarse is the grain here."
If you need machine epsilon specifically (the ulp at 1.0, used as the standard relative error yardstick), it's a language constant, don't recompute it: Number.EPSILON in JavaScript, sys.float info.epsilon in Python, in Rust.
Sanity check against the digit budget. 15, 17 significant decimal digits for float64, 7 for float32. If your computation needs more precision than that in decimal terms, no amount of clever coding recovers it, you need a wider format (Rung 10) or a different representation entirely (Rung 9, for money and big integers).

Produce the artifact.

Work this out by hand, then verify:
Pick three magnitudes: 1.0, 1,000,000.0, and 0.001. For each, determine the binade exponent e (write the value as 1.f no 2 e), then compute ulp(x) = 2 (e−52) as a decimal number.
For each of the three, compute ulp(x)/x and confirm all three ratios are within a factor of 2 of Number.EPSILON (2.220446049250313e 16).
In a JS console (or any float64 language), confirm each ulp value directly:

Note the middle example: at exactly 2⁵², ulp is still 1 (that binade runs from 2⁵² to 2⁵³), so 2⁵² + 1 is representable and the equality is false there, the cliff starts at 2⁵³, not 2⁵². Confirm this distinction yourself rather than taking it on faith; it's the single most common off by one in this territory.
Write down, in your own words, why "15, 17 significant digits" is really one fact (53 bits of precision) expressed two ways (safe always vs. round trips), not two unrelated facts.

Pitfalls.
Treating machine epsilon as a universal absolute tolerance. Number.EPSILON is the relative spacing near 1.0. Using it as a flat absolute cutoff  silently fails for any far from 1.0, at magnitude 10⁸ the actual ULP is many orders of magnitude larger than epsilon, so real, unavoidable rounding differences will exceed that tolerance and false negative your comparison. Rung 9 covers the fix (scale the tolerance by magnitude).
Confusing ULP with "the smallest possible float." ULP is a local, relative gap that depends on where you are on the number line. It is unrelated to Number.MIN VALUE (the smallest positive subnormal), which is a single fixed number near zero. See the misconception callout above.
Assuming precision loss is uniform. Because spacing doubles every binade, a computation that's fine at small magnitudes can quietly lose more absolute precision as intermediate values grow, this is part of why summation order matters (previewed here, fully developed in Rung 8's catastrophic cancellation).
Forgetting float32 has a different epsilon. 2⁻²³, not 2⁻⁵². Code that hardcodes a float64 derived tolerance constant while operating on float32 data (common in graphics and ML pipelines, Rung 10) will be far too strict.
Off by one on the integer cliff. As shown in the artifact section, the cliff begins at 2⁵³, not 2⁵². 2⁵² itself is still inside a binade with ULP = 1.

Terms used.
ULP (unit in the last place): the gap between a float and its next representable neighbor at that magnitude; for float64 where e is x's binade exponent.
Binade: the set of floats sharing one exponent value, a half open interval containing exactly 2 52 (float64) evenly spaced representable values.
Machine epsilon; 2⁻⁵² for float64 (Number.EPSILON), 2⁻²³ for float32. The standard relative precision yardstick.
Relative error: error expressed as a fraction of the true value, magnitude independent, contrast with absolute error, which is not.
Significant decimal digits: how many leading decimal digits of a float's value are meaningful; 15 17 for float64, 7 for float32, derived from.
Integer cliff (2 53): the magnitude beyond which not every integer is representable in float64, because ULP exceeds 1 there.

Going deeper.
Goldberg's What Every Computer Scientist Should Know About Floating Point Arithmetic formalizes ULP and relative error rigorously in its "Rounding Error" section, the source this whole lesson traces back to, and worth reading directly once the mechanics here feel solid.
IEEE 754 2008/2019 defines the format parameters (52/23 mantissa bits) that fix epsilon's exact value for each format; Rung 10 revisits this table for float16 and bfloat16.
Language references for the actual constants: Number.EPSILON (JS), sys.float info.epsilon (Python), (C++), (Rust), worth confirming they all agree it's 2⁻⁵².

Check yourself.
Why does ulp(1,000,000.0) come out roughly a million times larger than ulp(1.0), rather than being the same for all "large ish" numbers?
What's the difference between machine epsilon and Number.MIN VALUE, and why does confusing them break tolerance based comparisons?
Why is "15, 17 significant decimal digits" really one underlying fact rather than two separate ones?
At exactly x = 2⁵³, is x + 1 representable as a distinct float64 value? Why or why not, and how does that differ at x = 2⁵²?
If you only had absolute error tolerance available (no relative error concept), what would go wrong comparing a result near 10⁻⁸ versus a result near 10⁸ with the same fixed tolerance?

Answers
Spacing within a binade is, and e for 1,000,000 is about 19 (since 2¹⁹ ≈ 524,288 and 2²⁰ ≈ 1,048,576), versus for 1.0, a difference of 20 in the exponent means the spacing differs by a factor of 2²⁰ ≈ 1,000,000. It's not "large ish" that matters, it's the specific binade, which is why ULP must be computed per value, not looked up from a size category.
Machine epsilon is, the gap between 1.0 and its next neighbor, used as a relative precision yardstick applicable (approximately) at any magnitude. Number.MIN VALUE is the smallest positive representable float overall (a subnormal near zero, covered in Rung 6), a fixed absolute floor, unrelated to relative precision anywhere else on the number line. Using MIN VALUE as a comparison tolerance would accept almost any two distinct floats as "equal" nowhere except right at zero, while using it elsewhere is meaningless.
Both numbers come from the same 53 bits of stored precision (52 fraction bits + 1 implicit bit). 15 digits is the floor of rounded down conservatively (always safe distinguishability), 17 digits is the ceiling needed to guarantee any float64 round trips through decimal text exactly. Same bit budget, two different guarantees about what you can do with it.
At x = 2⁵³, x is the start of a new binade where ulp = 2, so x + 1 rounds to x itself, not representable as distinct. At x = 2⁵², the binade still has ulp = 1 (that binade spans 2⁵², 2⁵³)), so x + 1 = 2⁵² + 1 is exactly representable and distinct from x.
Near 10⁻⁸, a fixed tolerance like 1e 6 would be far larger than the actual values involved, so it would call almost anything "equal" (false positives, tolerance too loose relative to the actual magnitude). Near 10⁸, that same 1e 6 tolerance is far smaller than a single ULP at that magnitude, so it would reject even bit identical or trivially rounded results as "not equal" (false negatives, tolerance too tight relative to the actual magnitude). One fixed absolute number can't be simultaneously right at both scales.

TL;DR.

ULP (unit in the last place) is the gap between a float and its nearest representable neighbor, and that gap isn't constant, it doubles at every power of two binade boundary, because a fixed 52 bit fraction field covers a doubling range at each successive exponent. Machine epsilon is just ulp(1.0) (2⁻⁵² for float64, Number.EPSILON), promoted to a named constant because it's the standard relative error yardstick, relative error stays roughly constant across magnitudes even though absolute ULP size doesn't. Float64's 53 bits of precision (52 stored + 1 implicit) work out to roughly 15, 17 significant decimal digits and to an "integer cliff" at 2⁵³ where ULP first exceeds 1 and odd integers stop being representable. Every number in this lesson is a direct, mechanical consequence of the bit layout from Rung 3, nothing here is a separate rule bolted on top.


Part 10. Special Values And Subnormals.

The Edge Zoo: Specials and Subnormals.
The two reserved exponent patterns from the bit layout aren't wasted space, they're where infinity, NaN, signed zero, and gradual underflow all live.

Tier: 6/10 The Edge Zoo: Specials and Subnormals Lesson handle:

Intuition.

Back in Rung 3 you learned the IEEE 754 layout: sign, biased exponent, mantissa. You also noticed, maybe just as a footnote, that the exponent field has two patterns that don't behave like the others: all zeros and all ones. Every "normal" float uses an exponent field somewhere in between, with an implicit leading 1 bit tacked onto the mantissa. The all zeros and all ones patterns are carved out, reserved, and given entirely different meanings.

That reservation is not an afterthought. It's the single design decision that turns floating point from "a way to store numbers" into "a closed arithmetic system that can represent its own failure modes." Divide by zero? There's a bit pattern for that (Infinity). Compute 0/0 or sqrt( 1)? There's a bit pattern for that too (NaN). Need a number so small it would round to zero but you still want to know its sign or preserve a little precision on the way down? There's a bit pattern for that (subnormals). Need to distinguish "approached zero from the positive side" from "approached zero from the negative side"? Even zero itself has a sign bit, and it's meaningful.

Think of it as a zoning ordinance. Normal exponent values are the residential neighborhoods, well behaved houses with an implicit "1." prefix everyone agrees on. The two boundary zones (all zeros, all ones) are rezoned for special purposes: one becomes a "ramp" down toward nothing (subnormals, plus true zero), the other becomes a "wall" for things that have left the number line entirely (infinities, and the non numbers, NaN).

This lesson is about touring that zoo systematically: what lives in each reserved zone, why it was designed that way, and where it bites you in real code, comparisons that silently fail, JSON round trips that turn into null, and a barely documented performance cliff that has caused real production slowdowns.

What's actually happening.

The exponent field has four zones, not one.

Recall the float64 layout: 1 sign bit, 11 exponent bits, 52 mantissa bits. The 11 bit exponent field can hold values 0 through 2047. Rung 3 told you the biased exponent range for normal numbers runs from 1 to 2046 (unbiased 1022 to +1023), reconstructed as:

That leaves exponent field = 0 and exponent field = 2047 unused by normal numbers. IEEE 754 assigns both of them double duty, split by whether the mantissa is zero or nonzero:

(The NaN split between quiet and signaling isn't literally spelled out as a hard requirement of the standard's encoding in one universal bit position, different processors have used the convention differently historically, but the overwhelmingly dominant modern convention, and the one x86, ARM, and JavaScript's underlying double all follow, is: top mantissa bit set = quiet, clear = signaling. The key takeaway for you as an engineer is the behavioral distinction, which is exact: signaling NaNs trap or raise an exception when touched by arithmetic; quiet NaNs silently propagate. In JavaScript you will only ever see quiet NaNs, there's no way to construct a signaling NaN from JS.)

Every one of these zones exists because exponent field = 0 and exponent field = 2047 would otherwise be wasted, and because engineers needed defined behavior for edge cases that are mathematically unavoidable: dividing by zero, subtracting infinity from infinity, representing a number too small to normalize.

Infinity: the exponent 2047, mantissa zero zone.

and are exact, first class float64 values, not error codes, not sentinels bolted on top. The bit pattern is exponent field = 2047 (all ones), mantissa = all zeros, sign bit set accordingly.

Why build this in rather than throwing an exception on divide by zero? Because IEEE 754 was designed for numerical code running in tight loops, simulations, signal processing, graphics, where halting execution on every edge case is unacceptable. Infinity lets computation continue with a well defined value that still participates correctly in comparisons ( is true) and most arithmetic. You get to inspect the result afterward instead of crashing mid computation.

Overflow is what produces Infinity organically: when a computed result's magnitude exceeds what the largest normal float64 ( 1.8 no 10 308) can represent, the correctly rounded result rounds to Infinity rather than to the largest finite value. This is deliberate, rounding overflow to the max finite value would silently understate results by an unbounded amount; rounding to Infinity makes the loss of information visible.

NaN: the exponent 2047, mantissa nonzero zone.

Same exponent field (2047), but now the mantissa is nonzero. This is "Not a Number", the encoding for results that have no sensible value on the real number line.

There isn't one NaN bit pattern, because the mantissa can be any nonzero value (2 52 1 possibilities per sign, in float64), NaN is actually a huge family of distinct bit patterns that are all treated as "not a number" by hardware and language semantics alike. Some of those spare mantissa bits have historically been used to carry diagnostic payloads (which operation produced this NaN), though JavaScript doesn't expose that to you.

The famous consequence. IEEE 754 mandates that NaN compares unequal to everything, including itself. This isn't a JavaScript quirk, it's the standard's own rule, and every IEEE 754 conformant language exhibits it. The reasoning: NaN represents "the result of an operation that has no defined numeric value." Two NaNs, even if they happen to share a bit pattern, don't represent "the same missing value" in any meaningful sense, think of it like two different undefined results from two different failed computations. Treating them as equal would imply a false claim of sameness.

That asymmetry is the standard interview gotcha, and it's also a real bug source: silently returns 1 (uses internally) while works correctly (uses the SameValueZero algorithm, which special cases NaN). If you need to detect NaN, use, never, and be wary of the global isNaN, which coerces first.

Signed zero: the exponent 0, mantissa 0 zone.

Zero itself has a sign bit. and are distinct bit patterns (exponent field all zero, mantissa all zero, sign bit differs), yet:

Why keep a sign on zero at all, instead of collapsing to one representation? Because signed zero preserves the sign of an underflowed or limiting result, which matters for a class of numerical algorithms (particularly ones involving branch cuts in complex arithmetic, and IEEE 754's own requirement that operations behave consistently as values approach zero from either direction). The clearest observable case:

If zero had no sign, would have to equal, throwing away information about which direction a computation approached zero from, information that downstream code (especially anything doing sign sensitive branching near a limit) might depend on. typically arises from multiplying or dividing a negative number by something that rounds toward zero, e.g., or a negative value underflowing to zero.

(or the bit level trick ) is how you detect it when it matters; and deliberately treat and as equal for ordinary comparison, because in the vast majority of code the distinction is noise, not signal.

Subnormals: the exponent 0, mantissa nonzero zone.

This is the zone that resolves a gap normal floats can't cover. Recall the smallest positive normal float64 has exponent field = 1 (unbiased exponent 1022) and an implicit leading 1. What about numbers smaller than that but still nonzero? Without a special rule, floating point would jump straight from that smallest normal value down to exactly zero, a cliff, not a ramp.

Subnormals (also called denormals) fill that cliff. When the exponent field is all zeros, the implicit leading 1 is dropped, the value is now interpreted as (note: exponent is fixed at 1022, not 1023; this is a standard convention that keeps the transition from normal to subnormal continuous in spacing). As the mantissa bits count down from all ones to all zeros, the represented value shrinks smoothly toward true zero instead of jumping to it. This is called gradual underflow.

Subnormals ramp gradually down to zero instead of leaving a cliff below the smallest normal float.

The tradeoff: subnormals buy you that graceful ramp, but they pay for it in precision. A subnormal has fewer significant bits than a normal number of similar magnitude, the further you get into subnormal territory, the fewer of the 52 mantissa bits are actually contributing meaningful precision, because leading bits are effectively forced to zero. At the very bottom, the smallest subnormal (, roughly 4.9 no 10 324) has only a single bit of precision.

Without subnormals, IEEE 754 would exhibit what's sometimes called "flush to zero" behavior at the boundary: any result computed to be smaller than the smallest normal number would round straight to zero, even when a somewhat precise nonzero answer was available. That would also break a useful invariant that numerical analysts rely on: if and only if. Without gradual underflow, two distinct normal numbers close enough together could subtract to exactly zero incorrectly, or worse, an epsilon style comparison near the smallest magnitudes could give inconsistent results. Subnormals close that gap.

The subnormal performance cliff.

Here's the part that shows up in production incident reports rather than textbooks: on many CPU architectures (this has been extensively documented on x86/x87 and SSE hardware, though the exact behavior is chip and generation dependent), arithmetic on subnormal operands is handled by a slow microcode path rather than the fast normal number circuitry, because the hardware's fast path assumes an implicit leading 1 that subnormals don't have. Depending on the operation and generation, this can mean an order of magnitude or more slowdown compared to the equivalent operation on normal range numbers.

This has bitten real systems: audio processing pipelines where a decaying signal (like reverb tail or an exponential envelope) asymptotically approaches zero and lingers in subnormal range for many samples, silently tanking throughput; physics simulations where values decay toward zero and stay there. The typical fix is either flushing tiny values to exact zero once they're below a meaningful threshold (some hardware even exposes a "flush to zero" / "denormals are zero" mode you can enable for exactly this reason, at the cost of losing gradual underflow's guarantees), or restructuring the computation to avoid lingering near zero.

JavaScript doesn't give you direct control over flush to zero mode, that's a hardware/runtime level setting, not something exposed to JS code, but the awareness matters: if a hot numeric loop is mysteriously slow and the values involved are extremely small, subnormals are worth investigating as a hypothesis, the same way you'd suspect deoptimization or GC pressure.

Putting the whole zone map together.

The exponent field's two reserved boundary values (0 and 2047) are each split in two by whether the mantissa is zero.
Common misconception: "NaN is JavaScript's version of null/undefined for numbers, and Infinity is just a big made up number the language invented as a fallback." Both are wrong in the same way: NaN and Infinity are not language level hacks bolted onto numbers, they're exact IEEE 754 bit patterns defined by the hardware standard itself, reproduced identically (down to ) in every conformant language: Python, Java, C, Rust, all of it. JavaScript didn't invent this behavior; it inherited it from the standard its number type is built on.

The workflow (copy this).

When you hit unexpected behavior involving zero, infinity, or NaN, work through this checklist rather than guessing:
Identify which zone produced the value. Divide by zero or overflow becomes Infinity. An operation with no real answer (0/0, ∞ ∞, sqrt of negative) becomes NaN. A tiny result becomes check if it's subnormal or flushed to exact zero.
If it's NaN, trace it to its source instead of comparing against it. is always false, don't write that code. Use to test, and if NaN is propagating unexpectedly through a pipeline, log/inspect before the suspected operation, not after, since NaN silently poisons everything downstream.
If it's ±0, decide whether the sign matters for your logic. For 99% of code, being true is exactly right and you should not touch it. Only reach for if you have a specific numerical reason (e.g., you're implementing something sign sensitive near a limit, like complex plane branch logic or serializing a value where vs is meaningful to a downstream consumer).
If it's Infinity, decide whether it's a legitimate mathematical result or a bug signal. Infinity from in a rate calculation might mean "divide by zero guard needed"; Infinity from legitimate overflow in a huge sum might be expected. Either way, check for it explicitly with rather than assuming arithmetic downstream will "just work" (it usually propagates Infinity silently, same as NaN, until a comparison or formatting step exposes it).
If performance is suspiciously bad in a numeric hot loop with values trending toward zero, consider subnormals. This is a last resort hypothesis, not a first guess, check normal suspects (allocation, deopt, algorithmic complexity) first. But if the values genuinely are landing in the 10 308 to 10 324 range and staying there across many iterations, that's a real, documented cause.

Produce the artifact.

Write a short JavaScript scratch file, that demonstrates each zone concretely, this cements the taxonomy far better than reading about it.

Run it with and read the output alongside the zone table above until each line's why is obvious without looking it up.

Pitfalls.
Writing to test for NaN. This is always false, no matter what x is, a silent no op bug. Use.
Using the global isNaN instead of. The global version coerces its argument to a number first, so is true (because coerces to NaN, then that's NaN) even though obviously isn't NaN the numeric value in the way you probably meant. does no coercion.
Assuming NaN propagation will throw or be visible immediately. It doesn't, NaN silently infects every arithmetic operation it touches  and only becomes visible when something checks for it, formats it, or compares against it. Bugs involving NaN often surface far from their source.
Confusing "the value is zero" with "the value is exactly the number 0 with no sign information." is a real, distinct bit pattern; code that serializes floats (to JSON, to a database, to a wire format) and needs bit for bit fidelity has to consciously decide whether to preserve or normalize the sign of zero. produces the string, silently discarding the sign, usually fine, occasionally a real bug for anyone round tripping numeric state.
Treating subnormals as a purely theoretical curiosity. They're rare in typical application code, but they are a documented, real cause of numeric loop slowdowns in audio, DSP, and simulation code, don't dismiss the hypothesis reflexively if you're chasing a mystery slowdown in code that computes values trending toward zero.
Assuming every language's NaN is bit identical or behaves identically at the microcode level. The behavioral contract (NaN!== NaN, propagation, quiet vs signaling distinction) is standard and portable. The exact bit pattern chosen for a particular NaN, and low level details like which operations trap on signaling NaNs, can be platform and compiler dependent, don't assume you can compare raw NaN bit patterns across systems for anything meaningful.

Terms used.
Reserved exponent pattern, an exponent field value (all zeros or all ones) excluded from the normal "implicit leading 1" interpretation and given special meaning instead.
Signed infinity (±Infinity), the IEEE 754 encoding for a magnitude exceeding the representable range, or the result of dividing a nonzero number by zero; exponent field all ones, mantissa zero.
NaN (Not a Number), the encoding for the result of an operation with no defined real number value (0/0, ∞ ∞, sqrt of a negative); exponent field all ones, mantissa nonzero.
Quiet NaN vs signaling NaN, quiet NaNs propagate silently through further arithmetic; signaling NaNs are meant to trap/raise on use. JavaScript only produces and consumes quiet NaNs.
Signed zero (+0 / 0), two distinct bit patterns both representing the value zero, differing only in the sign bit; treats them as equal, Object.is does not.
Subnormal (denormal) number, a number represented with exponent field all zeros, where the implicit leading 1 is dropped and the exponent is fixed at the minimum normal exponent, allowing gradual representation of magnitudes below the smallest normal float.
Gradual underflow, the property, enabled by subnormals, that floating point magnitudes shrink smoothly toward zero rather than jumping directly from the smallest normal value to zero.
Overflow, a computed result whose magnitude exceeds the largest representable finite value, rounding to Infinity.
Underflow, a computed result whose magnitude is smaller than the smallest representable subnormal, rounding to exact zero (or, in the subnormal range, represented with reduced precision).
Flush to zero / denormals are zero, a hardware/runtime mode (not exposed in JS) that rounds subnormal results straight to zero to avoid the slow microcode path, trading gradual underflow correctness for speed.
SameValueZero, the equality algorithm used internally by things like and Map/Set keys, which treats NaN as equal to itself (unlike ) but still treats and as equal (unlike Object.is).

Going deeper.
Goldberg's What Every Computer Scientist Should Know About Floating Point Arithmetic has a dedicated section on special values and gives the formal rationale for why IEEE 754 mandates them rather than leaving divide by zero and similar cases as undefined behavior, worth reading once you've internalized this lesson's taxonomy, since it explains the design philosophy (making exceptional conditions representable rather than fatal) rather than just the encoding.
If you want to see the subnormal performance cliff for yourself, benchmark a tight loop that repeatedly halves a float64 starting from a normal value, timing the iterations before and after it crosses into subnormal range, the slowdown is measurable on most consumer x86 hardware, though magnitude varies by generation and by whether the runtime/OS has flush to zero enabled by default.
The next lesson (Rung 7, Rounding Modes) explains how a computed result actually lands on one of these bit patterns in the first place, i.e., what happens between "the true mathematical answer" and "the nearest representable float64," which is the mechanism that produces overflow to Infinity and underflow to subnormal or zero in the first place.

Check yourself.
Why does IEEE 754 give zero a sign bit, when is true for virtually all practical comparisons? Name one concrete situation where the sign of zero is observable.
is false. Is this a JavaScript specific quirk, a bug, or something else, and what's the correct way to test whether a value is NaN?
What's the structural difference between how a normal float64 and a subnormal float64 reconstruct their value from sign/exponent/mantissa? Specifically, what happens to the implicit leading 1?
A tight numeric loop that repeatedly decays a value toward zero (like an audio envelope) gets mysteriously slow only once the values get extremely small. What's the leading hypothesis, and why would it apply specifically to small but nonzero values rather than to zero itself?
Which reserved exponent field value(s) does Infinity share with NaN, and what single bit pattern feature distinguishes the two?

Answers
Signed zero preserves the direction a computation approached zero from, which matters for sign sensitive downstream logic (e.g., branch cuts near a limit). The clearest observable case in JS: but, dividing by the two zeros gives opposite signed infinities. is the direct way to detect it; deliberately ignores the distinction.
It's neither a JS bug nor a JS specific quirk, it's mandated by the IEEE 754 standard itself and appears identically in every conformant language. NaN represents "no defined numeric value," and two NaNs aren't considered "the same missing value" just because they might share a bit pattern. Test with, not (always false) and generally not the coercing global isNaN.
A normal float64 has an implicit leading 1 that isn't stored in the mantissa bits, reconstruction is. A subnormal has exponent field all zeros, which signals that the implicit leading 1 is dropped entirely; reconstruction becomes (a fixed minimum exponent), letting the represented magnitude shrink gradually toward zero as mantissa bits go to zero, instead of jumping straight from the smallest normal value to zero.
The leading hypothesis is the subnormal performance cliff: many CPUs handle arithmetic on subnormal operands via a slow microcode path because the fast path circuitry assumes the implicit leading 1 that subnormals lack. It applies specifically to small but nonzero (subnormal) values, not to exact zero, because exact zero is its own reserved pattern handled by the fast path just fine, it's the range between the smallest normal number and true zero that triggers the slow path.
Both Infinity and NaN use exponent field = 2047 (all ones). They're distinguished by the mantissa: all zeros mantissa means Infinity (sign bit says which one); any nonzero mantissa means NaN (with the top mantissa bit conventionally distinguishing quiet from signaling).

TL;DR.

The IEEE 754 exponent field's two boundary values, all zeros and all ones, aren't leftover encoding space, they're a deliberate zoning plan. All ones with a zero mantissa gives you signed Infinity (from overflow or divide by zero); all ones with a nonzero mantissa gives you NaN, a whole family of "not a real number" bit patterns that famously fail against themselves and silently poison any arithmetic they touch, test with, never. All zeros with a zero mantissa gives you signed zero, where and are distinct bit patterns that compare equal under but reveal themselves through or Object.is. All zeros with a nonzero mantissa gives you subnormals, numbers that drop the implicit leading 1 and ramp gradually down toward true zero instead of leaving a representational cliff, at the cost of both precision (fewer effective mantissa bits) and, on much real hardware, a documented performance penalty from a slow microcode path. Four reserved zones, one shared design principle: make every edge case in floating point arithmetic representable and inspectable, rather than fatal or silently wrong.


Part 11. Rounding Modes.

Rounding Modes and Correct Rounding.
IEEE 754 doesn't just tolerate rounding error, it makes a precise, auditable promise about exactly how much of it you get, every single time.

Tier: 7/10 Rounding Modes and Correct Rounding Lesson handle:

Intuition.

You already know, from Rung 4, that because the two literals get rounded on the way in and the addition rounds again on the way out. What you haven't seen yet is the rulebook that governs how each of those roundings happens. It isn't ad hoc. It isn't "whatever the CPU felt like." IEEE 754 nails down a small, finite set of rounding modes, and it makes an extraordinarily strong guarantee for the five basic operations (add, subtract, multiply, divide, square root): the hardware computes as if it had infinite precision, and then rounds that one infinitely precise answer to the nearest representable float, using whichever rounding mode is active.

That "as if infinite precision, rounded once" promise is called correct rounding, and it's the reason floating point arithmetic is reproducible rather than merely approximate. Two different correctly rounded implementations of float64 addition, on two different chips, running the same two inputs, will produce bit for bit the same output. That's not an accident of good engineering, it's a spec requirement.

This lesson is about the mechanism behind that promise: the four rounding modes, why the default one (round to nearest, ties to even) is shaped the way it is, the tiny extra bits of information (guard, round, sticky) that hardware carries around specifically to make correct rounding possible, and the one place where even IEEE's guarantee quietly breaks down, chaining two roundings together, or asking for something the standard never promised in the first place (like sin or exp).

What's actually happening.

The problem rounding solves.

Every basic arithmetic operation on two floats can produce a true mathematical result that needs more mantissa bits than the format has room for. Multiply two 52 bit mantissa numbers together and the exact product can need up to 104 bits. Divide one float by another and the exact quotient can be a non terminating binary fraction (same repeating fraction phenomenon as from Rung 1, just happening mid calculation instead of at input time). The hardware has to throw bits away. Rounding is the rule for which representable float you land on when you throw those bits away.

The naive approach, always round toward zero, i.e. just chop off the extra bits (truncation), sounds simple but is a trap. Truncation always rounds in the same direction (down in magnitude), so errors accumulate in one direction over a long computation. Sum a million truncated values and the error doesn't average out to zero, it drifts, monotonically, in whichever direction truncation biases. IEEE 754 rejects truncation as the default for exactly this reason and instead requires round to nearest, with a specific tie breaking rule, as the default mode.

The four rounding modes.

IEEE 754 defines four rounding direction attributes. Every conforming implementation supports all four; the default at program start is the first one.

(The decimal values above are for intuition, the real mechanism operates on binary mantissas, worked below, but the shape of the rule is identical in base 2.)

Round toward zero is truncation, and it's still in the standard because some algorithms want it explicitly (interval arithmetic uses toward +∞ and toward ∞ together, computing both a guaranteed lower and upper bound for the true answer, that pairing is the main real world reason the directed modes exist at all). But for everyday arithmetic, the stuff and and every JavaScript, Python, Java, C, and Rust float operation does by default, round to nearest, ties to even is what runs, essentially always, on essentially every machine you'll touch.

Why ties to even, specifically.

"Round to nearest" is obvious when there is a nearest value. The interesting design decision is what happens on an exact tie, when the true result sits precisely halfway between two representable floats, like decimal 2.5 sitting exactly between 2 and 3.

You might guess "round half up" (the rule most people learned in grade school). IEEE 754 deliberately rejects that. Round half up has the same drift problem as truncation, just at a smaller scale: if you round a long sequence of exact ties, "round half up" pushes every single one of them upward, so the ties themselves accumulate a directional bias.

Ties to even breaks the tie by looking at the digit (bit) that would be kept, and choosing whichever candidate makes that final bit 0 (even). Decimal analogy: 2.5 becomes 2 (2 is even), 3.5 becomes 4 (4 is even), 4.5 becomes 4, 5.5 becomes 6. Round half the ties down and half up, and, critically, which half is determined by data, not by a fixed directional preference. Over a large population of ties, the up rounds and down rounds roughly cancel, so the statistical drift that plagues "always round up" or "always truncate" doesn't appear. This is the same reason your high school teacher may have mentioned "banker's rounding", it's the identical idea, and IEEE 754 adopted it for the identical reason: it's the rounding rule with the least long run bias.
Common misconception: "Round to nearest" and "round half up" are the same thing. They agree on every non tie value, the disagreement is only on exact ties, which is a narrow case, but it's precisely the case where a directional rule introduces bias and ties to even doesn't.

Correct rounding: the promise for the five basic operations.

IEEE 754 requires that, and be correctly rounded: the hardware must produce the exact mathematical result of the operation on the exact input values, and then round that single infinitely precise value to the nearest representable float using the active rounding mode. Not "a good approximation of the rounded result", the actual, provably correct rounding of the actual, exact answer.

This gives you a hard error bound for any one of those five operations: the result is off from the true mathematical answer by at most half a ULP (unit in the last place, from Rung 5) at the result's magnitude. Not "usually." Not "on average." At most, always, guaranteed by the standard. That bound is what makes numerical analysis of floating point algorithms tractable at all, Goldberg's paper builds its entire error propagation machinery on this single fact. Without a hard per operation bound, you couldn't reason about accumulated error in a multi step calculation; you'd just be guessing.

It's worth sitting with how strong this promise actually is, because it's easy to undersell. The hardware doesn't get to say "close enough", it must behave as if it computed with infinite precision and rounded exactly once. That "infinite precision" phrasing isn't rhetorical fluff; it's operational. The chip has to produce a result indistinguishable from what you'd get by computing the exact rational answer and then applying the rounding rule.

How the hardware actually does this: guard, round, and sticky bits.

Computing genuinely infinite precision is obviously impossible, so how does hardware satisfy the "as if infinite precision" promise with finite circuitry? The trick is that for round to nearest, you don't need infinite precision, you only need just enough extra information to know which side of the rounding boundary you're on, and whether you're exactly on a tie or merely close to one. That turns out to require exactly three extra bits beyond the stored mantissa, computed during the operation and then discarded once rounding is applied:
Guard bit (G): the first bit beyond the precision the format stores, literally the next bit of the true result.
Round bit (R): the second bit beyond stored precision.
Sticky bit (S): NOT a single true bit of the result, it's the logical OR of every bit beyond the round bit. It just answers "is there anything nonzero further out, no matter how far?"

Together, G, R, and S are enough to place the true result into exactly one of three buckets relative to the rounding boundary, closer to the lower representable value, closer to the higher one, or exactly on the tie, which is exactly what round to nearest needs to decide:

Three cheap bits, guard, round, sticky, are all real hardware needs to implement exact ties to even rounding.

Walk the branches once to see why three bits, not two, are necessary. If G=0, the discarded portion is less than half a ULP, so you're already closer to the truncated value, round down (this is the majority case). If G=1 and either R or S is 1, the discarded portion is more than exactly half a ULP, so you're closer to the value one ULP up, round up. The only remaining case is G=1, R=0, S=0: the discarded portion is exactly half a ULP, a genuine tie, which is the one case where the ties to even rule kicks in and you look at the last kept bit's parity.

The sticky bit is what makes this scale to arbitrarily long results with only three bits of hardware state: it doesn't matter how many nonzero bits are hiding beyond the round bit, or what pattern they form, the only fact that affects rounding is whether any of them are nonzero. OR ing them all into one bit as they're shifted out captures exactly the fact that matters and discards everything that doesn't.

Worked example: adding mantissas that don't line up.

Rounding shows up whenever an operation produces more precision than the destination format can hold, the most common trigger is addition/subtraction of two floats with different exponents, because before you can add the mantissas, you have to shift the smaller exponent one right until the exponents match, and that shift pushes bits off the bottom.

To make this legible by hand, use a toy format with a 4 bit mantissa (real float64 uses 52 bits, same mechanism, just too many digits to walk through on paper). Suppose you're adding:

Shifting right by 4 to align exponents with gives. Now line the mantissas up and add, keeping every bit that falls out the bottom as the extra precision:

The result's mantissa has 8 fraction bits, but the format only stores 4. Split it at the 4 bit boundary: the kept part is, and the first bit beyond that, the guard bit, is the next. The round bit is the following, and the sticky bit is the OR of everything after that (, becomes sticky = 1).

Running it through the flowchart above: G = 1, and R or S = 1 (sticky is 1), so this lands in the "more than halfway, round up" branch, regardless of the tie breaking rule. The kept mantissa rounds up to. That's correct rounding in action: the hardware carried exactly the 3 extra bits it needed, no more, and used them to reproduce the same answer infinite precision would have given.

Double rounding: the hazard of rounding twice.

Correct rounding is a guarantee about one rounding step. It says nothing about what happens if you round a result once, then round that rounded result again to a narrower format. This sequence, called double rounding, can, in rare cases, land on a different (and wrong) final value than rounding the original exact result directly to the narrow format in one step.

The classic scenario: an intermediate computation happens in extended precision (historically, x87 FPUs on x86 computed in 80 bit extended precision internally even when the source values and destination variable were float64), and the 80 bit result is correctly rounded to 80 bit precision, then that value is rounded again down to 64 bit precision when it's stored. Each individual rounding step is itself correct, but the composition of the two isn't guaranteed to match what a single direct 64 bit rounding would have produced, because the first rounding can nudge a value just past a rounding boundary that the second rounding then respects, when a direct single rounding would have landed on the other side of that boundary.

This is exactly the class of bug that made 32 bit x86 floating point notoriously inconsistent across compilers and optimization settings for years, whether a value got spilled to memory (forcing a 64 bit round) or stayed in an 80 bit register (deferring rounding) depended on register allocation decisions the programmer didn't control, so the same source code could produce different final bits depending on compiler flags. It's a large part of why modern instruction sets (SSE2 on x86 64, essentially all of ARM) compute directly in the destination format instead of a wider intermediate one, it makes single rounding, not double rounding, the normal case, and restores the reproducibility that correct rounding is supposed to buy you.

The takeaway isn't "double rounding is common" (in normal float64 JavaScript/Python/Java arithmetic today, it mostly isn't, because the hardware computes directly at destination precision), it's that correct rounding is only transitively safe across one hop. Any time a computation pipeline rounds an intermediate value and then rounds again, treat the final bits as slightly less trustworthy than a single hop correctly rounded result, and don't assume associativity or reproducibility across different rounding paths to the same nominal precision.

What correct rounding does not cover.

The correct rounding guarantee is scoped to exactly five operations: add, subtract, multiply, divide, and square root. IEEE 754 does not require correctly rounded results for transcendental functions, sin, cos, exp, log, pow, and friends. This isn't an oversight; it's a genuinely hard open problem known as the Table Maker's Dilemma: to guarantee correct rounding for an arbitrary transcendental function, you'd need to know, in the worst case, an unbounded number of digits of the true infinite precision result, because there's no general way to bound in advance how close the true result might land to a rounding boundary. Proving a specific correctly rounded implementation exists for a specific function at a specific precision is possible (and some libraries, like crlibm, do it), but it's expensive enough that most general purpose math libraries don't guarantee it, and different libraries (glibc's libm vs. a browser's JS engine vs. a GPU's transcendental unit) can legitimately return results that differ in the last bit or two for the same input.

Practical consequence: if you need bit for bit reproducibility for across two machines or two library versions, IEEE 754 does not promise you that the way it promises it for. That's a property of the specific math library, not the standard.

The workflow (copy this).

A repeatable way to reason about rounding when you're staring at a suspicious float result:
Identify which operation produced the value. Is it one of the five correctly rounded operations, or a transcendental (sin, exp, pow.)? This tells you whether you get the half ULP guarantee at all.
Check the rounding mode in effect. Almost always round to nearest ties to even (the default everywhere from JavaScript to C to Python), but if you're in a numerical/scientific computing context, verify, some libraries let code change the rounding mode, and a stray change leaks into every subsequent operation on that thread.
If it's a correctly rounded op, trust the half ULP bound and stop looking for a "bug" in the single operation. The result is exactly the nearest representable float to the true answer, any surprise you're seeing is either expected rounding (Rung 4/5 territory) or a bug upstream of this operation, not in it.
If multiple roundings chained together (extended precision intermediate, repeated compound operations, mixed precision libraries), suspect double rounding before assuming a single operation is broken.
If it's a transcendental function and you need reproducibility, don't assume it, pin the library/version, or accept last bit variation as normal.

Produce the artifact.

Predict, then verify, a round to nearest ties to even decision by hand, then confirm it against a running engine.
Pick two decimal values whose sum requires more mantissa bits than float64 can store and where you suspect the extra bits land close to a tie (any two large magnitude irrational looking decimals work, e.g. two 15 digit numbers with different scales).
By hand or with a calculator, work out, in binary, the true, unrounded, infinite precision result of the operation you chose.
Identify where the 53rd significant bit (52 mantissa + implicit leading 1) falls, and read off what would be the guard, round, and sticky bits.
Using the flowchart in this lesson, predict whether the hardware rounds up, down, or (if it's an exact tie) applies ties to even.
Run the actual operation in a JavaScript console (node, or any browser devtools) and inspect the result's exact bit pattern (you already have a decode routine from Rung 3, reuse it, or use / a hex dump helper) to confirm your hand predicted rounding direction matches what the engine actually produced.

Getting your hand prediction to match the engine's actual bits, including on a case you deliberately construct to be a near tie, is the checkpoint, it means you've internalized the G/R/S mechanism rather than just read about it.

Pitfalls.
Assuming "round to nearest" always means "round half up." They differ only on exact ties, but that's exactly the case people get wrong when they reason from grade school rounding intuition instead of the ties to even rule IEEE actually specifies.
Blaming a correctly rounded operation for "wrong" output. If the operation is one of the basic five and the rounding mode is the default, the result is provably the nearest representable float. The bug, if there is one, is somewhere else, an earlier rounding, a different formula, an algorithm sensitive to cancellation (next lesson's topic).
Expecting transcendental functions to be bit reproducible across libraries. Math.sin on two different runtimes, or even two versions of the same runtime, can legitimately differ in the last bit or two. That's not a bug in either one, the standard never promised correct rounding there.
Ignoring rounding mode state as a hidden global. In languages/libraries that expose rounding mode control (common in C/C++ numerical code, less common in JS/Python), a rounding mode set by one piece of code silently changes the behavior of every subsequent floating point operation on that thread until it's reset. Treat it like any other ambient mutable state.
Conflating truncation with "rounding down." Truncation (round toward zero) rounds negative numbers up in magnitude toward zero, not down, truncates to, not. "Toward zero" and "toward ∞" only agree for positive numbers.
Assuming double rounding can't happen to you because you're not writing x87 assembly. It's rarer in modern default precision arithmetic, but it resurfaces anywhere a pipeline mixes precisions, mixed float32/float64 accumulation, compensated summation algorithms implemented carelessly, some GPU reduction kernels. Recognize the pattern (round, then round the rounded value again to a narrower format) rather than the specific x87 history.

Terms used.
Correct rounding, the guarantee that produce the exact mathematical result rounded exactly once, per the active rounding mode; introduced this lesson.
Round to nearest, ties to even (also "banker's rounding"), the default IEEE 754 rounding mode: nearest representable value, and on exact ties, whichever candidate has an even (0) last stored bit.
Round toward zero / +∞ / ∞, the three directed rounding modes; toward zero is truncation.
Guard, round, sticky bits (G/R/S), the three extra bits of state hardware carries during an operation, beyond the stored mantissa, sufficient to implement correct round to nearest rounding without infinite precision.
Double rounding, rounding a value once (typically to an extended intermediate precision) and then rounding that already rounded value again to a narrower final precision; can occasionally produce a different result than a single direct rounding.
Table Maker's Dilemma, the open problem that makes correctly rounded transcendental functions (sin, exp, etc.) expensive/impractical to guarantee in general, because the worst case distance between a true result and a rounding boundary can require arbitrarily many digits to resolve.
ULP (unit in the last place), the gap between adjacent representable floats at a given magnitude; carried over from Rung 5, used here as the unit for the half ULP correct rounding error bound.

Going deeper.
Goldberg's What Every Computer Scientist Should Know About Floating Point Arithmetic has a dedicated section on rounding modes, the guard digit argument, and a worked proof sketch of why a single guard digit suffices for addition/subtraction error bounds, this lesson's G/R/S walkthrough is a hands on version of that argument.
The IEEE 754 2008/2019 standard text itself defines the four rounding direction attributes formally (§4) and the correct rounding requirement for basic operations (§5), useful if you ever need to cite chapter and verse in a design review.
Kahan's writings (William Kahan was the primary architect of IEEE 754) on the x87/double rounding saga are the primary source for why SSE2 replaced x87 as the default floating point path on x86 64, worth reading if double rounding shows up in a real debugging session.
crlibm and similar "correctly rounded libm" projects are the concrete answer to the Table Maker's Dilemma for specific functions at specific precisions, if a project genuinely needs correctly rounded transcendentals.

Check yourself.
Why does IEEE 754 use ties to even instead of "round half up" as the default tie breaking rule?
You're told an addition operation produced a result with guard bit 1, round bit 0, sticky bit 0. What does that tell you about the true, unrounded result's position relative to the two nearest representable floats, and what does ties to even do next?
What's the difference between round toward zero and round toward negative infinity, and on which sign of input do they actually differ?
Why can double rounding produce a different result than a single direct rounding, even though each individual rounding step is itself "correct"?
Why doesn't IEEE 754 require Math.exp or Math.sin to be correctly rounded, when it requires it for, and?

Answers
Round half up always breaks ties in the same direction, so over a long sequence of exact ties the rounding error accumulates a directional bias. Ties to even breaks ties based on the data (parity of the kept bit), so up rounds and down rounds on ties roughly balance out over a large population, eliminating that systematic drift.
G=1, R=0, S=0 means the discarded portion is exactly half a ULP, an exact tie between the truncated value and the value one ULP up. Since it's an exact tie, ties to even looks at the last kept bit: if it's already 0 (even), round down (keep as is); if it's 1 (odd), round up to make it even.
Round toward zero always moves the result toward 0 in magnitude (never increases magnitude); round toward negative infinity always moves the result toward the more negative end of the number line. For positive numbers, "toward zero" and "toward ∞" are the same direction (down). They diverge only for negative numbers: 2.9 rounds to 2 under toward zero (magnitude decreases, toward zero) but to 3 under toward ( ∞) (moves further negative).
Each rounding step individually satisfies its own precision's correct rounding rule, but the first rounding can shift the value to just the "wrong" side of a rounding boundary for the second rounding, a boundary that a single direct rounding straight from the exact result to the final precision would have resolved differently. Correct rounding is only a guarantee about one hop, not the composition of two hops.
Correctly rounding a transcendental function in general requires knowing, in the worst case, an unbounded number of digits of the true result to determine which side of a rounding boundary it falls on (the Table Maker's Dilemma), there's no general algorithm that bounds this in advance for arbitrary functions and precisions, making a blanket guarantee impractical for general purpose math libraries, unlike the five basic operations where the exact result is always a bounded precision computation away.

TL;DR.

IEEE 754 defines four rounding modes, round to nearest ties to even (the default, everywhere), and three directed modes (toward zero, toward +∞, toward ∞). Ties to even beats "round half up" because it doesn't introduce a systematic directional bias across many ties. The five basic operations  are required to be correctly rounded: computed as if with infinite precision, then rounded exactly once, guaranteeing at most half a ULP of error, a hard bound that all of floating point error analysis leans on. Hardware achieves this with just three extra bits per operation, guard, round, and sticky, which together are enough to tell whether the true result is below, above, or exactly on a rounding boundary. This guarantee covers exactly one rounding hop: chain two roundings together (double rounding, historically an x87 hazard) and the composed result can occasionally diverge from a single direct rounding. And the guarantee never extends to transcendental functions like sin or exp at all, the Table Maker's Dilemma makes correctly rounded transcendentals expensive enough that most libraries don't promise them, so don't expect bit for bit reproducibility there.


Part 12. Catastrophic Cancellation.

Catastrophic Cancellation and Error Propagation.
Subtracting two nearly equal floats doesn't create new error, it deletes the correct digits and hands you what's left: the noise.

Tier: 8/10 Catastrophic Cancellation and Error Propagation Lesson handle:

Intuition.

Imagine you and a friend each estimate the height of a flagpole to the nearest centimeter: you say 1000 cm, your friend says 999 cm. Now someone asks "what's the difference between your estimates?" You say "1 cm." But your measurement error was ±1 cm each, so the true difference could be anywhere from 1 cm to 3 cm. Your answer of "1 cm" carries 100%+ relative error, even though each individual height estimate was accurate to within 0.1%.

Nothing went wrong in the subtraction. 1000 999 = 1 is exactly correct, given the numbers you subtracted. The problem is that the inputs already had error baked in from measurement, and subtracting two nearby quantities takes a small absolute error and divides it by a much smaller result, so the relative error explodes.

This is catastrophic cancellation, and it is the single most common way ordinary looking floating point code produces garbage. Rung 7 told you every basic operation (+, x, /, sqrt) is correctly rounded, the result is the true mathematical answer for the exact inputs given, rounded once, off by at most half a ULP. That guarantee is real and it is not the problem. The problem is that "the exact inputs given" are themselves often already rounded approximations of some true value you actually wanted, and subtraction is uniquely good at exposing exactly how wrong those approximations were.

What's actually happening.

Say you have two floating point values that are themselves approximations of true real numbers x and y:

When you compute x̂ ŷ, IEEE 754 correctly rounds that subtraction, but it's rounding x̂ ŷ, not x y. Expand it:

The second term, is the absolute error carried over from wherever x̂ and ŷ came from. Its size doesn't change because you subtracted, it's roughly bounded by either way. What changes is the denominator you're comparing it against. The relative error of the result is:

If x and y are close together, is small, so the same absolute error now represents a huge fraction of the answer. If x and y are far apart, is close to and the relative error stays roughly ε, same as any other operation. Nothing is wrong with the subtraction instruction, the operation is still correctly rounded to within half a ULP of its own inputs. The catastrophe is entirely about what those inputs were carrying in from earlier.

Benign cancellation is subtraction of values that carry no prior rounding error, say, two exactly representable integers, or two floats you know are exact. is exactly, full stop, no amplification, because there was no hidden error to amplify. Catastrophic cancellation specifically means: the inputs are themselves already approximate (measured, computed, or accumulated through prior floating point operations), they are close in value, and the subtraction promotes their pre existing error to relative dominance in the result.
Common misconception: "Floating point subtraction is imprecise." No, subtraction is exact when both operands are representable and their difference is too (Sterbenz's lemma even guarantees exact results for many nearby value subtractions). The imprecision was already sitting in the operands from earlier steps; subtraction's only crime is refusing to hide it anymore.

Three classic cases.

1. The quadratic formula. The textbook formula is numerically unstable whenever, because then, and one of the two branches computes or as a subtraction of two nearly equal numbers.

Running (roots should be roughly and ):

The naive small root, is wrong in its second significant digit, true value is. That's roughly 25% relative error from a "correctly rounded" formula. The fix (the numerically stable rewrite): compute the root with the same sign as b first, avoiding the cancellation, then get the other root via the product of roots identity:

No subtraction of nearby quantities ever happens. Same math, same inputs, dramatically different numerical behavior.

2. vs. Algebraically identical. Numerically, not even close when x and y are near each other, because the naive form squares two big nearly equal numbers (losing precision in the squaring) and then cancels, while the stable form computes directly from the original, un squared inputs, where it's often exact or nearly so, and then multiplies, which doesn't cancel:

(True value: with works out to, so the stable form is closer, and both are less accurate than you'd expect from "correctly rounded" arithmetic, but the naive form degrades faster as x and y converge.)

3. Naive variance (sum of squares formula). The one pass formula looks efficient, one loop, running sums of x and. But when the mean is large relative to the spread of the data, and are two huge, nearly equal numbers, and subtracting them cancels almost everything useful:

The naive formula didn't just lose precision, it produced a negative variance, which is mathematically impossible (variance is a sum of squares, always ≥ 0). That's the tell tale sign of catastrophic cancellation gone all the way wrong: an answer that violates an invariant the true math guarantees. The fix is the two pass algorithm (compute the mean first, then sum in a second pass) or, for streaming data where you can't store everything, Welford's online algorithm, which updates a running mean and sum of squared deviations incrementally without ever subtracting two large similar numbers.

Error accumulation in loops and summation order.

Cancellation is the dramatic, single step version of a more general problem: error accumulation. Every floating point addition rounds, and when you fold many values into a running accumulator one at a time, each rounding error can compound. In the worst case, naive left to right summation of N numbers accumulates error that grows roughly linearly with N.

Floating addition is also not associative: can give a different bit pattern than, because each parenthesization rounds at a different intermediate point. This isn't a rare corner case:

Same six numbers, same true mathematical sum, two different floating point answers depending purely on the order you add them in. This is why compilers generally will not reorder floating point additions under standard optimization flags (it would change results), and why parallel reduction (summing a large array across multiple threads/GPU cores) is a genuine reproducibility hazard: different thread counts or scheduling can produce a different summation order, hence a different rounding path, hence a different final answer for supposedly deterministic code. This is a real, practical source of run to run variance in GPU trained ML models.

Two standard mitigations:
Pairwise (divide and conquer) summation: recursively sum the left half and right half, then add the two partial sums. This bounds error growth to roughly instead of, because no single accumulator ever absorbs the full magnitude imbalance of the whole array.
Kahan compensated summation: keep a running "lost bits" compensation term c alongside the sum s. Each iteration, subtract the compensation from the next value before adding, then recover what got rounded off and fold it back in next time:

Summing one million copies of (exact expected total: ):

Naive summation is off in the 8th significant digit after a million additions. Both Kahan and pairwise summation recover the exact answer for this case. Neither is "more correct arithmetic" in the IEEE sense, each individual in all three versions is still correctly rounded, they're different algorithms for combining N correctly rounded operations so the accumulated error stays small instead of compounding.

Nearby operands only turn dangerous when they're already carrying rounding error, check both conditions before you worry.

The workflow (copy this).
Spot the subtraction. Scan for (or, or a sqrt/division chain that resolves to one) where a and b are computed quantities, not literals you typed by hand.
Ask if they can be close. For the actual input domain your code will see, can a and b land near each other? If they're always far apart in magnitude, there's no cancellation risk, skip to step 5.
Ask if they're already approximate. Are a and b themselves results of prior floating point math, measurements, or accumulated sums? If both are exact integers or exact literals, cancellation here is benign, skip to step 5.
Rewrite to avoid the subtraction, or bound the error. Look for an algebraic identity that reaches the same answer without differencing two near equal approximate quantities (difference of squares factoring, the stable quadratic root formula, two pass or Welford variance). If summing many terms, switch to pairwise or Kahan summation instead of a naive running total.
Verify against a higher precision or exact reference. Compute the same quantity with more bits (e.g., a BigInt/rational path, or just a case where you know the exact answer) and diff against your production formula on a case engineered to be adversarial, inputs deliberately close together, or a long accumulation loop. If your production formula produces a negative variance, a NaN where none belongs, or a wildly wrong low order digit on the adversarial case, you found a live cancellation bug, not a hypothetical one.

Produce the artifact.

Run this in Node (or any JS runtime) to see all four classic cancellation patterns side by side, with real numbers:

Try it on data engineered to be adversarial (large mean, tiny spread, for variance; a million small additions, for summation) and watch naive and stable versions diverge exactly as shown above.

Pitfalls.
Thinking "correctly rounded" means "no error can appear." Each operation is correctly rounded relative to its own inputs. If those inputs already carry error, correct rounding of the operation does nothing to protect you, it faithfully computes the (now badly conditioned) subtraction of already wrong numbers.
Assuming subtraction is the only cancellation site. Addition of a large positive and large negative number is the same operation as subtraction in disguise, cancels exactly like.
Trusting a "correct" formula from a math textbook. The textbook derives formulas for correctness over the reals, not numerical stability in finite precision, the quadratic formula and one pass variance are both mathematically exact and both numerically dangerous.
Reordering floating sums "for speed" without checking correctness. Compiler optimizations and parallel reductions that reassociate additions change results, not just performance. If your code depends on bit for bit reproducibility, this is a real hazard, not paranoia.
Testing only with well separated or well behaved inputs. Cancellation bugs hide until an adversarial input arrives (mean drifts up, two prices converge, a search algorithm's bracket narrows). Test explicitly with near equal operands and long accumulation loops, not just typical case data.
"Just add more decimal places" as a fix. Extra precision (e.g. switching float32 to float64) shrinks ε and delays the problem but doesn't eliminate it structurally, a badly conditioned formula fed close enough inputs will still cancel catastrophically at any fixed precision. The fix is the algorithm, not the width.

Terms used.
Cancellation, loss of significant digits when subtracting two nearby values.
Benign cancellation, cancellation of exact or error free operands; the result carries no amplified error.
Catastrophic cancellation, cancellation of operands that already carry rounding/measurement error, amplifying that error's relative weight in the result.
Condition number (informal use here), how sensitive a formula's output is to small changes/errors in its input; an ill conditioned formula (like the naive quadratic root or naive variance) massively amplifies small input errors.
Numerically stable rewrite, an algebraically equivalent formula chosen specifically because it avoids operations (usually cancellation) that amplify floating point error.
Pairwise summation, divide and conquer summation that recursively sums halves of an array, bounding error growth to roughly O(log N).
Kahan summation, a compensated summation algorithm that tracks and re injects the low order bits lost on each addition, keeping running error roughly constant instead of growing with N.
Welford's algorithm, an online, single pass algorithm for computing running mean and variance without ever forming a large sum of squares minus a large squared mean.
Associativity (lack thereof), the property that can differ in bit pattern from in floating point, because each grouping rounds at a different point.
Reproducibility hazard, the practical consequence of non associativity: parallel or reordered summation can produce different results across runs, threads, or hardware.

Going deeper.

Goldberg's What Every Computer Scientist Should Know About Floating Point Arithmetic is the canonical treatment of everything in this lesson, its section on cancellation, and its worked derivation of the stable quadratic formula, is the original source most numerical computing textbooks trace back to. It also formalizes the relative error analysis sketched above (the expansion) with full error bounds rather than the intuition level version given here.

Kahan summation is named for William Kahan, the primary architect of the IEEE 754 standard itself (see Rung 3 and Rung 7), it's worth noticing that the person who designed the rounding guarantees also designed one of the standard tools for managing the error those guarantees don't erase. Pairwise summation is the default summation strategy in several widely used numerical libraries (e.g. NumPy's sum) precisely because it gets most of Kahan's accuracy benefit at lower overhead.

The non associativity / reproducibility angle connects forward to Rung 10: mixed precision ML training relies on wide (float32) accumulators specifically to blunt this class of error when summing millions of low precision products, and GPU non determinism from reduction order is an active, practical concern in training reproducibility discussions.

Check yourself.
Why is from two ±1cm error measurements a worse answer, relatively speaking, than either of the two original measurements alone?
What distinguishes "benign" cancellation from "catastrophic" cancellation, is it about the size of the numbers, or something else?
Why does the naive one pass variance formula sometimes produce a mathematically impossible negative number?
Why can and produce different floating point results, and why does that matter for parallel/GPU summation?
If switching from float32 to float64 shrinks the error in a cancellation prone calculation, does that mean the calculation is now "fixed"? Why or why not?

Answers
Because the answer's relative error exploded even though its absolute error didn't change. The ±1cm measurement error is still ±1cm ish in the difference, but now it's being compared against a result of only 1cm instead of 1000cm, so the same absolute uncertainty is now 100%+ of the answer instead of 0.1%.
It's about whether the operands already carry prior rounding/measurement error, not just whether they're numerically close. Subtracting two close, exact numbers is benign (no error to amplify); subtracting two close, already approximate numbers is catastrophic (their existing error becomes dominant in the small result).
Because it computes as two independently rounded large numbers that are nearly equal when the data's mean is large relative to its spread, their difference is a small true value swamped by the rounding error each large term picked up, and that error can push the (mathematically always nonnegative) result below zero.
Each parenthesization rounds at a different intermediate step, and rounding is not associative, so different groupings can land on different final bit patterns. In parallel/GPU summation, different thread counts or chunking produce different groupings/orders, so the same mathematical sum can come out as a different float on different runs or hardware, a real reproducibility hazard, not just a theoretical curiosity.
No. More precision (float64 vs float32) shrinks epsilon and delays how quickly a badly conditioned formula degrades, but a formula that amplifies input error through cancellation will still amplify it, just needing closer inputs, or more loop iterations, to expose the problem again. The actual fix is an algebraically or algorithmically different, better conditioned formula, not more bits.

TL;DR.

Every basic floating point operation is correctly rounded relative to its own inputs, but subtracting two nearby values that are already approximate takes their pre existing absolute error and divides it by a much smaller result, turning a small absolute error into a huge relative one. That's catastrophic cancellation, and it hides in innocent looking formulas: the textbook quadratic formula, and naive one pass variance are all mathematically correct and all numerically dangerous when their inputs converge. The fix is always the same shape, rewrite algebraically to avoid subtracting two near equal approximate quantities (stable quadratic root, difference of squares factoring, two pass or Welford variance) rather than trusting more precision to bail you out. The same error accumulation logic applies to summing many numbers in a loop: naive running sums drift, and because floating addition isn't associative, summation order itself changes the answer, which is why pairwise and Kahan summation exist, and why parallel/GPU reductions are a genuine source of run to run irreproducibility.


Part 13. Safe Comparison And Money.

Comparing Floats and Exact Domains.
Floats hold every integer up to 2 53 exactly, inside that fence compare with; outside it, or with money, change representations, not tolerances.

Tier: 9/10 Comparing Floats and Exact Domains Lesson handle:

Intuition.

By now you know the reflex: never compare floats with. It's good advice for the wrong reason, applied too broadly. The actual rule has two parts, and most people only learned the first one.

Part one: floats that come out of arithmetic, sums, products, anything with rounding in its history, should not be compared for exact equality, because the last rung showed you why lands one ULP away from the literal. That part everyone knows.

Part two, the part that gets skipped: floats that were never computed, a literal you assigned, a loop counter that only ever added whole numbers, a value you round tripped through JSON without touching, carry no rounding error to compare against. on those is not just safe, it's correct, and reaching for a fuzzy epsilon comparison there is a bug waiting to happen, not a safety measure.

And there's a third region entirely, one where the whole floats vs tolerance conversation is the wrong conversation: money. You don't make currency arithmetic safe by picking a better epsilon. You make it safe by refusing to store money in a float at all.

This lesson is about learning to sort every comparison you write into one of three bins, exact safe, tolerance needed, or wrong domain, instead of pattern matching "floats becomes always fuzzy compare" and getting it wrong in both directions.

What's actually happening.

Bin 1: when is actually correct.

Rung 4 established that every finite float is an exact rational number, the fuzziness lives in the operations that produced it, not in the value itself. So the question "is safe here?" reduces to: did this value pass through an operation that could round?

Safe cases:
Assignment, not computation. then later, x was never touched by arithmetic, it's the exact float that represents 5. Compare away.
Integer arithmetic that stays inside the exact integer range. where a, b, c are all whole numbers and their sum doesn't exceed Number.MAX SAFE INTEGER, this is discussed in depth below, but the short version is: float64 represents every integer from 0 to 2 53 exactly, and integer addition/subtraction of values in that range is also exact, because the true mathematical result is itself representable and needs no rounding.
Sentinel and identity checks., (careful, see the signed zero pitfall from Rung 6), (never, that's always false). These compare against exact, specific bit patterns, not "close to" values.
Round tripped values. If you serialize a float to a string with enough digits (17 significant digits guarantees round trip for float64, per Rung 4) and parse it back, the result is bit identical to the original. Comparing the parsed value to the original with is correct.

The unifying test: trace the value's history back to its last computation. If nothing in that history involved rounding, is not just tolerable, it's the more correct choice, a tolerance comparison would silently treat different exact values as equal, which is its own bug.

Bin 2: when you need a tolerance, and why the naive one fails.

Once a value has been computed, added, multiplied, divided, accumulated in a loop, it carries rounding error, typically on the order of a few ULPs (Rung 7's half ULP per operation bound, compounded across however many operations touched it). Now you need "close enough," not "identical." The instinct is:

This is the single most common wrong answer, and it fails in both directions because it picks one absolute distance and applies it at every magnitude, while Rung 5 already showed you that float spacing is not uniform, it doubles at every binade.

It fails at large magnitudes because the epsilon is too small relative to the spacing between adjacent floats out there:

It fails at small magnitudes because the epsilon is enormous relative to the values involved:

The fix is to stop asking "how far apart are they in absolute terms" and start asking "how far apart are they relative to their own size," with a floor for values near zero. This is the standard combined tolerance, the same shape used by numpy.isclose and most scientific libraries:

Read it as two clauses OR'd together:
Relative term, scales the tolerance up with the magnitude of the numbers, so "close" means the same proportion of error at 1e8 as at 1.0.
Absolute term (absTol), a floor that keeps the relative term from collapsing to zero when both values are near zero (where relative error is meaningless, everything near 0 is "infinitely" relatively far from 0).

Picking relTol: a reasonable default is something like 8 10x machine epsilon (Rung 5) if you've done a handful of operations, more if you've done a long accumulation (Rung 8's error propagation bounds tell you how many ULPs of drift to expect). There's no universal correct constant, it depends on how many rounding operations fed into the values you're comparing.

ULP distance comparison.

A second, related technique compares floats by counting how many representable floats lie between them, their ULP distance, rather than by a numeric tolerance at all. Because float64's bit pattern, reinterpreted as a signed magnitude integer, sorts in the same order as the float values themselves (for same sign floats), you can measure "how many steps apart" two floats are directly from their bits:

This is the right tool when you want "these two results agree to within N floating point steps", it self scales with the binade exactly the way relative tolerance does, but it's exact and integer, with no tolerance constant to tune. It's common in numerical library test suites (asserting a fast approximation is within, say, 4 ULPs of a reference implementation) and less common in application code, where a relative+absolute tolerance is usually easier to reason about.

Which comparison to use is a question about the value's history, not its type.

The 2 53 fence: exact integers in floats.

Float64 has 52 explicit mantissa bits plus the implicit leading 1 (Rung 2), giving 53 bits of significand. That means every integer from 0 to 2 53 (9,007,199,254,740,992) is representable exactly, there are enough mantissa bits to hold the full binary value with no rounding, for any integer up to that size. Number.MAX SAFE INTEGER in JavaScript is defined as 2 53 − 1 (9,007,199,254,740,991), the largest integer n such that both n and n + 1 are exactly representable and distinguishable, a slightly conservative but easy to reason about bound.

Past that fence, integers start skipping. At 2 53 the ULP (Rung 5) becomes exactly 2, so 2 53 + 1 is not representable, it rounds to 2 53 (or 2 53 + 2, depending on rounding mode; ties to even from Rung 7 picks 2 53, the even one). Concretely:

This is not rounding error in the fuzzy sense you've been guarding against for the last four rungs, it's a hard representability cliff. Below it, integer is exact and trustworthy. Above it, integers silently collide, and no tolerance comparison fixes that, because the two "different" values you wanted to compare were never distinguishable floats to begin with, the information was lost at the moment of assignment or arithmetic, not at comparison time.

This cliff bites hardest at system boundaries:
JSON has one number type, and in JavaScript that number type is float64. A 64 bit database ID or Snowflake style distributed ID that exceeds 2 53 will silently corrupt when serialized to JSON and parsed by a JS client, not an error, just a different number, often several IDs away from the intended one.
Database primary keys using BIGINT (64 bit) routinely exceed 2 53 in high volume systems. If an API returns those as JSON numbers instead of strings, any JS based client is exposed to the cliff. This is why large ID APIs (Twitter/X's id str, many others) return a string duplicate of the numeric ID.
The fix is not a bigger float or a cleverer comparison, it's changing representation at the boundary: serialize large integer IDs as strings, or use BigInt (which is exact and arbitrary precision, but is its own type, no silent coercion with Number, and JSON doesn't support it natively either, so it typically needs to be a string on the wire regardless).

Bin 3: money, the wrong domain for tolerance entirely.

Money looks like it belongs in "bin 2, pick a good tolerance" and that instinct is the trap. Currency arithmetic has a property no float tolerance can satisfy: it must be exact, not approximately right. $19.99 + $0.01 must equal $20.00 on the nose, every time, because a rounding error discrepancy of a fraction of a cent, multiplied across millions of transactions, is either an accounting failure or (worse) a place where value silently leaks or accrues to whoever wrote the rounding logic.

The reason floats are the wrong tool starts back at Rung 1: most decimal fractions, including nearly every price you'll ever store, don't terminate in binary. $0.10 has the same fate as the 0.1 from Rung 4, a repeating binary fraction, truncated, carrying error from the moment it's typed as a literal. That error isn't a rare edge case for money; it's the default state of nearly every dollar and cents value the instant it becomes a float.

There are three standard fixes, and they trade off differently:

The common thread: all four fixes are about changing what the number is made of, not about how carefully you compare it. None of them involve an epsilon. That's the tell that you're in the right bin, if your money handling code has a tolerance constant anywhere in it, something upstream chose the wrong representation.

Keeping exactness at system boundaries.

Both the 2 53 cliff and the money problem share a root cause: a value that needs to be exact crosses a boundary, a JSON payload, a database column, an API response, that silently coerces it into float64. The fix pattern is the same in both cases:
Identify which values in your schema are "must stay exact" (large IDs, money, anything measured in fixed units where fractional error is unacceptable).
At every serialization boundary, represent those values as something float64 can't corrupt, a string, a DECIMAL column, a BigInt, an integer count of the smallest unit.
Never let those values pass through an intermediate Number/parseFloat coercion, even temporarily "just for a calculation", that's exactly the moment the exactness is lost, and it often doesn't show up until the value in question happens to exceed 2 53 or accumulate enough operations to matter, long after the code that introduced the bug has shipped.
Common misconception: "I'll just use a bigger epsilon to be safe" is not a fix for money or for large integer IDs, those aren't precision problems that a looser tolerance smooths over, they're representation problems where the exact value has already been destroyed before any comparison happens. A tolerance can't recover information that rounding already discarded.

The workflow (copy this).

When you're about to write a float comparison, or design a schema field that might hold money or a large ID, run this checklist:
Ask what produced the value. Pure assignment/sentinel/round trip becomes is correct, stop here.
Ask if it's money, or any domain requiring exact decimal arithmetic (accounting, billing, anything with a legal/contractual "to the penny" requirement). If yes becomes don't use Number/float for storage or arithmetic at all; pick cents as integer, BigInt, or a decimal library, and stop worrying about comparison tolerances, exact types make correct again.
Ask if it's a large integer identifier that might exceed 2 53 (database keys, distributed IDs, timestamps in nanoseconds). If yes becomes serialize as a string or BigInt at every boundary; don't compare with float tolerance, fix the representation.
Otherwise, it's a genuinely computed floating point quantity (measurements, simulation results, ML outputs). Pick a relative+absolute tolerance sized to the number of operations that produced it (more operations becomes looser tolerance, per Rung 8), or use ULP distance comparison if you need a bit level accuracy guarantee for a numeric kernel.

Produce the artifact.

Build a small comparison and money utility module and prove each bin with a runnable case:
Write as a thin wrapper around, used only where a comment justifies why the values are exact (assignment, integer arithmetic under Number.MAX SAFE INTEGER, sentinel checks).
Write using the combined relative+absolute formula above. Test it against both failure modes of a naive fixed epsilon comparison: one case at large magnitude (e.g. two float sums near 1e8 that should agree), one case at small magnitude (e.g. two values near 1e 9 that should not be treated as equal).
Write using the DataView/bit reinterpretation approach above, and use it to verify that and are exactly 1 or 2 ULPs apart (not "close," but a specific, small, countable integer distance), a concrete bridge back to Rung 4.
Write a Money helper (cents as integer is enough for the exercise) with add, subtract, and toDisplayString, and show that prints exactly, then show the same computation done naively in raw floats  printing something with visible trailing digit garbage, to make the contrast concrete.
Add one test demonstrating the 2 53 cliff directly: assert is false (still inside safe range at the boundary) but shows collisions starting just past it, pick the exact boundary values by testing, don't guess.

Pitfalls.
Using a tolerance comparison on values that were never computed. If x and y are both plain assignments, wrapping the comparison in nearlyEqual doesn't add safety, it adds a bug, because now two genuinely different exact values within the tolerance window compare as equal when they shouldn't.
One fixed epsilon for all magnitudes. The single biggest source of comparison bugs in real codebases, shown above at both ends of the scale. If your tolerance constant doesn't scale with the operands, it's wrong somewhere.
Comparing NaN with any operator, including inside a tolerance function. is NaN, and is always false, a naive nearlyEqual silently returns false for NaN inputs instead of surfacing that something upstream produced a NaN at all (Rung 6). Check for NaN explicitly before or after, depending on whether you want it to propagate or be caught.
Reaching for BigInt or a decimal library "just to be safe" everywhere. These have real costs, BigInt is slower for arithmetic heavy code and doesn't mix with Number without explicit conversion; decimal libraries are slower still and add a dependency. Reserve them for the domains that actually need exactness (money, large IDs), not as a blanket replacement for Number.
Storing money as a float "temporarily, just to do a quick calculation." The instant a dollar amount becomes a Number, it may already carry binary fraction error (Rung 1) even before any arithmetic happens, there's no safe temporary float detour for money, not even for display formatting.
Trusting DECIMAL/NUMERIC all the way through the stack. The database layer being exact doesn't help if the ORM, driver, or API layer converts the value to a native float on the way out. Exactness has to survive every hop, not just storage.
Forgetting that JSON has no BigInt or Decimal type. Any exact integer or exact decimal value has to be a string (or a custom encoding both ends agree on) the moment it crosses a JSON boundary, there's no way to preserve BigInt or arbitrary precision decimal through JSON.stringify/JSON.parse without an explicit convention.

Terms used.
ULP (unit in the last place): the gap between a float and its next representable neighbor (Rung 5); used here both as an error bound to size tolerances against and as a direct comparison metric.
Relative tolerance / absolute tolerance: a comparison threshold expressed as a fraction of the operands' magnitude (relative) versus a fixed floor near zero (absolute); combined, they cover both large and small magnitude comparisons.
Number.MAX SAFE INTEGER: 2 53 − 1 in JavaScript; the largest integer guaranteed to be both exactly representable and distinguishable from its neighbor by 1.
Safe integer range: the interval −2 53, 2 53 within which every integer has an exact float64 representation and integer / (staying in range) is exact.
BigInt: a JavaScript primitive for arbitrary precision integers, exact and unbounded, distinct from Number and requiring explicit conversion.
Fixed point representation: storing a value as an integer count of its smallest unit (cents, not dollars) so all arithmetic is exact integer arithmetic.
Arbitrary precision decimal: a numeric type (library or database column) that stores digits in base 10 with an explicit scale, avoiding the binary fraction rounding that affects Number/float for values like 0.10.
System boundary: any point where data changes representation, serialization (JSON), a database round trip, a language/type conversion, and where exactness guarantees must be explicitly re established rather than assumed to survive.

Going deeper.
Goldberg's What Every Computer Scientist Should Know About Floating Point Arithmetic discusses comparison and error bounds in the sections on rounding error and its propagation, read it alongside Rung 7 and Rung 8's material, since safe comparison tolerances are really a downstream consequence of how much error an operation sequence can introduce.
numpy.isclose and math.isclose (Python) are worth reading the source/docs of directly, they implement essentially the combined relative+absolute formula shown here and document their default tolerance choices, which is a good sanity check against inventing your own constants from scratch.
IEEE 754's total ordering predicate (added in the 2008 revision) formalizes a way to compare floats, including signed zeros and NaNs, as a strict total order, relevant if you're implementing sort/comparison for a numeric library rather than an application level equality check.
Language and database documentation for whichever exact decimal type you pick (decimal.js, Python Decimal, SQL DECIMAL/NUMERIC, Java BigDecimal), the concept transfers across languages, but rounding mode defaults and precision limits differ, and money code should never rely on assumed defaults.

Check yourself.
You have two variables, both assigned directly from integer literals with no arithmetic in between. Is safe? Why?

Yes. Neither value passed through an operation that could round, they're the same exact float64 representation of the integer 42, so compares identical bit patterns, not "close" values. Wrapping this in a tolerance function would be a step backward, not a safety improvement.
Why does a single fixed absolute epsilon (like ) fail at both large and small magnitudes? What does each failure look like?

Float spacing (ULP size) grows with magnitude, it doubles at every binade (Rung 5). At large magnitudes, a fixed epsilon that was reasonable near 1.0 becomes smaller than the actual gap between adjacent representable floats, causing legitimately equal computed results to compare as unequal. At small magnitudes, the same fixed epsilon becomes enormous relative to the values involved, causing genuinely different values (e.g. one double the other) to compare as equal. The fix is a tolerance that scales with the operands' magnitude (relative) plus a floor for near zero values (absolute).
Why can't you fix money handling bugs by choosing a smaller, tighter epsilon?

Because the error isn't a comparison problem, it's a representation problem. Most decimal cents values (like $0.10) don't terminate in binary, so the error is already baked into the value the moment it becomes a Number, before any comparison or even any arithmetic happens. No epsilon can recover a digit that rounding already discarded at the point of conversion. The fix is to stop representing money as Number/float at all, integer cents, BigInt, or an arbitrary precision decimal type, which makes exact comparison correct again.
What exactly happens at, and why is this different from ordinary floating point rounding error?

At 2 53 the ULP becomes exactly 2, so consecutive integers past that point are no longer individually representable, and round to the same float and become indistinguishable ( returns true for values that were mathematically different before the float conversion happened). This differs from the "0.1 + 0.2" style rounding error in that it isn't about accumulated arithmetic error, it's a hard representability cliff: past 2 53, entire integers are simply skipped by the encoding, with no amount of careful arithmetic avoiding it.
A large ID API returns database primary keys as JSON numbers. What's the failure mode, and what's the standard fix?

JSON has a single number type, and JavaScript parses all JSON numbers as float64. If a 64 bit database ID exceeds 2 53, it silently loses precision on parse, no error is thrown, the client just ends up with a different (and often colliding) ID than the one the server sent. The standard fix is to serialize large IDs as strings (or a client side BigInt decode) rather than JSON numbers, so the exact value survives the JSON boundary untouched.

TL;DR.

is safe on floats that never passed through arithmetic, assignments, sentinels, round tripped values, integer math under 2 53, and reaching for a tolerance there is a bug, not caution. For values that were computed, a fixed absolute epsilon fails at both magnitude extremes because float spacing scales with magnitude; use a combined relative+absolute tolerance, or ULP distance comparison for bit level guarantees. Float64 represents every integer exactly up to 2 53 (Number.MAX SAFE INTEGER = 2 53 − 1); past that fence, integers silently collide, which breaks large database IDs serialized through JSON unless you carry them as strings or BigInt. Money is not a tolerance problem at all, decimal fractions like $0.10 don't terminate in binary, so the error exists before any comparison happens; fix it by storing cents as integers, using BigInt, or using an arbitrary precision decimal type, at every system boundary the value crosses, not by loosening an epsilon.


Part 14. Precision As Design Decision.

Precision as a Design Decision.
There is no "most accurate" float format, only formats that fit or fight the numbers you're actually going to compute.

Tier: 10/10 Precision as a Design Decision Lesson handle:

Intuition.

Every lesson before this one taught you to read a fixed IEEE 754 format, decode the bits, find the ULP, spot the cancellation, pick a safe comparison. This lesson is different. It asks: who decided the format should be float64 in the first place, and was that the right call?

Most programmers never ask. double is the default in JavaScript, the default in Python, the default in most SQL numeric columns cast from a float. It works, so nobody questions it. But double is one point on a spectrum, and the spectrum has real, non obvious geography. Move to float32 and you halve your memory bandwidth and roughly double your throughput on hardware that supports it, at the cost of 7 decimal digits of precision instead of 15 17. Move to float16 or bfloat16, formats you will not meet in everyday backend code but that dominate machine learning, and you're trading away enormously more precision for enormously more range per bit or throughput per bit, and the trade only makes sense because of something specific about how neural networks are trained.

The people who get this wrong in one direction ship code that's needlessly slow and memory hungry because they reached for float64 out of habit when float32 was indistinguishable for the task. The people who get it wrong in the other direction ship training runs that silently diverge, or scientific simulations that drift into nonsense after a million time steps, because they reached for a narrow format without understanding what it was built to sacrifice.

This lesson is the payoff for the whole ladder: now that you know what a mantissa bit buys you (Rung 2 3), what an exponent bit buys you (Rung 3, Rung 6), what ULPs and epsilon actually measure (Rung 5), and how error compounds through cancellation and repeated rounding (Rung 7 8), you can look at a format's bit budget and predict, before you run anything, whether it will hold up for a given workload.

What's actually happening.

The bit budget, restated as a budget.

Recall the layout from Rung 3: a float spends its bits on three things, a sign bit, exponent bits, and mantissa (fraction) bits. The exponent bits set your dynamic range: how big and how small a number you can represent at all. The mantissa bits set your precision: how many significant digits you get once you've picked a magnitude. These are in tension only in the sense that the total bit count is fixed, every bit you hand to the exponent is a bit you take from the mantissa, for a given total width.

That tension is the entire lesson. Format designers do not choose bit widths at random; they choose them for a target workload, and the choice tells you what that workload needs most.

Same bit count, opposite bets: float16 spends its exponent bits sparingly to buy mantissa precision; bfloat16 spends generously on exponent to match float32's range and gives up almost all the mantissa for it.

Read that table as two separate 16 bit formats making opposite bets with the same budget. float16 keeps float32's mantissa to exponent ratio roughly intact by scaling everything down proportionally, it's a "smaller float32," useful when your values live in a bounded, known range (this is why float16 originated in graphics: pixel values, texture coordinates, framebuffer colors, all naturally bounded between 0 and 1 or similar). bfloat16 ("brain float," originally from Google's work on TPUs) makes a much stranger bet: keep float32's exponent field exactly, same 8 bits, same range, same overflow/underflow thresholds, and just chop the mantissa down to 7 bits. It is literally float32 truncated: take a float32 bit pattern, keep the top 16 bits, throw away the bottom 16, and you have a valid bfloat16 (modulo rounding). That truncation relationship is why conversion between float32 and bfloat16 is nearly free in hardware, no rescaling, no re biasing, just drop bits.

Why ML tolerates so little precision but demands so much range.

This is the part that looks paradoxical until you think about what a gradient is. In neural network training, you are not trying to represent a physical quantity to fifteen significant figures. You are computing millions of partial derivatives and accumulating them into weight updates. Two properties of that process matter:
Gradients and activations can differ by many orders of magnitude across layers and across training steps. Early in training, or in poorly normalized networks, some gradient values can be extremely large while others are minuscule. If your format's exponent range is too narrow, values underflow to zero or overflow to infinity, and once a gradient is zero, that weight stops learning; once it's infinity, it corrupts everything downstream. This is a range problem, and it's why float16 (with its narrow 10 5 to 65504 range) is dangerous for training: real gradients regularly fall outside that window, silently flushing to zero (underflow) or blowing up to infinity (overflow).
The network is a statistical, iterative, error correcting system. A single weight being off by 0.4% because bfloat16 only gave you 2 3 decimal digits of precision does not, on its own, break training, the way a single wrong bit would break, say, a bank balance. Millions of stochastic gradient descent steps average out individual rounding noise. The network is not a precise calculation whose final answer must be exact, it's a hill climbing search that tolerates a noisy compass as long as the compass roughly points downhill and the terrain (the value ranges) doesn't disappear on it.

Put those together and the design becomes obvious in retrospect: ML training would rather lose mantissa bits than exponent bits. It can absorb precision noise; it cannot absorb range clipping. That is exactly the trade bfloat16 makes, and it's why bfloat16, not float16, became the default low precision training format on modern accelerators, despite float16 technically offering more precision per bit. Precision that gets discarded by the statistics of training is wasted precision; range that clips a gradient to zero is a training run quietly going nowhere.
Common misconception: "16 bit float" is not one format. float16 and bfloat16 are both 16 bits wide and both showed up in the same ML toolchains, but they split those bits between exponent and mantissa completely differently, and they fail in opposite ways, float16 fails by clipping range (underflow/overflow), bfloat16 fails by losing precision (coarser rounding). Picking one when you meant the other is a real, easy to make bug, not a rounding error.

Mixed precision: spending the budget differently at different points in the pipeline.

Nobody trains a real model purely in float16 or bfloat16 end to end, that would still lose too much. Modern training uses mixed precision: different parts of the computation get different formats, chosen for what that specific operation needs.
Weights, activations, and gradients during the forward/backward pass: computed and stored in the low precision format (float16 or bfloat16) to save memory bandwidth and go faster on hardware with dedicated low precision math units (tensor cores, matrix multiply units).
Accumulation: when you multiply and sum many low precision numbers (as a matrix multiply or convolution does internally), the running sum is kept in float32 even though the inputs are float16/bfloat16. This matters directly because of Rung 8, repeated addition into a fixed precision accumulator is exactly the scenario where rounding error compounds, and summing thousands of terms in a 10 bit mantissa would drift badly. Widening just the accumulator, while keeping the inputs narrow, captures almost all the speed and memory win while avoiding almost all the compounding error cost.
Master weights: an extra full precision (float32) copy of the model's weights is kept and updated by the optimizer. Weight updates in SGD family optimizers are often tiny relative to the weight's own magnitude (a learning rate times a gradient). Rung 5 tells you why this matters: past a certain magnitude, the ULP of a low precision format is larger than the update you're trying to apply, the update would just vanish, added and rounded straight back to the same value. Keeping a float32 master copy means the tiny update has enough mantissa bits below it to actually register, and the low precision working copy is re derived from the master copy each step for the actual forward/backward math.
Loss scaling: float16's narrow exponent range creates a specific failure mode, gradients, especially early in backpropagation, can be small enough to underflow to zero in float16 even though they're numerically meaningful. The fix is to multiply ("scale up") the loss by a constant factor before backpropagation, pushing all the gradients up into float16's representable range, then divide the gradients back down by that same factor before applying them to the master weights. bfloat16, having float32's full exponent range, rarely needs this trick, its range is wide enough that meaningful gradients don't underflow in the first place. This is the clearest illustration of the entire lesson: loss scaling is a hand built patch for a range problem that only exists because float16 chose precision over range; bfloat16 doesn't need the patch because it made the opposite choice.

Mixed precision training keeps the fast path narrow and the accumulation/master copy path wide, so speed and correctness live in different formats at once.

Non associativity and reproducibility, at scale.

Rung 8 already established that floating point addition is not associative: can differ from because each addition rounds independently, and which values get combined first changes which roundings happen. On a single CPU core summing a short array, this is a curiosity. On a GPU running a matrix multiply across thousands of parallel threads, it's a design constraint: the order in which partial sums are combined depends on how the work was scheduled across cores that run, and finish, in a nondeterministic order. Run the same training step twice on the same GPU and you can get bit for bit different results, because the accumulation order genuinely differed between runs, not because anything is "wrong," but because non associativity means order is part of the answer.

This matters for engineering practice, not just theory: if you need bit for bit reproducible training runs (for debugging, for regulatory audit trails, for A/B testing a code change without the noise of a different random accumulation order masking the real effect), you generally have to opt into deterministic algorithms explicitly, accepting a performance cost to force a fixed reduction order, because the fast default path is intentionally order flexible.

Picking a representation per workload.

The same reasoning generalizes past machine learning. Every domain has an implicit answer to "what do I need more of: range or precision, and how much does error compounding matter here?"

The pattern across every row: you are not asking "which format is most accurate" in the abstract. You are asking three concrete questions, (1) how wide is the dynamic range my values actually span, (2) how many operations compound before I read the final answer, and (3) does this domain even live in binary, or does it need decimal/integer exactness. Goldberg's paper is the canonical reference for question (2) in particular: its rigorous treatment of error bounds per operation (Rung 7) is what lets you predict, before running anything, roughly how many good digits survive a given algorithm in a given format. In a design review, "we should use float32 here, not float64" or "bfloat16 is fine for training but keep the optimizer state in fp32" are claims you can now actually justify from first principles instead of from habit or cargo culting a tutorial.

The workflow (copy this).

When you're choosing (or reviewing someone else's choice of) a numeric representation, work through this in order:
Does the domain require exact decimal or exact integer semantics? (Money, IDs, counts, anything where "off by a rounding error" is a bug, not noise.) If yes, stop. No binary float format is the answer; go to integer cents, BigInt, or a decimal type (Rung 9). This question dominates every other consideration.
What's the actual dynamic range of the values? Look at real magnitudes the values will take across the whole run, not just typical case. If they can span many orders of magnitude (gradients, physical simulations with fast and slow components), you need a wide exponent field, rule out narrow range formats like plain float16.
How many operations compound before this value is read? A single computed value tolerates whatever precision you give it. A value that's the result of a million step accumulation (Rung 8) needs either high mantissa precision or a compensation technique (Kahan summation, wider accumulator), or both.
Is this value read by a human/business process, or consumed by a statistical/iterative process that self corrects? Iterative, statistical, error tolerant consumers (ML training, Monte Carlo simulation) can absorb far more precision loss than a value that flows straight into a decision or a report.
What does the hardware actually accelerate? If a narrower format has dedicated fast paths (tensor cores for fp16/bf16, SIMD width for fp32) and steps 1 4 don't rule it out, the throughput and memory win is real and usually decisive at scale.
Write the decision down. State the format, the reason (which of the above dominated), and the fallback if it turns out wrong (e.g., "if training diverges, first suspect: switch loss scaling on / check for fp16 underflow before assuming a data or learning rate bug").

Route the decision by exactness first, then range, then how much error compounding the value has to survive.

Produce the artifact.

Take a computation you actually work with, a real one, from your own codebase or a workload you understand (a financial calculation, a game physics step, a data pipeline aggregation, or, if you work anywhere near ML, a training loop), and write a short precision decision note, one paragraph per question from the workflow above, ending in a stated format choice and a one line justification a reviewer could check. Concretely:
Name the computation and what type it currently uses.
Walk questions 1 5 from the workflow against it, answering each in a sentence or two grounded in the actual values involved (not hypothetical ones, look at real magnitudes if you can).
State the recommended format (keep as is, or change) and why, referencing the specific rung concept that drove the decision (e.g., "the 2 53 cliff from Rung 9," "cancellation from repeated subtraction, Rung 8," "range clipping risk, this lesson").
If you'd change the current format, note the one thing you'd want to test to confirm the change doesn't break something (e.g., "verify no downstream code assumes float64 JSON round tripping of these IDs").

This is the artifact a senior engineer actually produces in real design review, not a benchmark, not a math proof, a half page of reasoning that lets someone else check your logic without re deriving it.

Pitfalls.
Assuming "more precision" is always safer. More mantissa bits doesn't help if your problem is a range problem (values overflow/underflow) or an exactness problem (decimal fractions, Rung 1). Diagnose which axis is actually failing before reaching for a wider format.
Using float16 for ML training instead of bfloat16 without loss scaling. float16's narrow exponent range makes gradient underflow a real, silent failure mode. If you must use float16, loss scaling is not optional polish, treat it as required plumbing.
Accumulating a long reduction in the same narrow format as the inputs. Whether it's a naive sum over a float32 array or a hand rolled loop, a long accumulation belongs in a wider format than its inputs, or needs Kahan style compensation (Rung 8), the inputs being "fine" doesn't mean their sum is.
Treating GPU non determinism as a bug. Different results across runs of the same mixed precision training step are often just non associative reduction order (Rung 8) interacting with nondeterministic parallel scheduling, not memory corruption or a code defect. Investigate accordingly before assuming something is broken.
Using bfloat16/float16 for money or IDs because "it's just numbers." Precision for range trades are a machine learning shaped answer to a machine learning shaped problem. They do not generalize to domains that need exactness, that's a different axis entirely (Rung 9), and no format on this spectrum is exact for arbitrary decimal fractions.
Picking a format once and never revisiting it. A format chosen for a training run's activation values may be wrong for that same model's optimizer state, or for a downstream export step. Precision is a per tensor, per stage decision, not a single global setting, mixed precision exists precisely because one size fits all doesn't.

Terms used.
Dynamic range, the ratio between the largest and smallest representable magnitudes; set by the exponent field's width and bias.
bfloat16 ("brain float16"), a 16 bit format with float32's 8 bit exponent and a 7 bit mantissa; produced by truncating a float32's low 16 bits.
float16 (binary16, IEEE half precision), a 16 bit format with a 5 bit exponent and 10 bit mantissa, prioritizing precision over range relative to bfloat16.
Mixed precision training, using different floating point formats for different parts of a computation (narrow for the bulk compute, wide for accumulation and master weights) to trade speed/memory for controlled precision loss.
Loss scaling, multiplying the loss (and thus all backpropagated gradients) by a constant before backprop, then dividing back afterward, to keep small gradient values above a narrow format's underflow threshold.
Master weights, a full precision (typically float32) copy of model weights maintained alongside a low precision working copy, so tiny optimizer updates don't get rounded away.
Non associativity (of floating point addition), can differ from; each addition rounds independently, so grouping/order changes the result (established in Rung 8, revisited here for parallel/GPU reduction).
Tensor core / matrix unit, specialized hardware that performs low precision (fp16/bf16) matrix multiply accumulate operations at much higher throughput than general purpose fp32 arithmetic.

Going deeper.
Goldberg's What Every Computer Scientist Should Know About Floating Point Arithmetic is the canonical reference for the error bound analysis (Rung 7 8 material) that underlies question 3 in the workflow above, when you need to prove how many good digits an algorithm preserves rather than estimate it, this is where the rigor lives.
The IEEE 754 standard itself defines binary16, binary32, binary64, and binary128 formally; bfloat16 is not part of the IEEE 754 standard, it's a hardware vendor convention (originating at Google for TPUs, later adopted broadly) built by reusing float32's exponent field, which is exactly why the truncation relationship to float32 exists.
If you work near ML infrastructure, the automatic mixed precision (AMP) implementations in major deep learning frameworks are worth reading as running code for everything in this lesson's "Mixed precision" section, they implement loss scaling, master weights, and selective per op precision as concrete, inspectable logic rather than abstract description.
Kahan summation and pairwise summation (introduced conceptually in Rung 8) are the general purpose tools for the "wide accumulation" idea in this lesson when you don't have dedicated wide accumulator hardware to lean on.

Check yourself.
Why does bfloat16 keep float32's 8 bit exponent instead of giving it more mantissa bits like float16 does, what specific failure mode is it avoiding?
In mixed precision training, why are master weights kept in float32 even though the forward/backward math runs in a narrower format?
A colleague says float16 is "more accurate" than bfloat16 and should always be preferred. Under what conditions is that true, and why does it break down for gradient values during training?
Why can the exact same mixed precision training step produce bit for bit different results on two separate runs on the same hardware, without anything being broken?
You're asked to pick a numeric type for a new "account balance" field. Walk through the workflow's first question and explain why it short circuits the rest of the analysis.

Answers
Neural network gradients and activations can span many orders of magnitude during training; a narrow exponent range (like float16's) causes small but meaningful values to underflow to zero, silently killing learning for those weights. bfloat16 sacrifices mantissa precision instead, because the iterative, statistical nature of training tolerates precision noise far better than it tolerates values disappearing entirely.
Optimizer updates (learning rate no gradient) are often much smaller than the weight's own magnitude. In a narrow format, the update can be smaller than that magnitude's ULP and get rounded away to nothing when added, the weight would never change. A float32 master copy has enough mantissa bits below the weight's magnitude for tiny updates to actually register; the narrow working copy is re derived from the master copy each step for the fast compute.
It's true when the values in question are bounded to a range float16 comfortably covers (roughly 10 5 to 65504), there, float16's extra mantissa bits genuinely give more precision than bfloat16's. It breaks down for training gradients specifically because they can fall outside float16's narrow range and underflow to zero, a range failure that no amount of "more accurate within range" fixes; bfloat16's wider range (matching float32) avoids that failure even though it has fewer mantissa bits.
Floating point addition is not associative, the order in which partial sums are combined affects the rounded result. On a GPU, thousands of parallel threads combine partial sums in an order that depends on nondeterministic scheduling, so the same logical reduction can genuinely happen in a different order on different runs, producing different but equally valid rounded results.
An account balance requires exact decimal/exact cent semantics, a rounding error of a fraction of a cent is a real bug, not tolerable noise. Since no binary floating point format (float16 through float64) can represent most decimal fractions exactly (this traces back to Rung 1's binary fraction limits), the question isn't "which float format" at all, the answer is to leave binary floats entirely and use integer cents, BigInt, or a decimal type. That's why the workflow puts this question first: it can rule out the entire rest of the format spectrum in one step.

TL;DR.

A floating point format is a fixed bit budget split between exponent (range) and mantissa (precision), and every named format on the spectrum, float64, float32, float16, bfloat16, represents a deliberate bet about which one a target workload needs more of. General computation and long iterative simulations lean on float64's precision to survive compounding error (Rung 8); graphics and most application code do fine on float32's smaller, cheaper footprint; machine learning training specifically needs wide range more than fine precision, because gradients swing across orders of magnitude while the iterative, statistical training process tolerates precision noise, which is exactly the bet bfloat16 makes by keeping float32's exponent and gutting its mantissa. Mixed precision training exploits this by using narrow formats for the bulk of the compute while keeping accumulation and master weights wide, with loss scaling patching float16's narrower range when that format is used instead. None of this generalizes to domains needing exact decimal or integer semantics (money, IDs), those aren't a precision problem at all, and belong outside the binary float spectrum entirely (Rung 9). Choosing a representation is choosing which kind of error you can afford, and writing that choice down, with the reasoning, is the actual deliverable in a design review.


Part 15. Debug.

Floating Point: Debugging at Staff Level.
Floating point bugs almost never live where the wrong number appears, they live upstream, at a rounding, a cancellation, or a representation choice, so the whole game is running the trace backward to the birthplace before you touch a single line.

Most bugs announce themselves at the scene of the crime. Floating point bugs don't. The NaN you see on the dashboard was born forty operations ago; the "off by a penny" total drifted a hundredth of a cent at a time across a million rows; the test that fails only in CI is comparing two values that were always going to differ in the last bit. Debugging this layer is less about reading a stack trace and more about reasoning about where error enters a computation and where it becomes visible, and those are almost never the same place. This playbook is the sequence a staff engineer runs to close that gap fast.

How this layer fails.

Floating point has a small, well defined menagerie of characteristic failures. Learn to recognize them on sight and you've done half the debugging before you open a file.
The stored value surprise. A decimal literal was never representable in the first place, so the "bug" is just the gap between what you typed and what got stored, surfacing through an equality check or a display. This is the most common and the most harmless once understood; see why 0.1 + 0.2 is not 0.3.
The broken equality. Code compares two computed floats with (or a hard coded absolute epsilon) and the comparison flakes: passes for small inputs, fails for large ones, or vice versa. The values are fine; the comparison is wrong.
Catastrophic cancellation. Subtracting two nearby large numbers annihilates the leading correct digits and promotes old rounding error to the front, the answer keeps its magnitude but loses all its significance. Classic homes: the quadratic formula, naive variance. See catastrophic cancellation.
Accumulated drift. A long sum or a stepped integrator loses low bits on every operation, and the error compounds until a total visibly disagrees with a spot check. Non associativity means the order of summation changes the answer.
The NaN contaminant. A single, or produces a NaN that then poisons every downstream computation, so the whole output goes to NaN and the origin is buried.
Silent overflow / underflow. A value grows past the format's max and becomes Inf, or shrinks below the smallest normal and decays into subnormals (with a performance cliff) or flushes to zero, usually with no error raised. See the edge zoo.
The precision cliff. Integers beyond 2 53, or values needing more significant digits than the format carries, start silently skipping, JSON ids collide, database keys round, float32 buffers lose the low digits. See safe comparison, safe integers, and money.
The reproducibility divergence. The same code gives different results on a different CPU, a GPU, a different compiler, or, because rounding mode, evaluation order, fused multiply add, or extended precision registers changed underneath you.
Signed zero and NaN comparison quirks. breaks Array.includes and set membership; is true but is; a sort that assumes a total order trips over NaN.

The triage sequence, the first fifteen minutes.

The order matters because each step either explains the whole bug or cheaply rules out a family, narrowing what's left.

First: print both sides at full precision. Before any theory, force the hidden digits, 17 significant figures, or hex form. This single move resolves the majority of floating point tickets outright, because "these two equal numbers aren't equal" usually becomes "oh, they were never equal, the display rounded them together." You cannot reason about a number you can't fully see, so you make it visible before anything else.

Second: ask whether the value is wrong or just displayed/compared wrong. These are completely different bugs with different fixes. If the stored value is actually correct and only the equality or the formatting is off, you're done thinking about numerics, fix the comparison or the display. If the stored value itself is wrong, you have a real computation bug and continue.

Third: classify the wrongness by magnitude. Is the result off by roughly one ULP (a rounding you should tolerate), off by a factor that smells like lost significance (cancellation), off by a slowly growing amount (accumulation), or nonsensical, NaN, Inf, or wildly wrong (a special value or overflow event)? The size and shape of the error points straight at which family you're in, and each family has a different corner to chase it into. A one ULP error means fix the tolerance; a "lost half the digits" error means find the subtraction; a NaN means hunt the birthplace.

The discipline here is to not skip to fixing. The instinct is to slap an epsilon on the comparison the moment two numbers won't match. But if the underlying value is wrong from cancellation, the epsilon just hides a real bug until a bigger input blows past it. Triage in order, and let the magnitude tell you which playbook to run.

Localizing the fault, cutting the search space in half.

The defining difficulty of this domain is distance: the symptom is far downstream of the cause. Bisection here means finding the operation where a computation stops matching the truth.
Bisect against an exact oracle. Reproduce the calculation in exact arithmetic (Fraction, Decimal, or higher precision mpmath/MPFR) to get ground truth, then walk the float pipeline stage by stage and diff each intermediate against the oracle. The first stage where they diverge is your bug, no guessing. This turns a fuzzy "the answer is wrong" into a precise "step 6 introduced the error."
Bisect the NaN by trapping. For a NaN/Inf that spread everywhere, don't read forward from the symptom, make the first bad operation fault. Enable floating point exception trapping (or promote invalid op warnings to errors) and the process stops at the exact operation that created the NaN, collapsing thousands of downstream steps to one breakpoint.
Bisect by precision. Rerun the whole computation in a wider type (float32 becomes float64, or float64 becomes higher precision). If the bug disappears at higher precision, it's a rounding/cancellation/accumulation problem and you now know it's about bits of significance, not logic. If it persists identically, it's an algorithm bug, not a numerics bug, stop looking at floats. This one test cleaves the entire problem space in two.
Bisect the input range. Many float bugs are magnitude dependent: fine near 1, broken near 1e12 or near 1e 300. Feed the calculation values across the dynamic range and watch where it breaks. The boundary where it flips tells you whether you're hitting the 2 53 integer cliff, an overflow to Inf, or an underflow into subnormals.
Bisect the data set for accumulation bugs. If a sum is wrong, halve the input repeatedly. If the error scales with the count of items, it's accumulation drift (fix with compensated summation); if it's tied to a specific value or a specific pair, it's cancellation or a bad input.

The hard bugs.

Catastrophic cancellation. The nightmare because the result looks plausible, right magnitude, right sign, just quietly missing most of its significant digits. It hides in standard formulas people trust: the quadratic formula when, sample variance via the sum of squares shortcut, any where a and b track closely. A staff engineer corners it by running the calc against an exact oracle to expose the lost digits, then rewrites the algebra to avoid the subtraction, the numerically stable quadratic variant, instead of, a two pass or Welford variance. The fix is never "more precision"; it's a different formula that never forms the dangerous difference. See catastrophic cancellation.

The wandering NaN. Terrifying because it's non local: the crash site is arbitrarily far from the crime. Cornered by making creation loud, not by tracing propagation. Turn on invalid operation trapping in a debug build, reproduce, and the debugger halts you on the birthing or sqrt of a negative. Then the real question is why the input was out of domain, which is usually an earlier cancellation or overflow, so the NaN hunt often uncovers a second bug beneath it.

The reproducibility heisenbug. "Correct on my laptop, wrong in prod / on the GPU / in CI." Maddening because the code is identical. The causes are all environmental: a different rounding mode, a style flag that reorders non associative operations, fused multiply add collapsing two roundings into one, or x87 extended precision registers keeping 80 bits in intermediates on one platform and not another. A staff engineer corners it by pinning the environment, asserting the rounding mode, disabling fast math on the numerically sensitive path, forcing a consistent evaluation order, and by accepting that bit exact cross platform reproducibility is a design goal you must engineer for, not a default you get for free. See rounding modes and correct rounding.

The 2 53 integer cliff. Insidious because it works perfectly for months. IDs, counters, and timestamps stored as float64 (or passed through JavaScript's single number type, or a JSON parser that floats everything) are exact only up to 2 53; beyond that, consecutive integers start sharing a representation. The bug surfaces as two distinct records colliding on the same id, or a snowflake id silently losing its last digits at a system boundary. Cornered by checking isSafeInteger at every boundary and switching the representation to BigInt or a string before the cliff, not after the collision. See safe comparison, safe integers, and money.

The money rounding drift. A slow bleed: fractional cents accumulate across thousands of transactions until the books don't reconcile and finance files a bug. The root cause is representing currency in binary float at all, dollars was never exact. Cornered not by debugging the arithmetic but by changing the representation: integer cents, BigInt, or a decimal type end to end, with rounding applied at explicit, documented points. The debugging insight is that this bug is unfixable in float; it's a representation choice, not a calculation bug.

False trails.

These are the symptoms that reliably send people chasing the wrong cause:
"Floats are imprecise / fuzzy." The most persistent myth. Every finite float is an exact rational number; the imprecision lives entirely in the conversions and operations, never in the stored value. Chasing "float fuzziness" leads to superstitious epsilon sprinkling instead of finding the actual rounding or cancellation.
"Just add an epsilon." Slapping on a failing comparison feels like a fix and often hides a real cancellation bug, the values genuinely diverged because the computation lost significance, and the epsilon just delays the failure until a larger input. Always ask whether the value is wrong before loosening the comparison.
"More precision will fix it." Widening float32 to float64 masks many bugs without curing them; a numerically unstable algorithm is still unstable at double precision, just failing at a larger scale. If wider precision makes the bug disappear, that's a diagnostic clue (it's a significance problem), not a fix.
Blaming the data. When a total is off by pennies, the reflex is to suspect bad rows. Usually the data is fine and the accumulation order drifted, a compensated sum fixes it. Auditing the data first wastes hours.
Blaming the display when the value is wrong (and vice versa). The two failure modes look identical from the symptom. A staff engineer always separates "is the stored value correct?" from "is it shown/compared correctly?" before committing to a fix direction.
NaN "appearing randomly." It never appears randomly; it has an exact birthplace. Treating it as nondeterministic noise instead of trapping the creating operation turns a five minute breakpoint into a day of guessing.

When to stop debugging.

Root causing a floating point bug can be deep, cancellation analysis, cross platform rounding archaeology, and a staff engineer knows when the deep dive is the wrong use of an incident.

Mitigate first when the symptom is customer facing and the cause is a representation choice. If money is drifting or ids are colliding, you already know the class of fix (change the representation) even before you've traced every penny. Stabilize by clamping, by switching the boundary to exact types, or by rolling back the change that introduced the narrower format, then do the full root cause with the pressure off.

Roll back a precision or fast math change immediately if it correlates with the incident. A reproducibility divergence that started with a "harmless" flag, a float32 optimization, or a library upgrade is stabilized by reverting the change, not by understanding every reordered operation live. The revert is cheap and reversible; the deep analysis is not incident time work.

Preserve evidence while you stabilize. Floating point bugs are easy to make un reproducible, the exact inputs, the exact build flags, the exact platform, and the rounding mode are all part of the repro. Before you roll back or clamp, capture the inputs that triggered it at full precision (hex form, not display form), the compiler and platform, and any non default numeric flags in force. A float bug without its exact bit level inputs often can't be reproduced later, so snapshot the trigger the moment you have it, then mitigate.

Know the difference between "close enough" and "wrong." Not every ULP level discrepancy deserves a hunt. If the result is within tolerance for the workload's actual precision needs, the correct staff move is to fix the comparison to be scale aware and move on, the number was never wrong, the test was. Spending a day making a graphics pixel bit exact is effort the domain doesn't reward; spending it on a financial total is non negotiable. Matching the rigor to the domain's real precision budget is itself a staff level judgment, the theme of precision as a design decision.

See also.
Floating Point: Tools, the instruments (full precision printing, bit inspection, ULP probes, exact oracles, NaN traps) this playbook puts to work.
Floating Point: Concepts, the ten rung ladder and the mental models every move above rests on.
C++, where rounding modes, FMA, extended precision registers, sanitizers, and are yours to control and misconfigure.
PyTorch, mixed precision training, bfloat16, loss scaling, and NaN in the gradients debugging at scale.
Payments, Marketplaces & Payouts, where the money representation rules from this guide become non negotiable architecture.


Part 16. Tools.

Floating Point: Tools.
The instruments that let you see the bits a float is hiding, measure the error it introduced, and prove which representation your workload actually needs, before the rounding bug ships.

Floating point has one property that makes tooling non optional: the number never tells you it rounded. A log line prints only when the error happens to escape the display rounding; most of the time it prints and lies to your face. Every tool below exists to pull the truth back out, the exact stored value, the size of the gap, the rounding mode in force, the accumulated drift. A staff engineer reaches for these not to admire the IEEE 754 layout but to answer a specific question fast, usually while something is on fire.

The toolbox at a glance.

Core tools, deeply.

Full precision printing, your first and most used instrument.

Every language's default number to string routine rounds to the shortest decimal that round trips. That is a feature for humans and a trap for debugging: it actively hides the discrepancy you are chasing. The tutorial usage is. The staff usage is to force the extra digits, in JavaScript, or in Python, in C, because seventeen significant digits is the magic number that uniquely pins any float64 (the round tripping fact from why 0.1 + 0.2 is not 0.3). The moment a "0.3!= 0.3" bug lands, you print both operands at full precision, and nine times out of ten the answer is right there: one reads, the other, and you are done arguing about whether floats are "fuzzy."

Python's deserves its own mention: it prints the value as an exact hexadecimal mantissa times power of two string, which is lossless and unambiguous. When you need to paste a float into a bug report and be certain the reader reconstructs the identical bits, hex form is the honest wire format.

Power move: print the difference at full precision and compare it to the ULP at that magnitude. A gap printed as next to a ULP of tells you instantly "this is exactly two ULPs", which reframes the whole investigation from "mystery bug" to "expected rounding, fix the comparison."

Blind spot: full precision printing shows you the stored value, not why it's stored that way, and not how much error a long computation accumulated. It's a snapshot, not a trace. It also can't distinguish "the literal was already wrong" from "the operation rounded", for that you need to compare against an exact reference.

Bit and hex inspection, reading the raw layout.

Sometimes the decimal expansion isn't enough and you need the actual sign/exponent/mantissa fields: to confirm you're looking at a subnormal, to tell a quiet NaN from a signaling one, to see that two "equal" values differ in the last bit. The reliable, language agnostic capability is reinterpreting the same 8 bytes as an integer: struct.pack/struct.unpack in Python, a DataView or a Float64Array aliased to a BigUint64Array in JavaScript, or memcpy into a uint64 t in C++ (never a type punning union, that path is undefined behavior). Once you have the 64 bit integer, the fields are just shifts and masks against the layout from the IEEE 754 bit layout lesson.

For quick one offs, the well known online float inspectors, the ones that render the three colored bit fields live as you type, are faster than writing code and excellent for showing a teammate why looks the way it does.

Power move: compare two floats as integers. Because IEEE 754 was deliberately designed so that adjacent positive floats have adjacent integer bit patterns, subtracting the reinterpreted integers gives you the exact ULP distance, the foundation of a robust ULP based comparison (see ULPs and machine epsilon).

Blind spot: the integer adjacency trick breaks across the sign boundary (negative floats count downward in raw bits) and around zero, so naive integer subtraction lies for mixed sign or near zero pairs. It also tells you nothing about how the value got there.

ULP and spacing probes, measuring the ruler's tick marks.

The single most common floating point mistake in application code is comparing with a hard coded absolute epsilon like, which is far too coarse near zero and far too strict near a billion. The tools that fix this measure the local spacing: Python's returns the gap to the next float above x; steps exactly one float toward y; is the same idea for array types; and Number.EPSILON is the ULP at exactly 1.0, the anchor point of the stretching ruler.

The staff usage is to stop thinking in absolute tolerances and start thinking in "how many ULPs of slop am I willing to accept," then translate that to a scale aware tolerance at runtime. This is the difference between a comparison that works in the test suite and one that survives a customer feeding it values at.

Power move: when a numerical test is flaky, replace the fixed epsilon with a relative tolerance scaled by the magnitude of the operands plus a small absolute floor for the near zero case, the combined form from safe comparison and money. It kills an entire genre of "passes on my machine" test failures.

Blind spot: ULP tolerances tell you two numbers are close; they never tell you the computation was correct. A catastrophically cancelled result can be wrong by millions of ULPs and still sit one ULP away from another equally wrong result. Closeness is not accuracy.

Format introspection, knowing the box before you pack it.

Before you argue about float32 versus float64 versus bfloat16, pull the actual numbers: sys.float info in Python, in C++, for any NumPy type, the / macros in C. These give you epsilon, the largest and smallest representable magnitudes, the smallest normal, and the mantissa bit count, the facts that decide whether your magnitudes will overflow, whether your smallest values will vanish into subnormals, and how many significant digits survive.

The staff usage is to run introspection as part of a format decision, not after a bug. When someone proposes shrinking a simulation to float32 to save memory, you look up that float32 carries roughly 7 significant decimal digits and a max magnitude around 3.4e38, then check those against the workload's dynamic range. Two minutes of finfo beats a week of chasing silent overflow.

Power move: use format introspection to predict the underflow cliff. If your gradients or intermediate products routinely dip below the smallest normal of your chosen type, you know in advance you'll land in subnormals, with their performance cliff and lost precision, which is the exact reasoning behind loss scaling covered in precision as a design decision.

Blind spot: introspection describes the type, not your data. It can't see that your inputs cluster in a range where float32 is plenty, or spike into a range where it isn't. Pair it with actual histograms of your values.

Exact and high precision arithmetic, manufacturing ground truth.

You cannot measure an error without something to measure against. That "something" is an exact or higher precision computation: decimal.Decimal and fractions.Fraction in Python, BigInt in JavaScript, arbitrary precision decimal types on the JVM and in.NET, MPFR / mpmath when you need hundreds of correct bits. Fraction is the purest, it holds the exact rational answer with no rounding at all, so running the same calculation in Fraction and in float and diffing the two is your error measurement.

The other half of this tool's job is production, not debugging: for money and any domain where the decimal digits are the source of truth, you don't measure the float error, you refuse to introduce it, integers as cents, BigInt, or a decimal type end to end, per safe comparison and money.

Power move: reproduce a suspect calculation once in exact arithmetic to get the true answer, then walk the float version operation by operation until the two diverge. The step where they part company is your cancellation or your overflow, you've localized it without guessing.

Blind spot: exact arithmetic is slow and, for irrational results (square roots, transcendentals), can't be truly exact either, it just carries more bits. It's an oracle for finding the bug, almost never the answer you ship in a hot path.

Compensated and ordered summation, the anti drift tools.

Floating point addition is not associative, so the order you sum a large collection changes the answer, and a naive running total loses low bits every time a small addend meets a large accumulator. The tools that fix this are algorithmic: Kahan (compensated) summation carries a running correction term for the bits that fell off; pairwise summation sums in a balanced tree to keep the magnitudes comparable; and Python's math.fsum gives a correctly rounded sum of an iterable, the gold standard when you can afford it.

The staff usage is to reach for these by default in any long reduction, telemetry rollups, physics accumulators, aggregates that still live in float, rather than discovering the drift after the totals visibly disagree with a spot check. See catastrophic cancellation and error propagation.

Power move: when a dashboard total is "off by a few pennies" from a database SUM, swap the naive accumulator for fsum (or Kahan) before you suspect the data. Nine times out of ten the data is fine and the accumulation order was the culprit.

Blind spot: compensated summation fixes accumulation error; it does nothing for cancellation error born from subtracting nearby values, and nothing for a formula that was numerically unstable to begin with. The wrong algorithm, summed perfectly, is still wrong.

FP exception trapping and sanitizers, catching the NaN at birth.

A NaN is a contaminant: once one appears, it spreads through every arithmetic operation it touches, so by the time you see it the origin is buried under a hundred downstream calculations. The tools that fix this make the first bad operation loud. On glibc systems you can enable floating point exception traps (feenableexcept with the invalid / divide by zero / overflow flags) so the process faults the instant a NaN or Inf is created, not where it's finally noticed. UBSan's float cast overflow check catches the related bug of casting an out of range float to an integer. In numeric Python, you can promote invalid operation warnings to errors so the stack trace points at the birthplace.

Power move: in a debug build of a simulation or trainer that "goes to NaN after a while," turn on invalid operation trapping and rerun. Instead of bisecting thousands of iterations, the debugger stops you on the exact, or that started it.

Blind spot: trapping is a development instrument, you generally can't leave it on in production, where a legitimate Inf might be part of normal flow and where the fault would take the process down. It finds where, not why the input was bad.

Choosing under pressure.

"0.1 + 0.2!= 0.3" / two numbers won't compare equal. Full precision print both operands first. The extra digits almost always end the discussion. If they look identical even at 17 digits but still compare unequal, drop to bit inspection, you're chasing a signed zero or NaN quirk, not a rounding gap.

A total or average is subtly wrong / drifts over time. Reach for exact arithmetic to get ground truth, then for compensated summation to fix it. Resist the urge to inspect bits, this is an accumulation order problem, and the bits of any single value are fine.

A NaN or Infinity appeared and spread everywhere. Go straight to exception trapping (or promote invalid op warnings to errors) to catch it at creation. Full precision printing the symptom wastes time; you need the origin, and only a trap reliably gives it to you.

"Works on my machine, wrong on the server / GPU." Suspect rounding mode and evaluation order before anything else. Check the rounding mode register / fesetround, look for a fast math compiler flag reordering your operations, and confirm both sides use the same precision. This is a reproducibility problem, not a correctness of a single op problem.

Setup that pays rent.

The incident is the worst time to be adding instrumentation, so a staff engineer wires the following in before the numbers misbehave:
A full precision logging helper, ready to import. A tiny formatter that prints a float at 17 significant digits (and, ideally, its hex form and local ULP) so that when a bug lands, nobody is fighting the default display rounding. Ship it in the shared utils, not in a chat snippet.
ULP aware comparison in the test harness. Bake a scale relative plus absolute floor comparison into your assertion library from day one. Every hard coded in a test is a future flaky failure waiting for a larger input; centralize the tolerance so you tune it in one place.
An exact arithmetic reference path for critical calculations. For anything money shaped or safety critical, keep a Decimal/Fraction reference implementation next to the fast float path, gated behind a flag, so you can diff production output against ground truth on demand instead of reconstructing the oracle mid incident.
Format decisions written down. When you pick float32 for a buffer or bfloat16 for a layer, record why, the dynamic range you checked, the introspected limits, the underflow headroom, in the code or an ADR. The next engineer (or you in six months) needs the reasoning, not just the type.
Fast math and rounding mode posture pinned per build. Know, and assert in CI if you can, whether any component compiles with fast math relaxations or changes the hardware rounding mode. These are invisible until they cause a cross platform divergence, and then they cost days. Pin them deliberately rather than inheriting them by accident.
NaN/Inf trapping available in debug builds. Have a build flag that turns on floating point exception trapping for local repro runs, so "it goes to NaN eventually" is a five minute breakpoint, not an afternoon of bisection.

The through line: floats round silently and lie by default. Your job before the incident is to install honesty, full precision output, scale aware comparisons, an exact oracle, and a trap that fires at the birthplace of the first bad value, so that when the report arrives, every question you'll ask already has an instrument pointed at it.

For the mental models these instruments operate on, see the concepts ladder; for the playbook that puts them in sequence under pressure, see debugging at staff level.


Part 17. Dictionary.

Floating Point, Dictionary.

Alphabetized terms drawn from the floating point/concepts.md ladder, with obvious siblings added for context.

Absolute error, the raw difference between a computed value and the true value ( computed − exact ), with no scaling by magnitude. It's the wrong tool for judging float error across many magnitudes, which is why relative error and ULP distance matter more.

Associativity (loss of, in floating point addition), floating point addition is not associative: (a + b) + c can differ from a + (b + c) because each intermediate sum rounds separately. This is why summation order matters for accuracy and why parallel/GPU reductions can give run to run different results.

Bfloat16, a 16 bit float format with float32's 8 bit exponent but only a 7 bit mantissa. It trades precision for keeping float32's huge dynamic range, which is why it's the ML training workhorse: gradients need range more than precision.

BigInt, a JavaScript numeric type for arbitrary precision integers, stored separately from Number/float64. It's one way to keep exact integer arithmetic past the 2 53 safe integer boundary.

Binade, the range of float values between one power of two and the next (e.g., 1, 2) or 2, 4)). Within a binade the spacing between adjacent floats is constant; it doubles at every binade boundary.

Catastrophic cancellation, when subtracting two nearly equal floating point values, the leading (correct) digits cancel and whatever rounding error was already present in the operands becomes relatively huge in what's left. The subtraction itself is exact; it just exposes error that was already there.

Cents as integers, a money representation strategy that stores amounts as integer cents (or the smallest currency unit) instead of fractional dollars in a float, sidestepping binary fraction rounding entirely for currency math.

Correctly rounded, the IEEE 754 guarantee that the four basic operations (+, −, no, ÷) and square root return the result as if computed with infinite precision and then rounded once, per the active rounding mode. This bounds the error of any single basic operation to at most half a ULP.

Decimal type (arbitrary precision decimal), a numeric representation (e.g., SQL DECIMAL/NUMERIC, or a software decimal library) that stores digits in base 10 rather than base 2, so decimal fractions like 0.1 are exact. Standard for money and other domains where base 10 exactness matters more than speed.

Double rounding, the accuracy hazard that occurs when a value is rounded once to an intermediate precision and then rounded again to a final precision; the two roundings combined can produce a different (and worse) result than rounding directly from the exact value.

Exponent, the power of two scaling field in a float's bit layout, stored in biased form. It positions the binade the value lives in.

Exponent bias, a fixed offset (1023 for float64, 127 for float32) added to the true exponent before storage, so the stored exponent field is always a non negative integer. This lets floats of the same sign compare correctly using ordinary integer comparison on their bit patterns.

Fixed point representation, a numeric format that reserves a fixed number of bits for the fractional part at a constant scale, rather than letting the "point" float via an exponent. Simpler and exact within its scale, but has far less dynamic range than floating point.

Float16 (IEEE binary16), the IEEE 754 half precision format: 1 sign bit, 5 exponent bits, 10 mantissa bits. Its narrow exponent range makes it prone to overflow/underflow in ML training, which is why loss scaling exists for it.

Float32, the IEEE 754 single precision format: 1 sign bit, 8 exponent bits, 23 mantissa bits, giving roughly 7 decimal digits of precision.

Float64, the IEEE 754 double precision format: 1 sign bit, 11 exponent bits, 52 mantissa bits, giving roughly 15, 17 decimal digits of precision. This is what JavaScript's Number and most languages' default double use.

Floating point representation, storing a number as sign, exponent, and significand (±1.f no 2 e) so the position of the "binary point" varies with the exponent, trading a fixed total number of significant bits for a very wide dynamic range.

Goldberg, David, author of What Every Computer Scientist Should Know About Floating Point Arithmetic (1991), the canonical reference for IEEE 754 error analysis and this study guide's named canon text.

Gradual underflow, the behavior IEEE 754 provides via subnormal numbers: instead of jumping straight from the smallest normal float to zero, values fade out with decreasing precision, softening what would otherwise be an abrupt underflow to zero.

Guard bit, an extra bit of precision kept during an arithmetic operation, beyond the final stored width, so that rounding can be decided correctly. One of the three bits (guard, round, sticky) hardware uses to implement correct rounding.

IEEE 754, the IEEE standard defining binary floating point formats (float16/32/64), their bit layouts, special values, and rounding rules. It's the specification this entire guide is about.

Implicit leading bit, in a normalized float, the leading "1" before the binary point (1.f no 2 e) is never stored, it's implied, which recovers one extra bit of effective precision. Subnormal numbers are the exception: they have no implicit leading 1.

Infinity (±Infinity), the IEEE 754 special value produced by overflow or division by a nonzero number by zero, encoded as an all ones exponent with a zero mantissa. The sign bit distinguishes +Infinity from −Infinity.

Kahan, William, the primary architect of the IEEE 754 standard and namesake of Kahan summation, a compensated summation algorithm for reducing floating point error accumulation.

Kahan summation, an algorithm that tracks a running compensation term to recover precision lost to rounding when summing a long sequence of floats, reducing error far below naive left to right summation.

Machine epsilon, the gap (ULP) between 1.0 and the next representable float above it: 2 52 for float64, exposed in JavaScript as Number.EPSILON. It's the standard reference point for relative rounding error.

Mantissa (significand), the fractional precision bits of a float (52 bits in float64, 23 in float32), interpreted with an implicit leading 1 as 1.f. It determines precision, as distinct from the exponent, which determines range.

Mixed precision training, an ML training technique that does the bulk of multiply accumulate work in a low precision format (float16/bfloat16) for speed, while keeping "master weights" and/or accumulations in float32 to avoid precision loss compounding over many updates.

NaN (Not a Number), the IEEE 754 special value for undefined results (e.g., 0/0, ∞−∞), encoded as an all ones exponent with a nonzero mantissa. By design, NaN compares unequal to everything, including itself, which is why.

Normalized scientific notation, writing a float as ±1.f no 2 e with exactly one nonzero digit before the binary point. Normalization is what makes a given value's bit representation unique (aside from the zero/subnormal exceptions).

Number.EPSILON, JavaScript's built in constant for machine epsilon at float64 precision (2 52 ≈ 2.22e 16), commonly (and often incorrectly, without scaling) used as a fixed tolerance in float comparisons.

Number.MAX SAFE INTEGER, JavaScript's constant for 2 53 − 1, the largest integer float64 can represent such that it and all smaller integers are exact and uniquely addressable. Past 2 53, floats start skipping integers.

Overflow, when a computation's true result exceeds the largest representable finite float magnitude, IEEE 754 rounds it to ±Infinity (under default rounding) rather than wrapping or erroring.

Pairwise summation, a summation strategy that recursively sums a sequence in balanced halves rather than strictly left to right, reducing accumulated rounding error compared to naive sequential summation without the extra bookkeeping of Kahan summation.

Quiet NaN, a NaN variant that propagates silently through further arithmetic without raising an exception; the default NaN produced by most invalid operations (e.g., 0/0).

Relative error, the difference between a computed and exact value, scaled by the magnitude of the exact value ( computed − exact / exact ). Because float spacing scales with magnitude, relative error, not absolute error, is what's roughly constant across a float's range.

Repeating binary fraction, a decimal fraction whose binary expansion never terminates, like 0.1 = 0.0001100110011.₂. Most finite decimal literals are repeating binary fractions, which is the root cause of "decimal numbers don't store exactly" in floating point.

Round bit, the second of the three extra precision bits (guard, round, sticky) used during arithmetic to determine which way to round; it holds the bit immediately after the guard bit.

Round to nearest, ties to even, the IEEE 754 default rounding mode: round to the closest representable value, and when exactly halfway between two, round to whichever has an even last bit. The tie breaking rule (also called banker's rounding) avoids the statistical upward or downward drift that always round up or always round down ties would cause.

Round tripping, converting a float to a decimal string and back and getting the exact same bit pattern. Float64 always round trips with 17 significant decimal digits (sometimes fewer), which is why serialization formats need enough digits of precision.

Rounding mode, the IEEE 754 specified rule for how an operation's infinite precision result is mapped to the nearest representable float. The standard defines four: round to nearest ties to even (default), round toward zero (truncation), round toward +∞, and round toward −∞.

Signaling NaN, a NaN variant intended to raise an exception or trap when used in an operation, as opposed to a quiet NaN, which propagates silently. Rarely used directly in most application code.

Sign bit, the single bit in a float's layout indicating positive (0) or negative (1). It's independent of the exponent and mantissa, which is why floats support a signed zero.

Signed zero, IEEE 754 distinguishes +0 and −0 as separate bit patterns that compare equal (+0 === −0) but behave differently in some operations, most visibly, 1/+0 = +Infinity while 1/−0 = −Infinity.

Sticky bit, the third of the three extra precision bits used during arithmetic; it's set if any nonzero bits were discarded beyond the guard and round bits, letting the rounding logic distinguish an exact halfway case from one that's slightly past halfway.

Subnormal number (denormal), a float with the all zeros exponent field and a nonzero mantissa, interpreted without the implicit leading 1. Subnormals fill the gap between the smallest normal float and zero, trading away some precision for gradual underflow, and are notoriously slow on some hardware (the "subnormal performance cliff").

ULP (unit in the last place), the gap between a float and the next representable float in the same direction; the fundamental unit for measuring floating point rounding error. ULP size doubles at every binade boundary, so it's really a measure of relative, not absolute, error.

ULP distance comparison, comparing two floats by counting how many representable floats apart they are, rather than by a fixed epsilon. It naturally scales with magnitude the way ULP spacing does, making it more robust than absolute epsilon comparison across a wide range of values.

Underflow, when a computation's true result is smaller in magnitude than the smallest representable subnormal float, it rounds to zero (signed, per the sign of the true result).
