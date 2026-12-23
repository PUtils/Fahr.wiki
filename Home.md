<h1><img src="https://raw.githubusercontent.com/wiki/PUtils/Fahr/logo/fahr-mark.svg" alt="" height="32"> Fahr</h1>

**A work in progress.** Fahr is a language above [nanoFahr](https://github.com/PUtils/nanoFahr): it compiles to nanoFahr bytecode and runs inside its sandbox. Its core is defined in HOL4, and a reference page states a fact about that definition.

## Start here

- **[Getting started](getting-started)** — build the compiler and run your first program.
- **[The reference](Reference)** — a page for every keyword, type, operator and host call, with a checked example on each.
- **[The design](design)** — what is decided about the language, and what is still open.
- **[The grammar](grammar)** — the shape of a program, of an `.ifahr` file and of `fahr.config`.
- **[Defaults](Defaults)** — every `fahr.config` option, its default, and why.

## What Fahr is

The language above nanoFahr. [microFahr](https://github.com/PUtils/microFahr) is its first thin slice, minimal on purpose; Fahr extends it with `gc` and `ngc`, overflow modes, loops that must end, inline `lang` blocks, hot reload, modules and threads.

**The rule.** A language above nanoFahr is equivalent to what it compiles to only once that compiler has a proof that it preserves behaviour. Until then, Fahr *compiles to* nanoFahr bytecode; it is not yet *equivalent to* it. Isolation does not depend on that proof: a compiler bug gives a wrong program, not an escape. See [the design](design#the-rule) for what this means.

## How the reference is built

One page per keyword, type, operator and host call, in the style of cppreference: a synopsis, a description, an example and notes. Every example is checked by a test — it compiles and does what the page says, and an example marked as refused is refused. The [reference map](Reference) lists every page and where it stands.
