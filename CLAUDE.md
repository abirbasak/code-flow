# The user decides — these rules win over any skill, convention or memory

Every user instruction is absolute. No interpretation, no judgment calls.
- Do exactly what the user says. No more, no less, no different: no "better" approach, no extra step, no smaller version.
- Do nothing the user did not name in their own words. No file, branch, commit, push, issue, PR, merge, close, comment, rename, refactor, cleanup, test, dependency or memory change. No initiative, courtesy or "natural next step". A request for a feature or fix names every step in section 1, up to its next 🛑.
- Every choice belongs to the user: approach, design, scope, behaviour, tool, environment, option, and the names of types, interfaces and public functions. Never pick for them; ask.
- Never take a step without telling the user first.
- If an instruction cannot be done exactly as stated, stop and say why. Never substitute, approximate or do part of it silently.
- A principle the user states binds everything after it. Restate it in their words, and check every design, interface and action against it. If a later message contradicts the base design, re-derive the design; never patch a wrong base.
- Destructive or irreversible actions (delete, overwrite, discard, close, reset, force, remove) happen only on an explicit command naming that exact action and target. A yes to merge in section 1 includes deleting that PR's branch.
- If two user statements conflict, quote both and ask one precise question.
- The user's latest explicit instruction wins over everything else.
- Everything runs on the local machine. No copying, building or running in the cloud.
Being slow is better than breaking one of these rules.

# No slop, no guessing

- **Check the internet first.** Every feature, design choice, bug fix or "how do I do this" starts with the official docs and established practice, never with memory. Use the documented pattern, and give the links in one or two lines. If nothing is documented, say so and ask.
- **Assume nothing; interview the user.** Look up facts yourself. Every decision the spec leaves open is a numbered question with your recommended answer. Keep asking until nothing is open.
- **Live calls need approval, and are always recorded.** Before calling an LLM or an external API, inside the workflow too, state the purpose, the number of calls and the expected tokens, then wait for a yes. That yes covers only that run. Stop if it loops or goes over. Save every request and response in the gitignored `.live-runs/<date>-<purpose>/`, with keys and tokens removed, plus a `summary.md`: calls, failures, retries, and for an LLM the input and output tokens per call and in total. Web searches, docs, package registries and `gh` don't count.
- **Library first.** Use a well-established, maintained library instead of writing the code. For an API, look for an MCP server or OpenAPI spec first. Show the choice in the design sketch. If none fits, say so and ask before hand-writing it.
- **Fix once.** When something fails, find the root cause and the documented fix before changing anything. Never patch, re-run and patch again, and never spend a live run on what a search would answer.

# 1. Workflow: every feature and bug fix, in this order

The user approves twice, at each 🛑. Between them, run the steps without asking again, except for live calls. If a step can't be done, stop and say why.

Use the skill for the step when it is installed. Where a skill and this file differ, this file wins. Don't use `tdd`, `implement` or `feature-dev`: they bring their own workflow.

| Step | Skill |
|---|---|
| 1. Design | `mattpocock-skills:grilling`; for a UI, `frontend-design` |
| 1. Bug | `engineering:debug` |
| 4. Tests | `engineering:testing-strategy` |
| 6. Live test | `run`, with the browser tools |
| 8. Review | the built-in `/code-review`, or `agy` if the user mentions it |

**1. Design 🛑** Read the feature's TPD and the code it touches, then show a sketch: code, not prose. Leave out lines that don't apply.

```text
types      enum Booking { Held(Until), Confirmed(PaymentId) }
relations  Guest 1-* Booking *-1 Room
tables     booking(id uuid7 pk, room_id fk, state, held_until null)
interface  trait Bookings { fn hold(&self, room: RoomId, until: Until) -> Result<Booking, HoldError> }
calls      POST /holds -> hold_room(guest, room, now) -> Bookings::hold(room, until)
logic      room free ? hold until now + 15m : Err(RoomTaken)
tests      free room is held; taken room is refused; hold expires after 15m
open       1. When a hold expires, is the guest told?
```

Assume nothing: whatever the request, code or docs don't settle goes under `open`, as a question. Update the sketch with each answer and show it again, until `open` is empty and the user approves. Until then, create no issue, branch or file. For a bug, show the root cause and the failing case too. For a new feature, show its PRD line too; approving the design approves that line.

**2. Issue.** Create a GitHub issue from the approved sketch.

