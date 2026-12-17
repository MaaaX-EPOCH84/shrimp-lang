# State of the art — what we read before we write

Step 2 of the roadmap: for each language, what it does for each of the
five guarantees retained (`docs/guarantees.md` §2), and what that costs
it. Point 2.1, 2026-11-15, fixes the form before anything is read: the
grid and what a cell holds (§1), the rule of re-reading (§2), the list
of languages (§3), the place of the text and how it is approved (§6).
Seven questions settled by MaaaX on 2026-11-15, on the assistant's
recommendations, in one answer. The grid is empty: every cell says
`not read`, and points 2.2 to 2.6 fill it, lot by lot.

**§1, §2, §3, §6 and §10 read and approved, Maxime MARCONATO (aka
MaaaX^^, aka EPOCH84), 2026-11-15.** Any later change is dated and
signed. The lots of §5 are approved one by one, each at its point.

## 1. The grid

One row per language, one column per guarantee:

| | Guarantee (`docs/guarantees.md` §2) |
|---|---|
| G1 | No undefined behavior outside a named `unsafe` block |
| G2 | Lifetimes decided at compile time, no garbage collector |
| G3 | No data races |
| G4 | Nothing hidden: a function can be read within the function |
| G5 | No forgotten case |

**A cell holds four things**: a status, the mechanism in one line, the
cost in one line, the source.

**The status is one of four words**, and nothing else:

| Status | What it means |
|---|---|
| `guaranteed` | The compiler refuses the program that breaks the guarantee, in the language as it is written outside a named escape |
| `checked at run time` | The program that breaks it is stopped or reported when it runs, by a check the implementation puts there by default |
| `by convention` | The language gives the means and imposes nothing: discipline, an optional tool, a mode that is not the default |
| `absent` | The language has no means, or chose the opposite — a garbage collector, for G2 |

A fifth word, `not read`, marks a cell nobody has filled yet. It is the
only thing an unfilled cell may contain, and a lot is done when none of
its cells says it.

**A status is never qualified.** A language that holds a guarantee in
part takes the status of the weakest part, and the mechanism line says
which part is stronger. "Mostly guaranteed" is the adjective this grid
exists to refuse.

**The cost names the measurement that pays.** It opens on one or more
of these words, then a colon and one line that says how:

| Word | The measurement of requirements §8 |
|---|---|
| `spec` | Short spec |
| `compile time` | Fast to compile |
| `speed` | Fast code |
| `refusals` | Checker not too strict |
| `reading` | Readable |
| `stability` | Stable |
| `hidden` | Nothing hidden |
| `none` | The source read shows no cost on any of them |
| `not found` | A cost exists and no measurement of requirements §8 carries it; the line says which |

For a status `absent`, the cost is what the language pays instead:
requirements §3 already says that Go pays with a garbage collector and
Zig with run-time checks and discipline. That line is what the row is
read for.

**The grid is checked by the check script** (`docs/measurements.md`
§10): every language of §3 has its row in §4 and its five cells in §5,
every status is one of the five words, every cost opens on a word of
the table, a filled cell has its mechanism, its cost and its source, an
unfilled one has nothing, and the row of §4 says what the cells of §5
say.

## 2. The rule of re-reading

The mechanisms of §7 to §9 were written from memory. Nothing enters
the grid that way.

1. **Primary sources only**: the reference or the specification of the
   language, its official documentation, a proposal accepted by its
   project, a text signed by its authors. Anything else serves to find
   the primary source, and is not cited.
2. **Every source is dated**: the address, the version of the language
   or of the document, the day it was read. Each language of §5 ends
   on the list of its sources.
3. **A quotation where the fact surprises**, or contradicts what §7
   expected: the reader must be able to check the sentence, not the
   summary.
4. **Nothing from memory.** A cell that was not re-read stays
   `not read`. A language whose primary source cannot be read says so
   in place of its cells.
5. **A verdict of a compiler is run, not quoted**, whenever the
   compiler is at hand, and the cell names the version. What was run
   says "run"; what was read says "read".
6. **`absent` is established, not assumed**: by the language's own
   statement, or by saying what was searched and where. Not finding is
   first a measure of the search.

