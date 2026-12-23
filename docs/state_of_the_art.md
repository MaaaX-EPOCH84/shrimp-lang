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
| Zig | by convention | by convention | by convention | by convention | guaranteed |
| Austral | by convention | guaranteed | absent | guaranteed | by convention |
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

**Read and approved, Maxime MARCONATO (aka MaaaX^^, aka EPOCH84),
2026-12-22.**

| Guarantee | Status | Mechanism | Cost | Source |
|---|---|---|---|---|
| G1 | by convention | Most illegal behavior is checked and stops the program in the `debug` and `safe` modes; the rest — a dangling pointer, a value left `undefined` — is checked in no mode and marked by no keyword, and the `fast` and `small` modes remove every check | speed: the checks, where they are kept — `safe` is listed "Medium runtime performance", `fast` "Fast"; where they are removed the checked behavior becomes undefined | Reference, Illegal Behavior, Optimization Mode, `undefined`, Memory; run |
| G2 | by convention | No collector and no memory management by the language: every release is a call the programmer writes, `defer` and `errdefer` place it, and who owns a pointer is said in documentation; an allocator of the library reports leaks and double frees when it runs | reading, not found: every release is written and read by hand; a use after free compiles and runs, and no measurement carries what that costs | Reference, Memory, `defer`, `errdefer`; release notes 0.17.0, SafeAllocator; run |
| G3 | by convention | Threads, a mutex and atomic builtins come with no rule: two threads writing one variable compile in every mode; an optional flag, `-fsanitize-thread`, reports the race when it runs | not found: nothing is paid in the language; a racy program compiles and counts wrong, and no measurement carries it | Reference, Thread Local Variables, Atomics, Single Threaded Builds; compiler help; `std.Io.Mutex`; run |
| G4 | by convention | No exception, no destructor, no operator overloading, no macro, no allocation by the language: the compiler refuses or has none of them; but a value is converted without a word — an integer widened, an integer made a float, a value wrapped in an optional — and writing `@as` is left to the programmer | none: the sources read state no cost, and give it as a gain in reading | Home page; "Why Zig"; Reference, Operators, Casting, `defer`, Pass-by-value Parameters, Panic Handler; run |
| G5 | guaranteed | A `switch` without `else` must list every value, an error union or any non-void value left unused is a compile error, and no pointer is null: absence is the type `?T`, an error the type `E!T` | none: the sources read state no cost | Reference, `switch`, Errors, Optionals, Pointers, C Pointers; "Why Zig"; run |

**Read on 2026-12-22, at Zig 0.17.1**, the latest release of that day
(2026-11-02); Zig has no stable release in the sense of a 1.0.
**"Run"** means compiled or executed here, on 2026-12-22, by `zig`
0.17.1 for x86_64-linux, the official archive checked against the
SHA-256 of the download index, on witnesses of a few lines each, kept
outside the repository. Everything else was read.

**G1.** Zig names it Illegal Behavior and splits it in two. "Some
Illegal Behavior is safety-checked": the compiler inserts a check, and
"the safety check 'fails', which triggers a panic". "All other Illegal
Behavior is unchecked, meaning the compiler is unable to insert safety
checks for it. If Unchecked Illegal Behavior is invoked at runtime,
anything can happen"; "This is similar to the concept of 'undefined
behavior' in some other languages."

- **The mode decides, and two of four turn the checks off.** "safety
  checks are disabled by default in the fast and small optimization
  modes", and then "Safety-Checked Illegal Behavior behaves like
  Unchecked Illegal Behavior; that is, any behavior may result from
  invoking it." Run: an index of 10 in an array of 4 stops the program
  in `debug` and in `safe` ("index out of bounds: index 10, len 4",
  exit 134) and prints `00` under `-Ofast`, exit 0; `250 + 10` in a
  `u8` stops it in `debug` and in `safe` ("integer overflow") and
  prints `4` under `-Ofast`.