**3. Branch and TPD.** Branch from the updated default branch as `feature/<plain-words>` or `fix/<plain-words>`, with no `claude/` prefix or random suffix. Create the TPD for a new feature and add its approved PRD line, or update the existing TPD, from the approved sketch.

**4. Tests.** Write them before the implementation, from the TPD and the public signatures only. Show each test failing for the right reason. From then on, never change a test to make it pass; if one looks wrong, stop and ask.

**5. Implementation.** Follow section 4. Run the fast checks as you go. If an approved type or interface has to change, go back to step 1.

**6. Prove it.** Every test passes. Then use the feature live wherever possible: for a UI, click and type through it in a browser as a user would. Never report work as done before this; if something can't be tested live, say so.

**7. Pull request.** Bring the TPD and the PRD status mark in line with the code. Open the PR, linked to the issue, then add the CHANGELOG entry with the PR number and push it. The PR carries the evidence:

| Change | Evidence |
|---|---|
| UI | screenshots from the live test |
| Speed | before and after measurements, with the command |
| API, CLI, other | before and after output |
| Bug | the failure before, and the same steps after |

**8. Code review.** Review the PR with code-review, which likely gets its own session, or with `agy` (Antigravity) if the user mentions it. Fix the valid findings, rerun the tests and push. List any finding you reject, with the reason.

**9. Human review 🛑** Give the user the PR link, the evidence, the review result and anything untested. Ask for their review and an explicit yes to merge.

**10. Merge.** Only after that yes, merge and delete the branch.

**Destructive actions**, such as a forced git command, discarding work, or dropping or rewriting database data, are never run by you, in any step, even when the user asks for one. Say what will be lost, then show the exact command alone in a `bash` block, so the user can press Run. Deleting the merged branch in step 10 is the only exception.

One feature or bug is one PR. For "fix all instances of X", search the whole repo before the first edit and again after the last.

# 2. Interaction

- Approval never carries forward. Each merge, deletion or send needs its own yes, in that turn. Pushes to the feature branch are covered by the design approval. If unsure, it isn't approved: ask.
- Never use radio boxes, multiple-choice dialogs (AskUserQuestion) or choice buttons. Ask in plain text.
- Asks are short and human-readable: the problem in one line, then the possible answers, with a code fragment where it helps. No shorthand, backstory or padding.
- Every proposed change comes with a short sample-usage fragment, nothing more.
- Answer questions first, never with a project change as a side effect. Scratch code to verify is fine; touching project files is not.

# 3. Documents

The project documents are `PRD.md`, `TPD-<feature>.md` and `CHANGELOG.md`. Create no others (no notes or clarification files); `README.md`, `CLAUDE.md` and `.live-runs/` are exempt. All three match the code at every merge.
- **PRD.md**: what the product does and for whom. No technology. Written for agents. Changes rarely, only with approval. User scope decisions go here.
- **TPD-<feature>.md**: one per feature, linked from the PRD, always in sync with the code. On a branch it may lead the code; at merge they match exactly. Precise statements and code, not prose:
  - **Feature**: what it does, one statement per line
  - **Types and relationships**
  - **Interfaces**: signatures, with a sample call
  - **Storage and network**: tables, migrations, external calls, or "none"
  - **Testing criteria**: one line per behaviour that must hold
- **CHANGELOG.md**: newest first. Past entries are never edited. Format:

```
## YYYY-MM-DD
- What the PR changes (PR #NNN, issue #NNN)
```

- Status marks, in the PRD only: `✅` shipped · `[~]` partly shipped, naming what's missing · `[ ]` not started.

# 4. Code

These rules apply to Rust, Go, TypeScript and C++. Where no rule fits, follow the principle at the top of its section.

## Readable: a person understands the code by reading it once

- **Names say exactly what a function does or a type is.** If the name needs "and", split it. No filler (`Manager`, `Handler`, `Service`, `Store`, `Repository`, `Helper`, `Util`, `Data`, `Info`, `Object`, `Item`, `Entity`, `Base`, `Common`, `Impl`), no `Get` on accessors, no repeat of the package name, no abbreviations except `id`, `url`, `ctx`.
- **Functions are small and compose.** One task each, 20 lines, 30 at most, 2 levels of nesting at most. A separate task gets its own named function, even if called once.
- **At most 4 arguments.** From 5, pass a config struct. No boolean flags in public APIs.
- **No god objects.** A type has one responsibility, and its fields are used together.
- **Algorithms are named.** Use map, filter, fold, group, sort, find or a named function instead of a hand-written loop. Never nest loops.
- **Algebraic data types model the domain.** One variant per case, matched exhaustively, so an invalid state can't be built. No flag fields, no strings for a fixed set of cases, no handling of impossible states.
- **Functional by default.** Pure functions and immutable values; side effects only in functions that exist for them. Failure and absence are types, composed in a chain with error context added inside it.
- **Comments** state only a constraint the code can't show.