## 3. The languages

Eighteen languages, in five lots. **The list is frozen**: a language
enters or leaves by a dated decision.

| Language | Lot | Why it is read |
|---|---|---|
| Rust | 2.2 | The base: ownership, borrowing, `Send` and `Sync`, sum types, editions |
| Zig | 2.3 | Nothing hidden as a doctrine; safety by run-time checks and discipline |
| Austral | 2.3 | Linear types, a specification kept small on purpose |
| Hylo | 2.3 | Mutable value semantics: the guarantees without references in the language |
| Vale | 2.3 | Generational references: memory safety by cheap run-time checks |
| Mojo | 2.3 | Ownership on a Python syntax |
| Ada | 2.4 | Written to be read and maintained for thirty years by others |
| SPARK | 2.4 | The subset of Ada that proves the absence of run-time errors |
| Swift | 2.4 | Started simple, became enormous: the counter-example of the budget |
| Go | 2.5 | A short specification, a compatibility promise kept, a garbage collector |
| OCaml | 2.5 | Algebraic types and very short compile times, with a garbage collector |
| Erlang | 2.5 | No shared memory: actors and messages |
| Pony | 2.5 | Data races excluded at compile time by capabilities on references |
| C | 2.6 | The ABI every language must speak; the reference of the measurements |
| C++ | 2.6 | Destructors and RAII, the model refused at point 1.1 |
| Fortran | 2.6 | Faster than C on arrays because they do not alias |
| Halide | 2.6 | Beats hand-written C by separating the algorithm from its schedule |
| ISPC | 2.6 | Beats hand-written C by expressing data parallelism |

The reasons are those of §7, in a line; they are expectations, and the
lot checks them.

**Two additions to the starting list**, decided with the form: C++, for
the destructor that point 1.1 refused and for the recipe the budget was
written against; Pony, for one more way to exclude data races at
compile time. **Ada and SPARK have a row each**: one checks at run time
what the other proves, and one row could not hold both statuses.
**Halide and ISPC have a row each** for the same reason of form.

**WLangage and PHP are not in this grid.** They are read for the
library — the single convention, and its counter-model — and have
nothing to say of G1 to G5. They belong to point 2.7, with a grid of
their own whose form is fixed there.

**The backends are not read here.** `docs/targets.md` §3 re-read
Cranelift and LLVM against the constraints of the targets; the choice
and what it still needs to read belong to step 7.

## 4. The grid, at a glance

| Language | G1 | G2 | G3 | G4 | G5 |
|---|---|---|---|---|---|
| Rust | guaranteed | guaranteed | guaranteed | absent | by convention |
| Zig | not read | not read | not read | not read | not read |
| Austral | not read | not read | not read | not read | not read |
| Hylo | not read | not read | not read | not read | not read |
| Vale | not read | not read | not read | not read | not read |
| Mojo | not read | not read | not read | not read | not read |
| Ada | not read | not read | not read | not read | not read |
| SPARK | not read | not read | not read | not read | not read |
| Swift | not read | not read | not read | not read | not read |
| Go | not read | not read | not read | not read | not read |
| OCaml | not read | not read | not read | not read | not read |
| Erlang | not read | not read | not read | not read | not read |
| Pony | not read | not read | not read | not read | not read |
| C | not read | not read | not read | not read | not read |
| C++ | not read | not read | not read | not read | not read |
| Fortran | not read | not read | not read | not read | not read |
| Halide | not read | not read | not read | not read | not read |
| ISPC | not read | not read | not read | not read | not read |

## 5. The cells, language by language

### Rust

**Read and approved, Maxime MARCONATO (aka MaaaX^^, aka EPOCH84),
2026-12-14.**

