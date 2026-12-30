# Contributing

Thank you for looking. This page says how to get a change in.

## Pick something

- Issues that are open and unassigned are free. Comment to claim one, and wait until you are assigned
  before you start, so that two people do not do the same work.
- If you hear nothing within 48 hours, ask again in the issue.
- For something new, start in Discussions. Report a bug or ask a question in [Q&A](https://github.com/standing-order-labs/strayauth/discussions/categories/q-a),
  and suggest an idea in [Ideas](https://github.com/standing-order-labs/strayauth/discussions/categories/ideas).
  Only collaborators can create issues. The maintainer turns accepted reports and ideas into issues and
  credits the person who brought them. A small repair needs no issue.
- An issue that stays quiet for 10 days after it was assigned may go to someone else. Tell us if you
  need longer. That is fine.

## Make the change

1. Fork the repository and create a branch.
2. Set up as [Development](docs/development.md) describes.
3. Write the test first when you repair something. It should fail before your change.
4. Update the page in `docs/` that describes what you changed, and add a line to
   [CHANGELOG.md](CHANGELOG.md) if users will notice.
5. Run the checks listed in [Development](docs/development.md#checks).
6. Open a pull request. If it finishes an issue, its description must include
   `Closes #<issue number>`.

### Where does my change go?

| I want to | Edit | Test | Docs page |
| --- | --- | --- | --- |
| Change how entries are found or replayed | `crates/strayauth/src/probe.rs` | `crates/strayauth/tests/replay.rs` | `docs/architecture.md` |
| Change what counts as tied or stray | `crates/strayauth/src/entry.rs` | tests in the same file | `docs/concepts.md` |
| Change the printed report or an assertion | `crates/strayauth/src/report.rs` | `crates/strayauth/tests/display.rs`, `crates/strayauth/tests/assertions.rs` | `docs/reference/library.md` |
| Add an option to the command line | `crates/strayauth-cli/src/main.rs` | `crates/strayauth-cli/tests/cli.rs` | `docs/reference/cli.md` |
| Change what `replay` reads from a network | `crates/strayauth-cli/src/replay.rs`, `crates/strayauth-cli/src/rpc.rs` | tests in the same files | `docs/guides/checking-transactions.md` |
| Change the JSON or Markdown report | `crates/strayauth-cli/src/json.rs`, `crates/strayauth-cli/src/markdown.rs` | tests in the same files | `docs/reference/json.md` |
| Add an example contract | a crate in `contracts/`, `scripts/build-wasm.sh` | `crates/strayauth/tests/specimens.rs` | `docs/specimens.md` |

A change to something in [Guarantees](docs/guarantees.md) updates that page too.

### Before you open the pull request

- [ ] A test fails without your change.
- [ ] Nothing unknown is printed as clean.
- [ ] The docs page is updated, and the changelog if users will notice.
- [ ] The description says `Closes #<issue number>` and which commands you ran.

### What happens next

If this is your first pull request here, the maintainer starts the checks by hand. After that they run on every
push, on Linux and Windows. You get a first answer within 24 to 48 hours. Review comments are answered with new
commits on the same branch. When the required checks pass and the review is done, the maintainer merges it, and it
is in the next release.

### Style

Keep one pull request to one topic. Commit messages start with a type, such as `fix(lib): ...` or
`docs: ...`, and say why in the body when the reason is not obvious.

## How we use branches

- **`main` is the only permanent branch.** Every change reaches it through a pull request, and a pull
  request is merged only when its required checks pass.
- **Work on a short-lived branch** in your fork, with a name like `fix/short-topic` or
  `feat/short-topic`. Open the pull request against `main`. There is no `dev` branch.
- **Released versions are tags**, such as `v0.1.1`. They are never moved or deleted. `main` can hold
  changes that are not released yet, so use a tag if you need a fixed version.
- **A release branch is made only when it is needed.** If an older version needs a repair while `main`
  already has changes for the next one, the maintainer creates a branch such as `release/0.1` from the last
  tag of that version. The same repair goes into `main` too.

## What gets accepted

A change is merged when CI is green, a maintainer has understood it, and these hold:

- A result that is not known to be clean is never printed as clean.
- The command line still cannot sign with a real key or submit anything.
- New behaviour has a test that fails without it. Tests are not removed or loosened to get to green.
- `unwrap` and `panic!` stay out of code that handles outside input. Tests and assertions may use them.
- Text is in plain words and claims nothing that was not run.

## How we use AI

- **The maintainer works with Claude Code** on code, docs, reviews and replies. Since 30 December 2026,
  commits it helped to write carry a `Co-Authored-By: Claude` line. The maintainer is responsible for what
  is merged.
- **You may use AI tools too.** You are the author of what you submit: run it, and be ready to explain every
  line in review.
- **The same rules apply to every change**, whoever or whatever wrote it: a pull request, tests, and passing
  checks.

## Security

Do not post in public, in an issue or in Discussions, about a wrong clean result that could hide a fault
in a live contract, or about a fault in somebody's deployed contract. See [SECURITY.md](SECURITY.md).

By contributing you agree that your work is licensed under [Apache-2.0](LICENSE) and that you follow
the [code of conduct](CODE_OF_CONDUCT.md).