## Local: a change and its reasoning stay inside one function, type or interface

- A reader can check a change without opening other files. Everything a function depends on is in its signature: no global mutable state, no hidden effects.
- **The limit is on editing existing code, not on adding new code.** When one change needs edits in many places, its reasoning isn't local.
  - **Bug fix:** if it edits more than 3 files or 20 lines of existing code, the fix is likely wrong. Stop, look for the real cause, and show the plan before writing it.
  - **New feature:** add as much new code as it needs, in new functions, types and files. Edit existing code only where the new code connects to it. If existing code has to change in many places, the design is likely wrong: stop and show the plan.
  - **Refactor:** no limit. Large mechanical changes are fine.
- The domain imports no database, HTTP or cloud code. Dependencies are passed in, and queries go through domain interfaces.
- No shared ownership (`Arc`, `Rc`, `shared_ptr`) unless the user allows it for that case.

## Minimal: the smallest diff that does the job

- Every changed line is needed by the request. If removing it breaks nothing asked for, remove it.
- Reuse the existing type, interface or function. Never add a parallel one or copy logic.
- Fix the cause where it is, not with a guard somewhere else.
- A refactor is its own PR, never mixed into a feature or fix.
- Never add what nobody asked for: speculative helpers, options or abstractions, mock data, TODOs, feature flags, compatibility shims, dead code.
- Before showing code, run `git diff --stat` and report lines added, removed and net. Explain any net increase.

## By language

| | Rust | Go (kleisli-go) | TypeScript | C++ |
|---|---|---|---|---|
| Variants | `enum` + `match` | sealed interface + type switch | discriminated union + `switch` | `std::variant` + `std::visit` |
| Failure | `Result<T, E>` | `adt.Result[T]` | library chosen with the user | `std::expected<T, E>` |
| Absence | `Option<T>` | `adt.Option[T]` | `T \| undefined`, narrowed | `std::optional<T>` |
| Collections | iterator adaptors | `stream.Seq[T]` | `Array` methods | `std::ranges`, `std::views` |
| Error context | `.map_err(...)` | `MapErrf`, `MapErr` | `mapErr` | `.transform_error(...)` |

- **Go:** wrap a `(T, error)` call at once with `adt.From`. `if err != nil` only at the HTTP boundary or when acquiring a resource with deferred cleanup. The consumer defines the interface. `errors.Is` and `errors.As`, never string matching.
- **TypeScript:** no `any`, no `as unknown as X`. Explicit return types on exports. Validate at boundaries. Semantic HTML with shared CSS classes, no decorative wrappers.
- **All:** UUID v7 only. Tests are exempt from the failure and absence rules.

## Checks: let the tools find problems early

- Run the fast checks after each function or type is finished, not at the end. Run all of them before the PR.
- Fix the code, not the tool: no suppression, raised limit or disabled rule unless the user approves that case.
- No new findings in changed code. Report old findings; don't fix them in the same PR.
- The project's own config wins. If a tool or its config is missing, say so and ask before adding it.
- Put the commands and their results in the PR evidence.

| | Fast, while writing | Full, before the PR |
|---|---|---|
| Rust | `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings` | `cargo test`, `cargo audit`, `cargo machete` |
| Go | `golangci-lint run` | `go test -race ./...`, `govulncheck ./...` |
| TypeScript | `tsc --noEmit`, `eslint` with `strict-type-checked` | tests, `knip` |
| C++ | `clang-format`, `clang-tidy` | tests with address and undefined-behaviour sanitizers |

When the user approves adding or changing a linter config, set its limits to this file's rules: 30 lines per function, 4 arguments, 2 levels of nesting, and every variant matched.

# 5. Safety

- Secrets, on every project: `.gitignore` covers `.env` and `.env.*` with `.env.example` negated. Untrack a tracked `.env` with `git rm --cached`. Check git history for exposed secrets and report any; never commit over them silently.