| Guarantee | Status | Mechanism | Cost | Source |
|---|---|---|---|---|
| G1 | guaranteed | The operations that can break memory safety are refused outside `unsafe`; what a type cannot prove — an index, a division, an overflow in a debug build — stops the program when it runs | speed, spec: checks at run time where the type proves nothing, and an `unsafe` sub-language whose aliasing rules "are not determined yet" | Reference, Unsafety and its two chapters on behavior; Nomicon; run |
| G2 | guaranteed | One owner per value, dropped where the owner leaves its scope; the borrow checker refuses the reference that outlives what it points to; no collector, and counting only in the named types `Rc` and `Arc` | refusals, reading, spec: correct programs are refused, lifetimes are written in the signatures where they cannot be elided, and the Reference does not specify the checker | Reference, Destructors and Lifetime elision; Nomicon; RFC 2094; Polonius, 2023 and 2026; run |
| G3 | guaranteed | A `&mut` is never aliased, and two marker traits that the compiler derives, `Send` and `Sync`, decide what may cross to another thread | spec: little beyond G2 — races are "prevented mostly through Rust's ownership system alone" —, two traits that are unsafe to implement | Nomicon, Races and Send and Sync; Reference, Auto traits; run |
| G4 | absent | Rust chose the opposite: a destructor runs at the closing brace, operators and dereferences call user code through traits, coercions are implicit, macros extend the syntax, a panic unwinds and can be caught | hidden, reading: a line runs user code it does not name, and the reader must know the traits of every type on it | Reference, Destructors, Operator expressions, Type coercions, Macros and Panic; std, `catch_unwind`; run |
| G5 | by convention | A `match` that forgets a variant is refused and no reference is null, but an ignored `Result` is a lint that warns: the program compiles | none: the sources read state no cost | Error index, E0004; Reference, Diagnostic attributes; Book, 6.1 and 6.2; `core::result`; run |

**Read on 2026-11-17, at Rust 1.100.0**, the stable release of that day
(2026-11-12). **"Run"** means compiled or executed here, on 2026-11-17
and 2026-11-18, by `rustc` 1.97.1 (stable) or by `rustc` 1.100.0-nightly
of 2026-09-21 and its Miri, on witnesses of a few lines each, kept
outside the repository. Everything else was read. 1.100.0 itself was not
run.

