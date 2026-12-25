<h1><img src="https://raw.githubusercontent.com/wiki/PUtils/Fahr/logo/fahr-mark.svg" alt="" height="32"> Fahr reference: the map</h1>

**Status: a map. The first pages are written and checked.** It lists the pages Fahr's reference will have, and where each stands. For what is decided and what is open,
see [the design](design). How everything is written is in [the grammar](grammar).

| Status | Meaning | Entries |
|---|---|---|
| **Written** | The page is here, and `tests/check_reference.py` checks its examples | 161 |
| **Pending** | Decided; its page is not yet written | 82 |
| | Total | 243 |

**How the pages will be written.** One page per keyword, type, operator and host call, in the style of cppreference: a synopsis, a
description, an example and notes. Every example is checked by a test: an example compiles and does what
the page says, and an example marked as refused is refused. Each page states a fact about Fahr's definition in HOL4, by
[the rule](design#the-rule).
A new page is written once its feature is designed.

**The result of an example.** A runnable `fahr` example is also built to a program and run, and the page states what running it does. Right after the example, a `Result:` line is followed by a `text` block: its first line is `exit N`, the exit code the program gives, where the return type picks the code, so a `main` that `ret 0` gives `exit 0`. To also check what the program prints, a line `stdout:` follows, and every line after it is the output, verbatim. `tests/check_reference.py` builds and runs the example and checks the exit code, and the output where it is given. A `fahr-refused` example is refused by the compiler, so it is never run and has no `Result:` block.

## Types

| Entry | Status | In Fahr |
|---|---|---|
| [`i8`](i8) | Written | Its [overflow mode](design#overflow-modes) is always written |
| [`i16`](i16) | Written | Its [overflow mode](design#overflow-modes) is always written |
| [`i32`](i32) | Written | Its [overflow mode](design#overflow-modes) is always written |
| [`i64`](i64) | Written | Its [overflow mode](design#overflow-modes) is always written |
| [`u8`](u8) | Written | Its [overflow mode](design#overflow-modes) is always written |
| [`u16`](u16) | Written | Its [overflow mode](design#overflow-modes) is always written |
| [`u32`](u32) | Written | Its [overflow mode](design#overflow-modes) is always written |
| [`u64`](u64) | Written | Its [overflow mode](design#overflow-modes) is always written |
| [`f64`](f64) | Written | IEEE 754 binary64, no overflow mode: a result past its range is an infinity. A literal is read exactly. [Number widths](design#number-widths) |
| [`bool`](bool) | Written |  |
| [`void`](void) | Written |  |
| [Arrays](array) | Written |  |
| [`struct`](struct) | Written | `ordered` keeps its order, and `lazy` allows `over` on all of it: [sizes](design#sizes-bit-casts-and-no-unions). A literal is [still open](design#what-is-still-open) |
| Struct literals | Pending | `Point { x: 1, y: 2 }`: every field named and given, in any order. Needs its page: [struct literals](design#struct-literals) |
| Pointers: `*`, `&`, `ptr`, `adr` | Pending | Both `T *` with `&` and `ptr<T>` with `pointer_to`: [memory](design#memory) |
| [Range types, `T in from..to`](range-type) | Written | An [overflow mode](design#overflow-modes) is optional: without one every write is proved in range, with one it handles a value outside, at the range's ends |
| [`i128`](i128) | Written | Signed 128-bit integer, several words: [number widths](design#number-widths) |
| [`i256`](i256) | Written | Signed 256-bit integer, several words: [number widths](design#number-widths) |
| [`u128`](u128) | Written | Unsigned 128-bit integer, several words: [number widths](design#number-widths) |
| [`u256`](u256) | Written | Unsigned 256-bit integer, several words: [number widths](design#number-widths) |
| `f8p` | Pending | 8-bit float, OCP E4M3: range ±448, no infinity, NaN only. Needs its page: [number widths](design#number-widths) |
| `f8r` | Pending | 8-bit float, OCP E5M2: range ±57344, ±infinity and NaN. Needs its page: [number widths](design#number-widths) |
| `f16` | Pending | IEEE 754 binary16, computed in `f64` and rounded once. Needs its page: [number widths](design#number-widths) |
| [`f32`](f32) | Written | IEEE 754 binary32, computed in `f64` and rounded once, as nanoFahr does. [Number widths](design#number-widths) |
| `f128` | Pending | IEEE 754 binary128, several words. Needs its page: [number widths](design#number-widths) |
| `f256` | Pending | IEEE 754 binary256, several words. Needs its page: [number widths](design#number-widths) |
| `infi` | Pending | An integer that grows as needed, in base 10^18 digits, freed at the end of its scope; no overflow modes. Needs its page: [infinite numbers](design#infinite-numbers-infi-and-inff) |
| `inff`, `inffN` | Pending | A decimal number that grows as needed; `inff100` keeps 100 digits after the dot, plain `inff` is unlimited and a result that never ends is `Undefined`. Needs its page: [infinite numbers](design#infinite-numbers-infi-and-inff) |
| [`i4`](i4) | Written | Signed 4-bit integer with the overflow modes, packed two to a byte in arrays: [number widths](design#number-widths) |
| [`u4`](u4) | Written | Unsigned 4-bit integer with the overflow modes, packed two to a byte in arrays: [number widths](design#number-widths) |
| [`bitSize`, `byteSize`, `byteBits`](sizes) | Written | The bits and bytes a type or value takes in memory, padding included, and the bits in a byte, 8 everywhere. On `infi` and `inff`, the handle and the digits allocated now: [sizes](design#sizes-bit-casts-and-no-unions) |
| [`as bits`](as-bits) | Written | A bit cast between plain-bits types of the same `bitSize`, floats included: a float's IEEE bits as the same-size integer. [Sizes](design#sizes-bit-casts-and-no-unions) |
| [`round`](round) | Written | Makes a float whole: `round(x, way)`, with six ways, giving an integer or a float. The way is always named. [Number widths](design#number-widths) |
| [`union`](union) | Written | `enum` with payloads instead. [Sizes and no unions](design#sizes-bit-casts-and-no-unions) |
| [`enum`](enum) | Written | A sum type: cases with payloads, `circle(modulo i64 r)`, or plain, `enum Color { red, green, blue }`. The smallest tag that fits, or one stated, `enum Http : u16`. Case names are `Shape.circle`, short where the type is known: [sum types](design#sum-types-match-and-switch) |
| [`result`](result) | Written | `result<T, E>`, a standard enum with cases `ok` and `err`, each with `.value`: [sum types](design#sum-types-match-and-switch) |
| [`option`](option) | Written | `option<T>`, a standard enum with cases `some` and `none`, also for a pointer that may be absent: [sum types](design#sum-types-match-and-switch) |
| [`str`](str) | Written | A built-in string type, always UTF-8 inside. `s.len` is its length in bytes, [`count()`](count) its length in code points |
| C strings | Pending | An array of `i8` ending in 0, written `c"hello"`, as `panic i8[6] c = c"hello";`: [strings](design#strings) |
| [`list<T>`](list) | Written | A built-in linked list, which `sort` and loops take as they take arrays. [lists and maps](design#lists-and-maps) |
| [`map<K,V>`](map) | Written | A built-in hash map, keyed SipHash-1-3, iterating in insertion order. [lists and maps](design#lists-and-maps) |
| [Function values](function-values) | Written | A named function as a value: the type `panic i64 fn(panic i64)`, bound, passed, returned and called. [Methods and traits](design#methods-and-traits) |
| Closures and lambdas | Pending | `panic i64 fn(panic i64) f = (panic i64 x) => x + n;`. A closure keeps a copy of what it uses. [Methods and traits](design#methods-and-traits) |
| Generics | Pending | `struct Pair<A, B>`, `T max<T>(T a, T b)`: types after the name, worked out at a call or written, with an optional trait as a bound. A bound can take types, as in `T : Into<str>`. No numbers. Needs its page: [generics](design#generics) |
| Methods and traits | Pending | Methods on structs, and traits a struct implements. Minimal and optional: no classes, no inheritance, and nothing requires them. Needs its page: [methods and traits](design#methods-and-traits) |
| `impl`, `trait`, `self` | Pending | The keywords of methods and traits. Needs its page: [methods and traits](design#methods-and-traits) |

## Overflow modes

| Entry | Status | In Fahr |
|---|---|---|
| [`modulo`](modulo) | Written | One of five [overflow modes](design#language), on any integer type. The destination's mode decides: [overflow modes](design#overflow-modes) |
| [`clamp`](clamp) | Written | Stays at its limit. [Overflow modes](design#overflow-modes) |
| [`panic`](panic) | Written | Gives `Undefined` on a signed type, and is proved not to wrap on an unsigned one. [Overflow modes](design#overflow-modes) |
| [`assertive`](assertive) | Written | Ends the program with exit code 126, saying nothing. [Overflow modes](design#overflow-modes) |
| [`wassertive`](wassertive) | Written | Wraps, saying nothing. [Overflow modes](design#overflow-modes) |
| [`over`](over) | Written | A keyword: `over(x, modulo);` changes a variable's or field's mode to the end of its scope, for the code written there only: [over](design#changing-a-mode-over) |

## Keywords and statements

| Entry | Status | In Fahr |
|---|---|---|
| [`host`](host) | Written | Declared in an `.ifahr` and imported like any module. A custom call has a dotted name, `= "acme.db.query"`, native or sandboxed; built-in ones keep their numbers. Only copied values cross: [host calls](design#modules-and-host-calls) |
| [`global`](global) | Written | Each global states where it lives, `gc` or `ngc`, as decided in [Memory](design#memory). An initial value is a constant. Its own name is restricted while it is [lent](design#a-lent-global) |
| [Labels, `@`](label) | Written | Local to its file unless its `.ifahr` declares it, then used qualified or brought in by name: [modules](design#modules-and-host-calls) |
| [`if`, `else`](if) | Written |  |
| [`while`](while) | Written | A loop not proved to end is a compile error, unless marked `unbound`: [Language](design#language) |
| [`for`](for) | Written | The same rule as `while`. A recognised C-style `for` is a reason the loop ends: [Language](design#language) |
| [`ret`](ret) | Written | `return` is a second spelling, valid wherever `ret` is: [names and returns](design#names-and-returns) |
| [`ret if`](ret-if) | Written | `ret if (c) a else b;` returns one of two values; chains with `else if` are allowed with a warning; the `else` is required, and leaving it out, even with `unbound`, is refused: [conditional returns](design#conditional-values-and-returns) |
| [A call's fallback](fallback) | Written | `foo(){i64 -1}`: the value a call gives if the function returns `Undefined`, `err` or `none`: [conditional returns](design#conditional-values-and-returns), [errors](design#errors) |
| [`break`](break) | Written | Also `break outer;`, leaving a [named loop](design#named-loops). A reachable `break` alone does not prove a loop ends |
| [`continue`](continue) | Written | Also `continue outer;`, going on with a [named loop](design#named-loops) |
| [`goto`](goto) | Written | `goto name;` to a label `name:`, forward or backward within one function. A backward `goto` is a loop and must end. Leaving a scope closes and frees as `break` does; jumping into a block is a compile error: [goto](design#goto) |
| [`skip`](skip) | Written | After a declaration or assignment, returns `Undefined` from the function if the value is, else goes on: [memory](design#memory) |
| [`read`](read) | Written | A borrow never outlives its call: [memory](design#memory) |
| [`edit`](edit) | Written | A writable borrow, otherwise as `read`: [memory](design#memory) |
| [`in`, `..`](in) | Written | `low..high` is a range; `value in low..high` is a `bool` that learns the range: [number widths](design#number-widths) |
| [`is Undefined`](is-undefined) | Written | The test that proves a value is not `Undefined`: [memory](design#memory) |
| [`Undefined`](undefined) | Written | The reserved value of a signed type or pointer, the value of what has no answer: [memory](design#memory) |
| [`true`, `false`](true-false) | Written |  |
| [`gc`, `ngc`](gc-ngc) | Written | Required on every function in Fahr, and an unmarked function is a compile error: [Memory](design#memory) |
| [`const`](const) | Written | Not in Fahr, and not reserved: [labels](design#names-and-returns) name constants |
| [`switch`](switch) | Written | Chooses by a value that is an integer, a `bool` or a `str`. Cases as `case 0: { ... }` or `case 200 => ...`, a warning if mixed. A bare `break;` leaves the loop around it, `break switch;` only the switch. Also a value: [switch](design#sum-types-match-and-switch) |
| [`case`](case) | Written | One or more values, `case 0, 2, 4:`, or a range, `case 10..19:`: [switch](design#sum-types-match-and-switch) |
| [`default`, `else` in a switch](default) | Written | Optional, and either one: `else { ... }` stands for `default:`, and both in one switch is a compile error: [switch](design#sum-types-match-and-switch) |
| [`fallthrough`](fallthrough) | Written | At the end of a case, runs on into the next case's body, as in Go. Not in a switch used as a value: [switch](design#sum-types-match-and-switch) |
| [`match`](match) | Written | Takes an enum apart, `circle c => { ... }`, naming every case, with no catch-all and no fall-through. Gives a value, with no mixing of block and value arms; nested patterns, `wrap(num x)`; guards, `circle c if (c.r > 10)`: [match](design#sum-types-match-and-switch) |
| [`?`, passing an error up](question) | Written | Postfix: passes an `err` or a `none` up, or to the `catch` inside `try`. Before `;`, `)`, `,`, `]`, or an operator that cannot start a value: [errors](design#errors) |
| [`try`, `catch`](try-catch) | Written | Inside `try`, a `?` goes to the matching `catch`, with the error as a typed value, as in Swift: [errors](design#errors) |
| [`throw`](throw) | Written | An error that unwinds through callers to the nearest `catch`. A throw nothing catches is a compile error; under `ngc`, what the left functions own is freed: [errors](design#errors) |
| [`throws`](throws) | Written | The descriptor beside `gc` or `ngc` on a function that throws, `ngc throws(str) i64 toInt(...)`. A call to one must be in `try` or in a function that `throws`: [errors](design#errors) |
| `many` | Pending | Before the last parameter's type, for any number of arguments: `i64 sum(many i64 xs)`, an array with its length. Needs its page: [any number of arguments](design#any-number-of-arguments) |
| [`for (T x in xs)`](for-each) | Written | A loop over the elements of an array or list, a map's pairs, or the code points of a `str`; `edit` writes elements in place. [lists and maps](design#lists-and-maps) |
| [`unbound`](unbound) | Written | Written in front of a loop or a recursive function meant to run forever, and of a `ret if` that leaves out its `else`: [loops](design#loops-and-contracts), [recursion](design#recursion) |
| [`recursive`](recursive) | Written | Marks a function that may call itself, where `fahr.config` asks for the mark: [recursion](design#recursion) |
| `lang nano` | Pending | Inline nanoFahr, as C's `asm volatile`, with what it reads and writes named in front. [Language](design#language) |
| `lang fahrgpu` | Pending | Named kernels for FahrGPU, started by the program. [Language](design#language) |
| `hot` | Pending | Marks a function that can be replaced while the program runs. [Language](design#language) |

## Operators

| Entry | Status | In Fahr |
|---|---|---|
| [`as`, and casts](as) | Written | A value that does not fit follows the mode written in the cast, or else the mode of where the result goes: [overflow modes](design#overflow-modes) |
| [`+` addition](add) | Written | Follows the overflow mode of where it is written: [Language](design#language) |
| [`-` subtraction](subtract) | Written | Follows the overflow mode of where it is written: [Language](design#language) |
| [`*` multiplication](multiply) | Written | Follows the overflow mode of where it is written: [Language](design#language) |
| [`/` division](divide) | Written | Follows the overflow mode of where it is written: [Language](design#language) |
| [`%` remainder](remainder) | Written | Follows `/`, cutting towards zero, and the divisor is proved not to be zero |
| [`==` equal to](equal) | Written |  |
| [`!=` not equal to](not-equal) | Written |  |
| [`<` less than](less) | Written |  |
| [`<=` at most](at-most) | Written |  |
| [`>` greater than](greater) | Written |  |
| [`>=` at least](at-least) | Written |  |
| [`=` assignment](assign) | Written |  |
| [`++`, `--`](increment) | Written | As `+` and `-`: [Language](design#language) |
| [`and`, `&`](and) | Written | `&` stays logical, and an option can swap it with `&&`: [bit operations](design#bit-operations). `&` in front of a value still takes its address: [memory](design#memory) |
| [`or`, `\|`](or) | Written | `\|` stays logical, and an option can swap it with `\|\|`: [bit operations](design#bit-operations) |
| [`not`, `!`](not) | Written | `!` binds tightly and `not` loosely: [names and returns](design#names-and-returns). Bitwise not is `~` |
| [`.` field and `.len`](field) | Written |  |
| [`[]` index](index) | Written |  |
| [`()` call and grouping](call) | Written | Recursion is refused unless `fahr.config` enables it, and is then bounded or `unbound`: [recursion](design#recursion) |
| [`^`](xor) | Written | `^` is xor as in C: [bit operations](design#bit-operations) |
| [`<<`](shift-left) | Written | Shifts left as in C; bits fall off the top whatever the mode: [bit operations](design#bit-operations) |
| [`>>`](shift-right) | Written | Shifts right as in C; keeps the sign on a signed type: [bit operations](design#bit-operations) |
| [`&&`, `\|\|`](bitwise-and-or) | Written | Bitwise and and or, the reverse of C: [bit operations](design#bit-operations) |
| [`<<\|`](rotate-left) | Written | Rotate left: bits that leave one end come back at the other: [bit operations](design#bit-operations) |
| [`\|>>`](rotate-right) | Written | Rotate right: bits that leave one end come back at the other: [bit operations](design#bit-operations) |
| [`~`](bitwise-not) | Written | Bitwise not, as in C, separate from `!`: [bit operations](design#bit-operations) |
| [`x#n`](bit) | Written | Bit `n` of `x`, as a `bool`, read and assigned. `n` past the width is a compile error, and a variable `n` must be proved in range: [bit operations](design#bit-operations) |
| [`x##n`](wrapping-bit) | Written | Bit `n` of `x`, with `n` wrapped round the width, so it always compiles: [bit operations](design#bit-operations) |
| [`with`](with) | Written | `x with #n = v`, a copy of `x` with one bit set: [bit operations](design#bit-operations) |
| [`?:`](conditional) | Written | `c ? a : b`, as in C: [conditional values](design#conditional-values-and-returns) |
| [`=>`](arrow) | Written | Only in `match` and `switch` arms. Not implication, as `=>` sits too close to `>=`: [match](design#sum-types-match-and-switch) |
| [`<=>`](equivalence-arrow) | Written | Not used. Equivalence is `iff` or `<==>`, as `<=>` sits too close to `<=`: [implication](design#implication-and-equivalence) |
| [`implies`, `==>`](implies) | Written | Implication, two spellings of the same operator. [implication](design#implication-and-equivalence) |
| [`iff`, `<==>`](iff) | Written | Equivalence, two spellings of the same operator. [implication](design#implication-and-equivalence) |

## Built in

| Entry | Status | In Fahr |
|---|---|---|
| `hash` | Pending | Hashes any value, unkeyed, so its value can be stored. The method is always named: `hash("ada", xxh3)`, or `siphash`, `fnv1a`, `crc32`, `sha256`, `blake3`. [Lists and maps](design#lists-and-maps) |
| `decode`, `encode` | Pending | Bytes in another encoding to a `str`, with a call-site fallback for invalid bytes, and back. Needs its page: [strings](design#strings) |
| Encodings | Pending | Every encoding in the WHATWG Encoding Standard, named as identifiers: `utf8`, `utf16le`, `windows1252`, `shiftJis` and the rest. Needs its page: [strings](design#strings) |
| `file` | Pending | A typed file handle, from `open(path, read)` or `open(path, "a")`, mode words or C's mode strings, with `write`, `readLine` and `close`. It closes itself at the end of its scope. Needs its page: [files](design#files-networking-and-access) |
| `readFile`, `writeFile` | Pending | One-call helpers, giving a `result`, each with an async version such as `readFileAsync`. Needs its page: [files](design#files-networking-and-access) |
| `tcp`, `listener` | Pending | `net.connect`, `send`, `recv`, `recvExact`, `shutdown`, `close`, `timeout`, `peer`; `net.listen` and `accept`. Blocking, closed at the end of its scope. Needs its page: [TCP and UDP](design#tcp-and-udp) |
| `udp`, `datagram` | Pending | `net.bind`, `sendTo` and `recvFrom`, giving `len`, `host` and `port`; a datagram too long is cut to fit. Needs its page: [TCP and UDP](design#tcp-and-udp) |
| `NetError` | Pending | `refused`, `unreachable`, `notFound`, `denied`, `closed`, `reset`, `timedOut`, `tooMany`, `other`. Needs its page: [TCP and UDP](design#tcp-and-udp) |
| `http` | Pending | A plain HTTP/1.1 client, `get`, `post` and `send`, and a server, `http.serve(8080, handle)`, written in Fahr over `tcp`. TLS and `https` come after the first version. Needs its page: [HTTP](design#http) |
| `request`, `response`, `method`, `HttpError` | Pending | What the client sends and the server is given, and what both get back. Needs its page: [HTTP](design#http) |
| `pattern` | Pending | A readable pattern instead of a regex, built from named pieces and `+`, checked at compile time, linear time: `pattern ip = num + "." + num ...`. Needs its page: [strings](design#strings) |
| `matches`, `findAll` | Pending | Testing and finding a pattern in a `str`. Needs its page: [strings](design#strings) |
| `parse` | Pending | A keyword: `lazy parse(s) { template }` reads text by a template that looks like it, with captures `${i64 age}`. JSON and XML templates match by structure. Needs its page: [parse blocks](design#parse-blocks) |
| `strict`, `lazy` | Pending | One of them, required in front of `parse`: whether whitespace counts. Needs its page: [parse blocks](design#parse-blocks) |
| `repeat` in a parse block | Pending | `repeat(n, sep) { ... }`, `-1` for no limit; captures inside become lists. Needs its page: [parse blocks](design#parse-blocks) |
| [`upper`, `lower`](upper-lower) | Written | Upper and lower case, from one Unicode table; `ß` upper-cases to `SS`, and `lower` knows the final sigma |
| [`trim`, `trimStart`, `trimEnd`](trim) | Written | Whitespace off both ends, the start, or the end, by Unicode's table |
| [`padStart`, `padEnd`](pad) | Written | Grow to a code-point count with a filler, in front or after |
| [`slice`, `at`](slice) | Written | A part of a string, and the one code point at a position; positions count code points, and `at` is proved inside |
| [`repeat`](repeat) | Written | A string of `n` copies; a negative `n` gives `Undefined` |
| [`indexOf`, `lastIndexOf`, `includes`, `startsWith`, `endsWith`](index-of) | Written | Searching a string for another, by code-point position |
| [`replace`, `replaceFirst`, `replaceLast`, `replaceIndex[n]`](replace) | Written | Every match, the first, the last, or the `n`th from 0; a negative `n` is refused |
| [`toStr()`](to-str) | Written | A `str` of an integer, a `bool` or a `str`; how a value enters a join or template |
| [`count()` on a `str`](count) | Written | Its length in code points, beside `s.len` in bytes |
| [`keep`](keep) | Written | Copies a string out of its scope's arena under `ngc`, so it outlives the block |
| `split`, `join` | Pending | Split a string on a separator, and join an array with one: [strings](design#strings) |
| [`sort`](sort) | Written | `sort(xs)` sorts an array or a `list<T>` in place, by a method the compiler picks or the one named. [sort](design#sort) |
| [`sorted`](sorted) | Written | A sorted copy, leaving the input as it was. [sort](design#sort) |
| [`sortStable`, `sortedStable`](sort-stable) | Written | The stable version, or a compile error that says why. [sort](design#sort) |
| [`sortBy`, `sortedBy`](sort-by) | Written | By a field or a comparison function. [sort](design#sort) |
| [`sortDesc`](sort-desc) | Written | Descending. [sort](design#sort) |
| [Sort methods](sort-methods) | Written | `bubble`, `quick`, `merge`, `select`, `insert`, `bucket`, `radix`, `count`, with the keys each takes. [sort](design#sort) |
| [`alloc`](alloc) | Written | In a `gc` function it gives collected memory. It can take an arena: [memory](design#memory) |
| [`free`](free) | Written | Only in `ngc` code. [Memory](design#memory) |
| [`main` and `entry`](main) | Written | The program starts at `main` in `main.fahr`, or where `entry("file", name);` in `fahr.config` says. It needs `gc` or `ngc`; the parameters are the arguments, by name or position; the return type picks the exit code, 0 to 255, and a possibly-`Undefined` result is refused: [the entry point](design#the-entry-point) |

## Memory

| Entry | Status | In Fahr |
|---|---|---|
| `defrag()` | Pending | Packs all memory, or one arena. [Memory](design#memory) |
| `scatter()` | Pending | How scattered the free memory is, from 0 to 1. [Memory](design#memory) |
| Arenas | Pending | `arena level;`, `alloc<T>(n, level)` and `level.reset()`. [Memory](design#memory) |
| `index<xs>` | Pending | An index that knows its array, and gives `Undefined` once its slot is freed. [Memory](design#memory) |
| Pinning | Pending | `pin(p)` and `unpin(p)`. [Memory](design#memory) |

## Proofs

| Entry | Status | In Fahr |
|---|---|---|
| [`requires`, `ensures`](requires-ensures) | Written | A function's contract, part of the grammar. [Loops and contracts](design#loops-and-contracts) |
| [`invariant`, `decreases`](invariant-decreases) | Written | What a loop keeps, and what makes a loop or a recursive function end. Part of the grammar. [Loops and contracts](design#loops-and-contracts) |
| `spec` | Pending | A definition, a pure function that runs. [Proofs](design#proofs-in-the-program) |
| `theorem` | Pending | A claim and its proof. [Proofs](design#proofs-in-the-program) |
| `example` | Pending | A checked example. [Proofs](design#proofs-in-the-program) |
| [`assert`](assert) | Written | A claim in ordinary code, checked at run time; on failure the run stops with exit code 126. [Proofs](design#proofs-in-the-program) |
| `have`, `by` | Pending | One proof step and what it uses. [Proofs](design#proofs-in-the-program) |

## Project config

| Entry | Status | In Fahr |
|---|---|---|
| [`fahr.config`](fahr-config) | Written | Optional instructions for the compiler, at the project's root, listing only what differs from [the defaults](Defaults). [The project config](design#the-project-config) |
| [`recursion`](recursion-config) | Written | The statement in `fahr.config` that enables recursion, for every function or those marked `recursive`, in the project or the files listed. Off by default. [Recursion](design#recursion) |
| [`default` in `fahr.config`](default-config) | Written | `default channel(1) all;` sets the capacity of `channel()`; `default array[0] all;` the array start, `default round(way) all;` the rounding. [The project config](design#the-project-config) |
| [`express`](express-config) | Written | The statement in `fahr.config` that says whether an overflow mode applies after each operation, the default, or once at the end. [Overflow modes](design#overflow-modes) |
| [The order of a function's words](order-config) | Written | `order (recursive unbound gc) all;`. [The words in front of a function](design#the-words-in-front-of-a-function) |
| [`access`](access) | Written | The block in `fahr.config` stating the paths and addresses a project needs; the host then grants those or fewer |
| [`fileerror`](fileerror) | Written | The statement in `fahr.config` that picks how much a refused file access tells the program: `obstruct`, the default, `reveal` or `both` |
| [`cbit`](cbit-config) | Written | Swaps `&&`, `\|\|` with `&`, `\|`: `cbit all;`, `cbit file { ... }`, `cbit exclude file { ... }`. [The project config](design#the-project-config) |
| [Memory and library options](memory-config) | Written | `memory ngc strict all;` and [`libs { }`](libs-config). [Memory](design#memory) |
| [`libs`](libs-config) | Written | The block in `fahr.config` that lists dependencies, from a folder or git first, with a lock file. [Packages](design#packages) |
| `modules` | Pending | `modules "./lib", "./vendor";` in `fahr.config`: the folders where modules are looked for, in order. A module in two is a compile error. Needs its page: [modules](design#modules-and-host-calls) |
| [`version`](version-config) | Written | `geometry version "1.4.2";`, an exact version. [Packages](design#packages) |
| [`latest`](version-config) | Written | The newest version, resolved at `lock` or `build`. [Packages](design#packages) |
| [`first`](version-config) | Written | The earliest available version, for compatibility, resolved at `lock` or `build`. [Packages](design#packages) |
| [`lock`](version-config) | Written | Resolve `latest` or `first` at `frc update`, and pin it in the lock file. [Packages](design#packages) |
| [`build` in `libs`](libs-config) | Written | Resolve `latest` or `first` at every compile, which is not reproducible. [Packages](design#packages) |
| `window`, `draw`, `sound` | Pending | The packages for windows and their events, fahrdraw's drawing, and sound out with mixing. Needs their pages: [windows, drawing and sound](design#windows-drawing-and-sound) |
| [`report`](report-config) | Written | `report long;`, the default, or `report short;`: how frc writes errors and warnings. `report short "logs" "frc.log";` also writes them to a log. `--concise` is `report short` for one run. [The compiler and the prover](design#the-compiler-and-the-prover) |
| Hot reload option | Pending | `hot all;` or `hot file { }`. [Language](design#language) |

## Modules

| Entry | Status | In Fahr |
|---|---|---|
| `.ifahr` files | Pending | The interface of a module, written by hand and checked against its `.fahr`. A name is public exactly when its `.ifahr` declares it. Needs its page: [modules](design#modules-and-host-calls) |
| `import` | Pending | `import geometry;`, found along the paths in `fahr.config`, with dotted names for folders. Names stay qualified, or a list in braces brings some in; no `import *`. Needs its page: [modules](design#modules-and-host-calls) |
| `as` in an import | Pending | `import net.http as http;` renames a module. Needs its page: [modules](design#modules-and-host-calls) |
| Host call names | Pending | Custom host calls are named with dots, `"acme.db.query"`, and built-in ones keep their small numbers. Needs its page: [host calls](design#modules-and-host-calls) |

## Threads

| Entry | Status | In Fahr |
|---|---|---|
| `spawn` | Pending | Starts a thread, its own nanoFahr instance: `thread<void> w = spawn worker(jobs, done);`. It takes a named function. Needs its page: [threads](design#threads-and-async) |
| `thread` | Pending | `thread<T>`, the handle of a running thread whose function returns `T`. Needs its page: [threads](design#threads-and-async) |
| `chan` | Pending | `chan<T>` or `chan<Protocol>`, a channel between threads, made by `channel(16)` with its capacity reserved from the grant, or `channel()`, which holds nothing. `send` waits when it is full; `recv` blocks. A large block is handed over, or shared to read with `share()`. Needs its page: [threads](design#threads-and-async) |
| `shared` | Pending | The type of a block made read-only for good by `share()`, such as `shared u8[]`, and of a channel that carries one, `chan<shared u8[]>`. A write through it is a compile error. Needs its page: [threads](design#threads-and-async) |
| `protocol` | Pending | A channel's protocol, `protocol Job { send i64; recv i64; repeat; }`: who sends what, in which order. The compiler checks every thread follows it, so a program that compiles cannot deadlock on its channels. Needs its page: [threads](design#threads-and-async) |
| `join` | Pending | Waits for a thread to end, and gives `result<T, i64>`: what its function returned, or a code, -1 for an undefined failure and 2 and up for documented ones. Needs its page: [threads](design#threads-and-async) |
| [`async`](async) | Written | A function that gives a `future<T>`, for I/O inside a thread. It must say `wait` or `err`. [async](design#threads-and-async) |
| [`wait`, `err` on `async`](wait-async) | Written | `wait async` holds a throw until that future is awaited; `err async` brings it out at the next `await` of anything. A throw comes out only at an `await`. [async](design#threads-and-async) |
| [`await`](await) | Written | Waits for a future; `await all(...)` is deterministic. [async](design#threads-and-async) |
| [`future`](future) | Written | `future<T>`, what an `async` call gives. [async](design#threads-and-async) |
| `race`, `select` | Pending | Waiting on whichever of several host I/O futures finishes first, never on a channel's `recv`. A function using one is `nondet`. Needs its page: [async](design#threads-and-async) |
| `nondet` | Pending | Marks a function whose result can depend on timing. It spreads to callers and shows in the trust report. Needs its page: [async](design#threads-and-async) |
| Handing a block over | Pending | Sending a block gives it away, with no copy. [Threads](design#threads-and-async) |

## FahrGPU

| Entry | Status | In Fahr |
|---|---|---|
| `gpu` | Pending | Creating buffers, starting kernels and getting results back. [Language](design#language) |
| `kernel` | Pending | A kernel inside a `lang fahrgpu` block. [Language](design#language) |

## Concepts

| Entry | Status | In Fahr |
|---|---|---|
| [Operator precedence](precedence) | Written | Rust-like, so bit operations bind tighter than comparisons: [bit operations](design#bit-operations) |
| [Proof](proof) | Written | What the compiler proves by itself. Contracts are under [Proofs](#proofs) |
| [Initial values](initial-values) | Written |  |
| [Names](names) | Written | `-` may continue a name: [names and returns](design#names-and-returns) |
| [Literals](literals) | Written | Character literals, `c"..."` and escapes: [strings](design#strings). Numbers: [number widths](design#number-widths) |
| [Comments](comments) | Written |  |
| [Character literals](char-literal) | Written | `'a'` is an ASCII character as a `u8`; a code point is written `u32 e = 'é';`. A non-ASCII literal into `u8`/`i8` is a compile error: [strings](design#strings) |
| [Templates](templates) | Written | Backticks, with values put in by `${}`: `` `${name} is ${age}` ``, desugaring to joins with `toStr()` |
| [`+` on `str`](string-join) | Written | Joins two `str`, and only two `str`: `"a" + 1` is a compile error |
| [Escapes](escapes) | Written | `\n`, `\t`, `\"`, `\\`, `\u{1F600}` |
| [Overflow modes](overflow-modes) | Written | How a mode is chosen and how an expression follows it. [Overflow modes](design#overflow-modes) |
| Hot reload | Pending | Replacing functions while a program runs. [Language](design#language) |

## Host calls

| Entry | Status | In Fahr |
|---|---|---|
| [`print`](print) | Written | Writes bytes to standard output; built-in host call number `1`, taken by a `read` borrow, returning nothing |
| [`scan`](scan) | Written | Reads bytes from standard input into an `edit` buffer; built-in host call number `2`, returning how many it read |
| `open` | Pending |  |
| `read` | Pending |  |
| `write` | Pending |  |
| `close` | Pending |  |
| `remove` | Pending |  |
| `nopen` | Pending |  |
| `nread` | Pending |  |
| `nwrite` | Pending |  |
| `nclose` | Pending |  |
| `os` | Pending |  |
| `command` | Pending |  |
| `arg` | Pending |  |
| `env` | Pending |  |
| `time` | Pending |  |
| `sleep` | Pending |  |
| `entropy` | Pending |  |
| `window_open` | Pending |  |
| `window_show` | Pending |  |
| `poll_event` | Pending |  |
| `audio_play` | Pending |  |