- **A block can turn them off in any mode**: `@setRuntimeSafety`
  "Sets whether runtime safety checks are enabled for the scope that
  contains the function call". It is a builtin call among others, not
  a keyword that names the block.
- **What no mode checks.** "Once a function returns, any Pointers to
  variables in the function's stack frame become invalid references,
  and dereferencing them becomes unchecked Illegal Behavior." Run: a
  function that returns `&x` of a local is refused ("returning address
  of expired local variable 'x'") — a refusal the Reference does not
  state (searched); the same address passed through one `const`
  compiles, and the read prints `42` in `debug` and `-1870720528` in
  `safe`, exit 0 both times.
- **`undefined` is a value of every type.** "undefined can be coerced
  to any type. Once this happens, it is no longer possible to detect
  that the value is undefined." Run: a branch on an `i32` left
  `undefined` compiles and runs in every mode, and prints
  `-1431655766` in `debug` and `safe` — the `0xaa` bytes, "only an
  implementation feature, not a language semantic" — and `0` under
  `-Ofast`.
- **The stack is not checked**: "Zig code is not yet protected from
  stack overflow".
- **The status.** Not `checked at run time`: the weakest part is the
  behavior no mode checks, reached by ordinary code that no word
  marks. What Zig gives is the means — two modes that check, a refusal
  at compile time when the fault is known there.

**G2.** "The Zig language performs no memory management on behalf of
the programmer." There is no collector and nothing is released at a
brace: G2's second half holds by absence, its first half is the
programmer's.

- **The lifetime is a responsibility, in the Reference's words**: "It
  is the Zig programmer's responsibility to ensure that a pointer is
  not accessed when the memory pointed to is no longer available",
  and "there are some helpful conventions": "the documentation for
  the function should explain who 'owns' the pointer".
- **The place is written**: `defer` "Executes an expression
  unconditionally at scope exit", `errdefer` only when "the function
  returned with an error from the block". Run: two `defer`, each runs
  at the brace of its own block.
- **Run**: memory freed, then read through the old slice after a
  second allocation, compiles under `std.heap.smp_allocator` and
  prints the other allocation's `99` in `debug` and in `safe`, exit 0;
  an allocation never freed compiles and exits 0 without a word.
- **The tool is an allocator, and it is chosen.** `SafeAllocator`,
  introduced in 0.17.0 in place of `DebugAllocator`: "deinit reports
  all leaks", "Double frees and operation (resize, remap, and free)
  races panic or segmentation fault", "most writes after free will
  segmentation fault or are eventually detected and panic". Run under
  it: the leak is reported with the line of the allocation; a write
  after free followed by a second free stops the program ("double
  free"). Under another allocator nothing is reported.

**G3.** The Reference does not state a rule: the word "race" does not
occur in it outside "trace" and "brace" (searched in the one-page
text), the chapter Atomics is two lines of "TODO", and of async
functions it says they "regressed with the release of 0.11.0".

- **The means**: `threadlocal`, "which makes each thread work with a
  separate instance of the variable"; the builtins `@atomicLoad`,
  `@atomicStore`, `@atomicRmw`, `@cmpxchgWeak`, `@cmpxchgStrong`; a
  mutex in the library (`std.Io.Mutex`, read in the source of 0.17.1).
- **Run**: two threads adding one million times each to one global
  compile without a warning and print `1130816` in `debug` and
  `1569373` in `safe`, exit 0. With `-fsanitize-thread` ("Enable
  Thread Sanitizer", compiler help) the same program reports
  "ThreadSanitizer: data race" and exits 66. That flag did not build
  against this machine's own headers and built with `-target
  x86_64-linux-gnu`, Zig's bundled libc; under
  `-target x86_64-linux-musl` the binary crashed at start.
- **The status** is `by convention` and not `absent`: the means exist
  and nothing imposes them.

**G4.** The doctrine is on the home page: "No hidden control flow. No
hidden memory allocations. No preprocessor, no macros." And: "If Zig
code doesn’t look like it’s jumping away to call a function, then it
isn’t."

- **What the compiler refuses or does not have.** "There is no
  operator overloading. When you see an operator in Zig, you know
  that it is doing something from this table, and nothing else." Run:
  `a + b` on two structs is refused ("invalid operands to binary
  expression"). No destructor: the only code that runs at a brace is
  the `defer` written in the same function. No exception: an error is
  a value, and `try` is written.
- **Allocation is a convention the library keeps**: "There is no new
  keyword or any other language feature that uses a heap allocator";
  "by convention, there is no default allocator in Zig. Instead,
  functions which need to allocate accept an Allocator parameter."
  The language allocates nothing; that a library function says so in
  its signature is a rule of the standard library, not of the
  compiler.
- **The weakest part: conversions.** "Type coercions are only allowed
  when it is completely unambiguous how to get from one type to
  another, and the transformation is guaranteed to be safe. There is
  one exception, which is C Pointers." Run: one program passes a `u8`
  where a `u16` is expected, a `u8` where a `?u8` is, a pointer to an
  array where a slice is, and assigns a `u32` to an `f64`, without a
  word and without a warning; a `u16` assigned to a `u8` is refused
  ("unsigned 8-bit int cannot represent all possible unsigned 16-bit
  values"). None of these runs user code. G4 forbids implicit
  conversions (`docs/guarantees.md` §2); Zig permits the ones that
  lose nothing, and that is the part that decides.
- **Two things a line does not show.** A struct passed by value: "Zig
  may choose to copy and pass by value, or pass by reference,
  whichever way Zig decides will be faster." Run: a global struct of
  512 bytes passed by value to a function that writes the global and
  then reads its parameter prints the old value in `debug`, `safe` and
  `fast` — a copy all three times; one case, which does not show that
  Zig always copies. A failed check runs the panic handler, which a
  program may replace by a declaration named `panic` in its root file:
  user code, on a path that never returns.
- **For step 3**: either the signature says copy or reference, or the
  compiler chooses and guarantees that no program can tell.
- **Decided at the reading, MaaaX, 2026-12-22**: every implicit
  conversion is hidden — what is not explicit is hidden —, with no
  exception for a widening that loses nothing or follows from two
  written types. The rule is the same for every language of the grid.
- **Against `docs/guarantees.md`.** Its line "Who has it" named Zig
  for G4, on the home page's sentence. That sentence covers control
  flow, allocation and macros, and was read again as written; it does
  not cover conversions. The line is amended the same day.

**G5.** "When a switch expression does not have an else clause, it
must exhaustively list all the possible values. Failure to do so is a
compile error". Run: a `switch` that forgets a variant is refused
("switch must handle all possibilities", "unhandled enumeration
value: 'amber'"); a call whose error union nobody reads is refused
("error union ... is ignored"), and so is `_ =` in front of it
("error union is discarded"); a call whose `u8` nobody reads is
refused ("all non-void values must be used"); a `?u8` assigned to a
`u8` is refused; `null` assigned to a `*u8` is refused.

- **What Rust warns of, Zig refuses**, and beyond errors: every
  non-void value.
- **The explicit ways out compile**: `catch {}` and `_ =` on a plain
  value; `else` in a `switch`, which takes the variant added later
  without a word — the question G5 leaves to step 3, as for Rust's
  wildcard.
- **Unwrapping meets G1.** Run: `catch unreachable` on an error stops
  the program in `debug` ("attempt to unwrap error: Broken"); it is
  safety-checked illegal behavior, hence undefined under `-Ofast`.
- **Zero survives in one type**, `[*c]T`, which "Allows address 0":
  "The only valid reason for using a C pointer is in auto-generated
  code from translating C code."
- **The intent, in the project's words**: "Zig is designed such that
  the laziest thing a programmer can do is handle errors correctly".

**What it pays instead.** For G1, G2 and G3 Zig pays at run time, and
only where a check exists: a stop in two modes of four for what is
checked, nothing for a dangling pointer or a race unless a tool chosen
by the programmer is in place. The discipline is asked of the one who
writes. It buys a language with no checker to specify and no correct
program refused for ownership.

**Stability and specification**, outside the five guarantees and read
because §7 expected them.

- **Not at 1.0, and the language still moves.** The 0.17.0 release
  notes call the stabilization "a requirement before tagging Zig
  1.0"; "23 undecided language proposals remain open on the Codeberg
  issue tracker, and 61 undecided language proposals remain open on
  the legacy GitHub issue tracker". The same release removes four
  pieces of syntax or types: array multiplication, `void{}`, the
  capture of `errdefer`, `i0`.
- **The release says what it is**: "Zig has known bugs,
  miscompilations, and regressions."
- **No specification.** The grammar was made to agree with the parser
  in 0.17.0, which "unblocks future grammar changes and language
  specification work". The Reference is one page: 125,279 tokens at
  0.17.1 under the worst of the four vocabularies of `tools/tokcount`
  (measured here), against 117,907 at 0.15.1 (`docs/spec_size.md`).

**Against the starting list (§7).** It expected "not safe by
construction": found, and narrower than expected on one point — the
compiler refuses the direct return of a local's address. It expected
"not at 1.0, breaks with every version": found for 0.17.0; the other
versions were not read. It expected the doctrine of the explicit:
found for control flow and allocation, not for conversions. It
expected errors and optionals as values: found, and enforced harder
than in Rust. `comptime` is outside the five guarantees and was not
read.

**Not read**: the overview page of ziglang.org; the documentation of
the standard library beyond the two files named; the release notes
before 0.17.0; the issue trackers. 0.17.1 has no release notes of its
own (the address answers 404). **Not measured**: what the checks cost
in speed (`docs/measurements.md` §4, at step 7).

**Sources**, all read on 2026-12-22.

- *Zig Language Reference*, 0.17.1,
  https://ziglang.org/documentation/0.17.1/ — Introduction, `undefined`,
  Thread Local Variables, Operators, Pointers, C Pointers, `switch`,
  `defer`, Pass-by-value Parameters, Errors, Optionals, Casting,
  Atomics, Async Functions, `@setRuntimeSafety`, Optimization Mode,
  Single Threaded Builds, Illegal Behavior, Memory, Panic Handler; the
  one-page text for the searches. The copy shipped in the archive
  differs from it only by the build paths of its examples (compared).
- Home page, https://ziglang.org/
- "Why Zig When There is Already C++, D, and Rust?",
  https://ziglang.org/learn/why_zig_rust_d_cpp/
- 0.17.0 Release Notes, release of 2026-10-01,
  https://ziglang.org/download/0.17.0/release-notes.html — Language
  Changes, SafeAllocator Introduced, This Release Contains Bugs,
  Roadmap.
- Download index, https://ziglang.org/download/index.json — versions,
  dates and SHA-256.
- `zig build-exe --help`, 0.17.1 — `-O`, `-fsanitize-thread`.
- Standard library, source of 0.17.1 as shipped in the archive:
  `lib/std/heap/SafeAllocator.zig`, `lib/std/Io.zig` (`Mutex`).

### Austral

**Read and approved, Maxime MARCONATO (aka MaaaX^^, aka EPOCH84),
2026-12-23.**

| Guarantee | Status | Mechanism | Cost | Source |
|---|---|---|---|---|
| G1 | by convention | An overflow, a division by zero and an index out of bounds stop the program, always: there is no mode that removes the checks; no variable is uninitialized, and pointers exist only in a module that says `pragma Unsafe_Module`; but the result of a conversion between numeric types is stated nowhere, and the built-in one from a float to an integer is an unchecked C cast | speed: the checks, on every arithmetic operator — "the performance cost of overflow checking" | Features; Specification, Goals, Expressions, Unsafe Modules, Error Handling; Tutorial, Basic Types; compiler source; run |
| G2 | guaranteed | A value of a type declared `Linear` is used exactly once on every path, or the program is refused: a release is a call that consumes the value, forgetting it or making it twice does not compile; a reference lives in the block that borrows it; no collector, no destructor | reading, refusals: every release is written and linear values are threaded through the calls — "we sacrifice terseness and programmer ergonomics for simplicity" | Specification, Type System, Linearity Checking, Statements, Linear Types; Features; run |
| G3 | absent | No thread, no task and no lock in the specification, the standard library or the compiler; "Safe concurrency" is given as a benefit of linear types and nothing implements it | not found: a program is one thread, unless it calls C from an unsafe module where "all guarantees are lost" | Features; Specification, Linear Types, Capability-Based Security; compiler and library source, searched |
| G4 | guaranteed | No exception, no destructor, no macro, no overloading outside type classes, no operator on a user type, no call the source does not write; a value changes type only through a function that is called, and the refusal covers the widening that loses nothing | reading: longer code, by choice — Austral "has _much_ more verbose code around error handling" | Features; Specification, Error Handling, Linear Types, Module System; Tutorial, Basic Types; run |
| G5 | by convention | A `case` must name every case of a union and has no default; absence is `Option[T]` and no safe type is null; but a result is impossible to ignore only when its type is linear: a call whose `Either` or `Option` nobody reads compiles without a word | none: the sources read state no cost | Specification, Statements, Austral.Pervasive, Austral.Memory; run |

**Read on 2026-12-22.** The compiler is **Austral 0.2.0**, the latest
release of that day (2023-06-27, tag at commit `44c2098`); the
main branch is twenty-five commits further, the last on 2025-07-28
(`0962d2a`), and no release was cut from it. The specification is not
versioned with the compiler: it lives in the repository of the site,
read at commit `7e7e323` (2026-06-06), whose last three changes to the
specification are a quotation, a typo and a script address by their
titles; the one before is of 2023-11-09. **"Run"** means compiled or
executed here, on 2026-12-22, by `austral` 0.2.0 for x86_64-linux, the
official binary checked against the SHA-256 of its release notes and
started through this machine's loader (it names a Nix one), with `cc`
13.3.0 behind it — Austral emits C —, on thirty-six witnesses of a few
lines each, kept outside the repository. Everything else was read.

**The specification and the compiler are two languages.** The README
of 0.2.0 says: "The compiler implements every feature of the spec."
Run: the borrow statement as the specification writes it (`borrow X as
X' in R do`) is a parse error, and 0.2.0 wants `borrow x: &[T, R] :=
&y do`; the cast the specification gives for "Converting between
different integer and floating point types" is refused ("Cannot cast
to `Nat16` from `Nat8`"), and the conversion is a family of functions,
`toNat8` to `toFloat64`, that neither the specification nor the
tutorial names (searched). The specification still describes
`FixedArray`, which the release notes of 0.2.0 remove, and its chapter
Syntax opens on "This section is out of date." By the rule fixed for
2.3, the status is read in the text and the mechanism line says what
0.2.0 does; where they part, the paragraph says so.

**G1.** Austral does not promise the absence of undefined behavior:
the word occurs once in the specification, about a scheme of
exceptions it rejects (searched). What it promises is narrower —
"Austral has well-defined semantics for all arithmetic operations on
numeric types" — and, among its goals, "we sacrifice absolute safety
for implementational simplicity".

- **What is checked is always checked.** "Austral's built-in
  arithmetic operators abort on overflow"; of an index, "If an index
  is out-of-bounds, the program aborts"; of a division, "the program
  aborts due to a division-by-zero error". Run: `250 + 10` in a `Nat8`
  stops the program ("Overflow in trappingAdd (Nat8)", exit 255); an
  index of 10 in a span of 4 stops it ("Array index out of bounds.");
  a division by zero stops it. The compiler has one way to build, and
  no flag turns a check off (compiler help).
- **The way out is a function, and it is written**: `modularAdd` and
  its three siblings, "arithmetic that wraps around without abort".
- **No uninitialized variable.** A `let` without a value is a parse
  error (run): the grammar has no such form.
- **The escape is named, at the scale of a module.** "An unsafe module
  is a module that can access FFI features": it alone may import
  `Austral.Memory` and declare a foreign function. Run: the import
  without the pragma is refused ("Cannot import from the
  `Austral.Memory` module in a safe module"); with it, a read after
  `deallocate` and a second `deallocate` compile, and the C library
  stops the program on the second ("double free detected"). No
  keyword marks the unsafe lines inside such a module: the whole file
  is the block.
- **The weakest part: a number that changes type.** The specification
  says of a cast between numeric types that it "is valid", and nothing
  of its result. In 0.2.0 the conversion functions return an `Option`,
  and between integers the option is honest — run: `toNat8` of 200
  gives the value, of 300 gives `None`. From a float it is not: the
  source of the built-in module reads `Some(value => @embed(Int32,
  "((au_int32_t)($1))", value))`, a C cast with no test. Run, no
  unsafe module anywhere: `toInt32` of `1.0e30` prints `-2147483648`,
  and the same emitted C compiled with `-O2` prints `2147483647`. One
  program, two results, and the text chooses neither. The main branch
  carries the same line.
- **The stack is not checked.** The specification files a stack
  overflow under "Abstract Machine Corruption", for which "we can do
  nothing". Run: an unbounded recursion ends on a segmentation fault,
  exit 139, without a message.
- **The status.** Not `guaranteed`: Rust keeps that word with a hole in
  its compiler because the language as written excludes the program;
  here the text leaves the result open, which is what G1 forbids
  ("semantics left open"). Not `checked at run time`: nothing checks
  the conversion. The mechanism line says which part is stronger, and
  it is nearly all of it. Approved by MaaaX at the reading,
  2026-12-23.

**G2.** "A variable `x` of a linear type must be used once and exactly
once in the scope in which it is defined", and "You cannot return from
a function while there are any unconsumed linear values." There is no
collector — "not primarily because of performance concerns, but
because it would require an arbitrarily complex runtime" — and no
destructor: nothing runs at the end of a block.

- **Run, six refusals**: a linear value never consumed ("is not
  consumed by the time of the return statement"); consumed twice
  ("has already been consumed"); forgotten on one path only, an early
  `return` inside an `if`; consumed in a loop; returned by a call and
  dropped ("Cannot discard a value in the `Linear` universe");
  consumed while borrowed ("cannot be consumed while it is
  borrowed").
- **A reference cannot outlive its block.** It carries the name of a
  region that exists only inside the borrow statement; outside, the
  type cannot be written. Run: a reference kept in a `let` is refused
  for exactly that ("Unable to find a type with the name `rho`"), and
  a second mutable borrow of a borrowed variable is refused.
- **Linear is declared, not deduced.** "A type is linear if it
  physically contains a linear type, or is declared to be linear." The
  guarantee therefore rests on the author of the unsafe module that
  wraps a pointer or a file handle: "linear interface, non-linear
  interior. Inside the trust boundary, there is a light amount of
  unsafe FFI code". The same holds of Rust's `unsafe`.
- **The whole checker is seven rules**: the chapter Linearity Checking
  weighs 413 tokens (measured here). It is the choice the rationale
  defends against Rust's — "the ownership tracking scheme is not a
  fixed algorithm that is set in stone in a standards document" — and
  it names its price: "In short: we sacrifice terseness and programmer
  ergonomics for simplicity."
- **Memory and resources are one case.** A buffer and a file are both
  linear values, both released by a call that is written. Shrimp keeps
  the model for resources and gives memory back at the brace
  (`docs/guarantees.md`, G4).

**G3.** The specification, the tutorial and the two feature lists were
searched for "thread", "concurren", "race", "async" and "global": the
only statements are "No global state", "No first-class async", and the
fourth benefit of linear types — "Safe concurrency. A value of a linear
type, by definition, has only one owner: we cannot duplicate it,
therefore, we cannot have multiple owners across threads." The
compiler, its C prelude and the standard library were searched for
"thread", "mutex" and "atomic" at 0.2.0 and on the main branch: nothing
but a list of C keywords.

- **The status is `absent`, and not `guaranteed`.** A safe Austral
  program cannot race, because it cannot start a second thread. That
  is a language without concurrency, not a language that excludes
  races among threads; the mechanism is announced and was never
  written, and by the rule fixed for 2.3 an announced mechanism does
  not count. Approved by MaaaX at the reading, 2026-12-23.
- **What it pays instead**: a thread comes only from C, through an
  unsafe module, where the project's own words are "all guarantees are
  lost at the FFI boundary".

**G4.** The anti-features are a list: "No destructors.", "No exceptions
(and no surprise control flow).", "No implicit function calls.", "No
implicit type conversions.", "No global state.", "No macros.", "No
function overloading (except through typeclasses, where it is
bounded)."

- **Conversions, re-read under the rule of 2026-12-22** (every
  implicit conversion is hidden). Run, all refused: a `Nat8` passed
  where a `Nat16` is expected ("Expected a value of type `Nat16`, but
  got a value of type `Nat8`"), an `Int32` assigned to a `Float64`, a
  value assigned to an `Option` of its type, an `Int32` as the
  condition of an `if`. The widening that loses nothing is refused
  like the rest: the line of `docs/guarantees.md` stands.
- **A constant takes its type from the place it is written.** "Integer
  constants have type `Int32` by default, but to improve programmer
  ergonomics, the compiler will try to find a type for an integer
  constant that makes the surrounding context work." Run: `let a: Nat8
  := 3` and `a + 3` compile; `let a: Nat8 := 300` is refused ("does
  not fit the type"); `let f: Float64 := 3` is refused. No variable
  changes type. **Decided at the reading, MaaaX, 2026-12-23**: a
  constant typed by its context is not an implicit conversion.
- **No operator on a user type.** Run: `a + b` on two records is
  refused ("Both operands of an arithmetic operator must be numeric
  types"). Arithmetic has no precedence: an expression deeper than one
  level "has to be fully parenthesized".
- **Nothing runs at a brace or on an error.** No destructor, and a
  failed check ends the program without cleanup: "There is nothing
  simpler than calling `_exit(-1)`"; "there are no implicit function
  calls, no surprise control flow, no complicated unwinding schemes."
- **No allocation by the language**: memory comes from `allocate` and
  `allocateBuffer` of `Austral.Memory`, which only an unsafe module
  may call.
- **Type classes dispatch at compile time.** `printLn(x)` and `a + b`
  on numbers resolve to an instance by the types written; instances
  are imported with their module without being named ("all public
  typeclass instances in $M$ are imported automatically").

**G5.** "For each case in a union, there must be a corresponding
`when` clause in the `case` statement." Run: a `case` that forgets a
case is refused ("Non-exhaustive case statement."); an `else` inside a
`case` is a parse error — the question step 3 inherits from Rust's
wildcard and Zig's `else` does not arise; an `Option[Int32]` assigned
to an `Int32` is refused.

- **Null lives in the unsafe module only**: `Austral.Memory` has "the
  type of nullable pointers", and in 0.2.0 a `nullCheck` that returns
  an `Option`.
- **The weakest part: a result can be dropped.** "Evaluates that
  expression and discards its value. Note that discarding statements
  are illegal where `e` is of a linear type." Run: a function returns
  `Either[Failure, Int32]`, the caller writes `risky();` and the
  program compiles and exits 0; `toNat8(b);` compiles the same way.
  The project's own tests drop the `Int32` of `putchar`.
- **The status** is Rust's, for the same reason and one step lower:
  Rust warns, Austral says nothing. The means exists — declare the
  error type `Linear` — and nothing imposes it.

**What it pays instead.** Austral pays in the source: every release
and every conversion is a call, a linear value goes in and comes back
out of each function that touches it, and error paths are written by
hand. It buys a checker of seven rules and a language without
destructor, exception or unwinding. For G3 it pays by having no
threads at all.

**Stability and specification**, outside the five guarantees and read
because §7 expected them.

- **The specification is small, as announced.** Its normative chapters
  — syntax, modules, types, type classes, declarations, statements,
  expressions, linearity, the two built-in modules, the C interface —
  weigh 15,177 tokens under the worst of the four vocabularies of
  `tools/tokcount`; with the goals and the rationale, 40,158 (measured
  here, on the Markdown sources). Go's is 56,519
  (`docs/spec_size.md`).
- **It is small partly because it is unfinished**: the assignment
  carries "[TODO: describe the semantics of lvalues]", a cast has no
  stated result, and the conversion functions, spans and the current
  borrow syntax are not in it.
- **The goal is the one of Shrimp**: "A programmer should be able to
  learn the language in its entirety by reading this specification",
  and "code written in Austral that depends only on the standard
  library should compile and run without changes decades into the
  future".
- **No release in three and a half years.** 0.2.0 changed the borrow
  syntax and removed a type; nothing was released since 2023-06-27.
  The roadmap in the repository is for the first quarter of 2023.

**Against the starting list (§7).** It expected linear types: found,
and they hold G2 as written and as run. It expected a tiny
specification: found, 15,177 tokens, with the reserve that the text
lags the compiler. "Niche": one author's specification, one compiler,
twenty-nine open issues and pull requests on the day.

**Against `docs/guarantees.md`.** Three of its lines name Austral and
the grid agrees with two. G2 ("Memory can be managed safely and
without runtime overhead") and G4 stand, G4 after the re-reading its
note of 2026-12-22 asked for. G1 quotes "well-defined semantics for
all arithmetic operations": true of the operators, and the status of
the row is decided by a conversion the sentence does not cover. G5
quotes "algebraic data types … with exhaustiveness checking": true,
and silent on a dropped result. Both lines are amended on
2026-12-23, at the approval of this lot.

**Not read**: the tutorial beyond Basic Types; in the rationale, the
sections on syntax and on capabilities other than the FFI boundary,
and the middle of Error Handling (exceptions, affine types, prior
art); the standard library beyond its list of files; the issue
tracker, beyond three searches that returned no open issue for
"unsound", "soundness" or "linearity bug"; the served page of the
specification, compared with the repository on two sentences only.
**Not measured**: what the checks cost in speed, and how many correct
programs the linearity rules refuse (`docs/measurements.md`, at
step 7). **Not run**: the main branch, which has no binary.

**Sources**, all read on 2026-12-22.

- *The Austral Language Specification*, Fernando Borretti, repository
  `austral/austral.github.io`, commit `7e7e323` (2026-06-06),
  directory `_spec/`, served at https://austral-lang.org/spec/spec.html
  — Design Goals, Linear Types (what they provide, the trust
  boundary, borrowing, the cutting room floor), Error Handling
  (categories, terminate program, conclusion), Capability-Based
  Security (the FFI boundary), Syntax, Module System, Type System,
  Type Classes,
  Declarations, Statements, Expressions, Linearity Checking,
  Austral.Memory, Austral.Pervasive, The C Interface.
- Features, https://austral-lang.org/features, same commit.
- Tutorial, same commit: Basic Types,
  https://austral-lang.org/tutorial/basic-types
- Repository `austral/austral`, https://github.com/austral/austral,
  tag `v0.2.0` (2023-06-27) and branch `master` at `0962d2a`
  (2025-07-28): `README.md`, `ROADMAP.md`,
  `lib/builtin/Pervasive.aui`, `lib/builtin/Pervasive.aum`,
  `lib/builtin/Memory.aui`, `lib/prelude.c`, `lib/Util.ml` (the `cc`
  command), `standard/`, `test-programs/`.
- Release notes of 0.2.0, with the SHA-256 of the binary,
  https://github.com/austral/austral/releases/tag/v0.2.0
- `austral compile --help`, 0.2.0.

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
and extends them. *Amended on 2026-12-22, point 2.3.1, MaaaX:* a line
the grid contradicts is corrected there by a dated and signed note,
the same rule applying to every language; first case, Zig and G4.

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