**G1.** The Reference lists what "cannot be used in the safe subset of
Rust", among them: dereferencing a raw pointer, touching a mutable
static, reading a field of a union, calling an unsafe function,
implementing an unsafe trait, declaring an `extern` block, applying an
unsafe attribute. Run:
a raw pointer dereferenced outside `unsafe` is refused (`E0133`); an
index out of bounds compiles and stops the program (exit 101, "index
out of bounds: the len is 4 but the index is 10").

- **Overflow has two defined outcomes, and the build chooses.** With
  debug assertions "implementations must insert dynamic checks that
  panic on overflow"; other builds "may result in panics or silently
  wrapped values on overflow, at the implementation's discretion". Run:
  `250 + 10` in a `u8` stops the program without `-O` and prints `4`
  with it. Neither is undefined; the same source does two things.
- **The cost, in the Reference's words**: "Rust's type system is a
  conservative approximation of the dynamic safety requirements, so in
  some cases there is a performance cost to using safe code." Nothing
  was measured here.
- **The `unsafe` side is not finished.** "There is no formal model of
  Rust's semantics for what is and is not allowed in unsafe code"; "The
  exact aliasing rules are not determined yet"; "The memory model of
  Rust is incomplete and not fully decided."
- **The 2024 edition closed doors that were open.** `extern` blocks
  must now be written `unsafe extern`; `no_mangle`, `export_name` and
  `link_section` must be written `#[unsafe(...)]`; `std::env::set_var`
  became unsafe — "The standard library originally defined these as
  safe functions, but it was later determined that was not correct."
  Run: `#[no_mangle]` without `unsafe` compiles in edition 2021 and is
  refused in edition 2024. The earlier editions are still accepted.
- **The compiler has a hole the language does not have.** Issue
  rust-lang/rust#25860, "Implied bounds on nested references + variance
  = soundness hole", opened on 2015-05-28, still open, labelled
  `I-unsound`. Run: its second example, with a use added and no
  `unsafe` anywhere, compiles without a warning under 1.97.1 and under
  the nightly, and prints freed memory; Miri reports "encountered a
  dangling reference (use-after-free)". The status stays `guaranteed`:
  the project files it as a bug of the implementation, and the language
  as written excludes the program. What the row shows is the distance
  between the two, eleven years wide.

**G2.** Run: a value used after it was moved is refused (`E0382`), a
reference that outlives its referent is refused (`E0597`).

- **The place is in the source, the decision is not always.** "It turns
  out that Rust actually tracks whether a type should be dropped or not
  at runtime": a value moved on one path only is dropped, or not, at
  the brace, on a flag kept on the stack that no line shows.
- **A leak is safe.** "Rust also doesn't prevent this. In fact Rust has
  a function for doing this: `mem::forget`", and "The most famous
  example is creating a cycle of reference-counted pointers using
  interior mutability." Run: a cycle of two `Rc` compiles and runs, and
  Miri reports "memory leaked". G2 in Rust says where a value is
  released if it is, not that it is.
- **The checker is not in the Reference.** Its table of contents has no
  chapter for it, and the words "borrow check" occur six times in the
  whole text of 1.100.0 (searched in the one-page version), none of
  them stating the analysis. RFC 2094, which describes it, weighs
  22,077 tokens under the worst of the four vocabularies of
  `tools/tokcount` (measured here), more than a fifth of Shrimp's
  ceiling. The project's goal for 2026 lists: "Build a formal model
  and specification of the borrow checking analysis in a-mir-formality,
  and upstream it into the Rust reference."
- **Refusals**: see Polonius, below.

**G3.** "Safe Rust guarantees an absence of data races", and "Rust does
not prevent general race conditions". Run: an `Rc` moved into
`thread::spawn` is refused (`E0277`, "`Rc<u32>` cannot be sent between
threads safely"); two scoped threads writing one variable are refused
(`E0499`); a `static mut` touched outside `unsafe` is refused
(`E0133`). `Send` and `Sync` "are also automatically derived traits":
no line of a type says whether it may cross a thread, the compiler
works it out from the fields.

**G4.** Run: a `main` of two lines — a sum of two values of a user
type, then a call that takes a reference to the result — runs user
code five times that no line names: one `add`, one `deref`, three
`drop`. It compiles without a warning.

- The Reference says each of them plainly: "When an initialized
  variable or temporary goes out of scope, its destructor is run";
  "Many of the following operators can also be overloaded using
  traits"; "Type coercions are implicit operations that change the type
  of a value"; in a method call "the receiver may be automatically
  dereferenced or borrowed"; "The functionality and syntax of Rust can
  be extended with custom definitions called macros".
- **A panic is a catchable exit.** Of `catch_unwind`: "Invokes a
  closure, capturing the cause of an unwinding panic if one occurs."
  The same page adds: "It is not recommended to use this function for
  a general try/catch mechanism."
- **What Rust keeps visible**: the `?` is written, and a function-like
  macro is called with a `!`.

**G5.** Run: a `match` that forgets a variant is refused (`E0004`,
"non-exhaustive patterns: `Light::Amber` not covered"). A result that
nobody reads compiles with one warning ("unused `Result` that must be
used"); `let _ =` in front of it compiles with none; the same program
under `#![deny(unused_must_use)]` is refused.

- **The weakest part decides.** `Result` carries `#[must_use]`, an
  attribute that "marks a value that should be used" and feeds a lint.
  The strong part is the `match`; the status is that of the result.
- **The rule of exhaustiveness is not in the Reference's chapter on
  `match`**: the word does not occur there (searched). It is in the
  error index — "the compiler cannot guarantee a matching pattern for
  one or more possible inputs to a match expression" — and in the Book:
  "Matches in Rust are exhaustive".
- **Absence is a type.** "Rust doesn't have the null feature that many
  other languages have" (Book), and a reference "must be aligned and
  non-null" (Reference).
- **A wildcard satisfies the rule.** "The wildcard pattern (an
  underscore symbol) matches any value": an arm `_` takes the variant
  added later without a word. G5 asks that every alternative be handled
  explicitly; what that means for a wildcard is a question for step 3.

**Polonius.** The refusals of G2, and what removing one of them costs.

- **A correct program, named in 2017, is still refused.** RFC 2094
  called it problem case #3 and described an analysis meant to accept
  it. The checker that shipped does not: "Issues like 'NLL problem
  case #3', issue #47680 and others, were therefore deferred from
  NLLs, and left as future work, Polonius" (2023). Run: `get_default`
  is refused by 1.97.1 (`E0499`, twice).
- **Polonius Alpha was announced as the default on nightly on
  2026-08-04**, "in preparation for stabilization in the next few
  months". Run: the
  nightly of 2026-09-21 accepts `get_default` with no flag and refuses
  it under `-Zpolonius=off`. The release notes up to 1.100.0 do not
  name Polonius (searched): on stable, the program is still refused as
  far as was read.
- **It is a subset, and the work stops there.** "Polonius Alpha is not
  perfect; some programs that would compile under legacy Polonius (the
  slow original implementation) don't compile with Polonius Alpha."
  Run: the announcement's own example, a conditional reborrow
  in a loop, is refused by 1.97.1 and by the nightly (`E0499`, `E0503`)
  and accepted under `-Zpolonius=legacy`. And: "we don't currently have
  any concrete plans to continue active feature work on the Polonius
  implementation after the stabilization of Polonius Alpha."
- **Precision is paid in compile time.** The first implementation
  failed on it: "performance was a critically-limiting factor". The new
  one "currently does strictly equal or more work compared to NLL";
  "The worst case we've seen is a 2-3x regression"; and the goal: "We
  are willing to accept a performance cost in the range of 10–20%".
  Which cost, the goal does not say.
- **For the corpus** (`docs/measurements.md` §6): the verdict of
  `rustc` on `get_default` depends on the version. The entry names it.

**Tree Borrows.** The `unsafe` side of G1: which unsafe code is
undefined because it breaks what the compiler assumes of a reference.

- **Two candidate models, neither adopted.** Miri checks Stacked
  Borrows by default and Tree Borrows under `-Zmiri-tree-borrows`, both
  marked "Experimental"; "it is likely that the eventual final aliasing
  model of Rust will be stricter than Tree Borrows".
- **Why a second one**: Stacked Borrows "rules out several patterns
  that turn out to be common in real-world unsafe Rust code"; on "the
  30 000 most widely used Rust crates", Tree Borrows "rejects 54% fewer
  test cases than Stacked Borrows does" (abstract of the paper; the
  paper itself was not read).
- **Run**: one program of ten lines — a parent pointer read while a
  child `&mut` is held, then a write through the child — is undefined
  behavior under Stacked Borrows and prints `1` under Tree Borrows.
  The same `unsafe` block is right or wrong according to the model.
- **The interpreter has no specification to check against**: "Miri does
  not catch every violation of the Rust specification in your program,
  not least because there is no such specification."

**Against the starting list (§7).** It expected "the guarantees and
their proven implementation". Found: three guarantees of five; an
implementation with a hole open since 2015; an `unsafe` sub-language
still undecided at 1.100.0; a checker specified outside the Reference.
It expected compile times among what to avoid: no source read ties
them to the guarantees. The project's two surveys of 2025 — compiler
performance, and State of Rust — put slow builds among the first
problems and name linking, incremental rebuilds and procedural macros;
the word "borrow" occurs in neither post (searched). Async, procedural
macros and signatures are outside the five guarantees and were not
read.

**Not read**: the Ferrocene Language Specification; the Tree Borrows
paper beyond its abstract; the full reports of the two surveys, of
which only the posts were read. **Not measured**: what the run-time
checks cost in speed (`docs/measurements.md` §4, at step 7).

**Sources**, all read on 2026-11-17.

- *The Rust Reference*, 1.100.0, https://doc.rust-lang.org/stable/reference/
  — Unsafety, The `unsafe` keyword, Behavior considered undefined,
  Behavior not considered unsafe, Memory model, Destructors, Lifetime
  elision, Special types and traits, Type coercions, Macros, Panic,
  Patterns, Diagnostic attributes; array, `match`, operator and method
  call expressions; the one-page version for the searches.
- *The Rustonomicon*, 1.100.0, https://doc.rust-lang.org/stable/nomicon/
  — Meet Safe and Unsafe, What Unsafe Rust Can Do, Data Races and Race
  Conditions, Send and Sync, Leaking, Drop Flags.
- *The Rust Programming Language*, 1.100.0,
  https://doc.rust-lang.org/stable/book/ — chapters 6.1 and 6.2.
- Error index, `E0004`, 1.100.0,
  https://doc.rust-lang.org/stable/error_codes/E0004.html
- Standard library, 1.100.0: `std::panic::catch_unwind`, and the
  source of `core::result`, https://doc.rust-lang.org/stable/std/
- *The Rust Edition Guide*, 1.100.0,
  https://doc.rust-lang.org/stable/edition-guide/rust-2024/ — Unsafe
  attributes, Unsafe `extern` blocks, Newly unsafe functions.
- Release notes, `RELEASES.md` of rust-lang/rust, up to 1.100.0
  (2026-11-12).
- RFC 2094, *Non-lexical lifetimes*, started 2017-08-02,
  rust-lang/rfcs at commit `f17e862`,
  https://github.com/rust-lang/rfcs/blob/master/text/2094-nll.md
- "Non-lexical lifetimes (NLL) fully stable", 2022-08-05,
  https://blog.rust-lang.org/2022/08/05/nll-by-default/
- "Polonius update", 2023-10-06,
  https://blog.rust-lang.org/inside-rust/2023/10/06/polonius-update/
- "Enabling the next iteration of the borrow checker on nightly",
  2026-08-04,
  https://blog.rust-lang.org/2026/08/04/enabling-polonius-alpha-on-nightly/
- Rust project goals, 2026, "Stabilize and model Polonius Alpha",
  https://goals.rust-lang.org/2026/polonius.html
- Issue rust-lang/rust#25860, last updated 2026-10-13,
  https://github.com/rust-lang/rust/issues/25860
- Miri, `README.md` at commit `c396ec6` (2026-08-28),
  https://github.com/rust-lang/miri
- Villani, Hostert, Dreyer, Jung, *Tree Borrows*, PLDI 2025, abstract,
  https://plf.inf.ethz.ch/research/pldi25-tree-borrows.html
- "Rust compiler performance survey 2025 results", 2025-09-10,
  https://blog.rust-lang.org/2025/09/10/rust-compiler-performance-survey-2025-results/
- "2025 State of Rust Survey Results", 2026-03-02,
  https://blog.rust-lang.org/2026/03/02/2025-State-Of-Rust-Survey-results/

### Zig

| Guarantee | Status | Mechanism | Cost | Source |
|---|---|---|---|---|
| G1 | not read | | | |
| G2 | not read | | | |
| G3 | not read | | | |
| G4 | not read | | | |
| G5 | not read | | | |

### Austral

| Guarantee | Status | Mechanism | Cost | Source |
|---|---|---|---|---|
| G1 | not read | | | |
| G2 | not read | | | |
| G3 | not read | | | |
| G4 | not read | | | |
| G5 | not read | | | |

### Hylo

| Guarantee | Status | Mechanism | Cost | Source |
|---|---|---|---|---|
| G1 | not read | | | |
| G2 | not read | | | |
| G3 | not read | | | |
| G4 | not read | | | |
| G5 | not read | | | |

### Vale

| Guarantee | Status | Mechanism | Cost | Source |
|---|---|---|---|---|
| G1 | not read | | | |
| G2 | not read | | | |
| G3 | not read | | | |
| G4 | not read | | | |
| G5 | not read | | | |

### Mojo

| Guarantee | Status | Mechanism | Cost | Source |
|---|---|---|---|---|
| G1 | not read | | | |
| G2 | not read | | | |
| G3 | not read | | | |
| G4 | not read | | | |
| G5 | not read | | | |

### Ada

| Guarantee | Status | Mechanism | Cost | Source |
|---|---|---|---|---|
| G1 | not read | | | |
| G2 | not read | | | |
| G3 | not read | | | |
| G4 | not read | | | |
| G5 | not read | | | |

### SPARK

| Guarantee | Status | Mechanism | Cost | Source |
|---|---|---|---|---|
| G1 | not read | | | |
| G2 | not read | | | |
| G3 | not read | | | |
| G4 | not read | | | |
| G5 | not read | | | |

### Swift

| Guarantee | Status | Mechanism | Cost | Source |
|---|---|---|---|---|
| G1 | not read | | | |
| G2 | not read | | | |
| G3 | not read | | | |
| G4 | not read | | | |
| G5 | not read | | | |

### Go

| Guarantee | Status | Mechanism | Cost | Source |
|---|---|---|---|---|
| G1 | not read | | | |
| G2 | not read | | | |
| G3 | not read | | | |
| G4 | not read | | | |
| G5 | not read | | | |

### OCaml

| Guarantee | Status | Mechanism | Cost | Source |
|---|---|---|---|---|
| G1 | not read | | | |
| G2 | not read | | | |
| G3 | not read | | | |
| G4 | not read | | | |
| G5 | not read | | | |

### Erlang

| Guarantee | Status | Mechanism | Cost | Source |
|---|---|---|---|---|
| G1 | not read | | | |
| G2 | not read | | | |
| G3 | not read | | | |
| G4 | not read | | | |
| G5 | not read | | | |

### Pony

| Guarantee | Status | Mechanism | Cost | Source |
|---|---|---|---|---|
| G1 | not read | | | |
| G2 | not read | | | |
| G3 | not read | | | |
| G4 | not read | | | |
| G5 | not read | | | |

### C

| Guarantee | Status | Mechanism | Cost | Source |
|---|---|---|---|---|
| G1 | not read | | | |
| G2 | not read | | | |
| G3 | not read | | | |
| G4 | not read | | | |
| G5 | not read | | | |

### C++

| Guarantee | Status | Mechanism | Cost | Source |
|---|---|---|---|---|
| G1 | not read | | | |
| G2 | not read | | | |
| G3 | not read | | | |
| G4 | not read | | | |
| G5 | not read | | | |

### Fortran

| Guarantee | Status | Mechanism | Cost | Source |
|---|---|---|---|---|
| G1 | not read | | | |
| G2 | not read | | | |
| G3 | not read | | | |
| G4 | not read | | | |
| G5 | not read | | | |

### Halide

| Guarantee | Status | Mechanism | Cost | Source |
|---|---|---|---|---|
| G1 | not read | | | |
| G2 | not read | | | |
| G3 | not read | | | |
| G4 | not read | | | |
| G5 | not read | | | |

### ISPC

| Guarantee | Status | Mechanism | Cost | Source |
|---|---|---|---|---|
| G1 | not read | | | |
| G2 | not read | | | |
| G3 | not read | | | |
| G4 | not read | | | |
| G5 | not read | | | |

## 6. The place of the text, and its approval

**One document, this one.** The grid is read across languages; a file
per language would hide the columns.

**Approved lot by lot.** Each of points 2.2 to 2.6 fills its languages
and is read and approved at its closing, with a dated line under the
heading of each language. Point 2.9 then reads the columns and writes
what the grid says to step 3. Eighteen languages approved in one
sitting would be approved unread.

**The starting list stays** in §7 to §9 as it was written on
2026-10-20, from memory, with the two rows added on 2026-11-15: it is
the record of what was expected. Point 2.9 sets it beside what was
found.

**`docs/guarantees.md` is not touched.** Its "Who has it" lines were
re-read on 2026-10-21 and stand as approved; the grid takes them up
and extends them.

## 7. The starting list, a priori

Written on 2026-10-20, before any re-reading: the reason for each
entry, and what was expected of it. Cited from memory.

| Language | Why read it | What we take from it, a priori | What we avoid |
|---|---|---|---|
| **Rust** | The base. Ownership, borrowing, `Send`/`Sync`, sum types, `Result`/`?`, traits, editions, cargo | The guarantees and their proven implementation | Compile times, async, procedural macros, unreadable signatures |
| **Zig** | "Nothing hidden": no hidden control flow or allocation, explicit allocators, `comptime` in place of generics and macros, errors and optionals as values; reference in one page | The doctrine of the explicit, `comptime` | Not safe by construction; not at 1.0, breaks with every version |
| **Go** | Spec readable in an afternoon, compatibility promise kept since 2012, complete `std`, `x/` incubator | Library governance, stability | The garbage collector, `nil`, races not forbidden |
| **Ada / SPARK** | Designed to be read and maintained for thirty years by others; SPARK proves the absence of run-time errors, and borrowed an ownership model from Rust for its pointers | Readability, contracts, proof | Verbosity, the ecosystem |
| **Hylo** | Mutable value semantics, zero references in the language: the attempt to keep Rust's guarantees while throwing away the complexity | The model, if it holds | Research, not stable |
| **Austral** | Linear types, tiny specification | Spec size as a discipline | Niche |
| **Vale** | Generational references: memory safety through cheap run-time checks | One point on the safety/cost grid | Research |
| **Mojo** | Ownership on a Python syntax, by the author of LLVM and Swift | What it simplified from Rust | Proprietary, in motion |
| **Swift** | Started simple, became enormous; strict Rust-style concurrency in Swift 6 | The counter-example for the complexity budget | — |
| **OCaml** | Algebraic types, inference, very short compile times; the first Rust compiler was written in it | Compile speed as a goal | The garbage collector |
| **Erlang** | No shared memory: actors and messages, forty years in telecom | The simplest concurrency model that is reliable | Not a systems language |
| **C** | The industry's ABI: every language has to talk to it | The boundary | Everything else |
| **Fortran** | Faster than C on numerical computing because its arrays do not alias | The proof that rigor makes speed | — |
| **Halide, ISPC** | Beat hand-written C by expressing parallelism | What a language can say that C cannot | Restricted domain |
| **WLangage** | Enormous and consistent library, one prefix per family | The single convention | Proprietary, a platform rather than a language |
| **PHP** | Enormous and inconsistent library | — | The inconsistency |
| **C++** | Destructors and RAII, the model point 1.1 refused; the language that took the best of every other | What a destructor costs the reader, seen where it was invented | The recipe, and the size it led to |
| **Pony** | Data races excluded at compile time by capabilities on references, with actors | One more answer to G3 | A garbage collector per actor |

## 8. Mechanisms and projects to follow

- **Polonius**, new formulation of Rust's borrow checker;
  **Tree Borrows**, aliasing model for `unsafe`; **Verus**,
  verification of Rust programs; **Dafny**, **Lean**, for what proof
  costs and yields.
- **Backends**: LLVM (Rust, Swift, Zig, Clang), Cranelift (simple,
  compiles fast), QBE (tiny, used by Hare), emitted C (Nim; cfront at
  the origin of C++).
- **Incubation**: `golang.org/x/`, Boost → C++, `hashbrown` and
  `once_cell` → Rust's `std`, PEP 594 (removal of Python's dead
  batteries).

## 9. Books and texts

- Pierce, *Types and Programming Languages* — the mathematically
  understood core on which everything that has succeeded in the last
  twenty years is built.
- Nystrom, *Crafting Interpreters* — the complete pipeline in practice.
- Cooper and Torczon, *Engineering a Compiler*; Aho, Lam, Sethi, Ullman,
  *Compilers* — the dragon book, for the backend.
- Dijkstra, *On the foolishness of "natural language programming"*
  (EWD667, 1978) — why the artifact stays formal.

## 10. Set aside

| Option | Why not |
|---|---|
| One file per language | The grid is read by column as much as by row |
| A status in free words | "Mostly", "largely", "in practice": the grid would say what its author feels |
| A qualified status, "guaranteed in part" | Every language holds every guarantee in part; the weakest part is the one a program meets |
| A cost in free words | A cost that names no measurement cannot be set beside Shrimp's |
| Secondary sources | They repeat each other, and the one they repeat is the primary source |
| Cells filled from memory and corrected later | The plausible is what passes every re-reading |
| The whole grid approved at point 2.9 | Too much to read in one sitting |
| WLangage and PHP in the grid of the guarantees | Ten cells saying `absent`, for two languages read for their library |
| Ada and SPARK on one row | One row, two statuses |
| The backends as a lot of this step | Already re-read where they constrain something (`docs/targets.md` §3); chosen at step 7 |
| A grid nothing checks | Fixed at the first language, drifting at the third |
