# contributing

contributions that make this system denser are welcome. here's how.

## what we're looking for

- **real-world examples.** you used Recursive Drift (or parts of it) and have a concrete result. share what worked and what didn't.
- **methodology refinements.** you ran the loop enough times to spot a pattern the docs don't cover.
- **template improvements.** better CLAUDE.md rules, sharper anti-slop patterns, new voice templates.
- **NioBot variations.** you built your own NioBot with a different architecture, evolution system, or feedback loop.
- **bug fixes.** typos, broken links, diagram rendering issues.

## what we're not looking for

- theoretical frameworks without implementation. show the code or the output.
- "what if we added support for [tool X]." the methodology is tool-agnostic at the execution layer. if you made it work with a different tool, submit the example instead of the request.
- AI-generated PRs that haven't been run through the anti-slop system. practice what this repo preaches.

## how to submit

### examples

use the [example submission](https://github.com/shawntenam/recursive-drift/issues/new?template=example-submission.md) issue template. include:

1. what you built
2. which parts of the system you used (methodology only? templates? full NioBot?)
3. what worked
4. what didn't
5. specific output or results

if your example is substantial, submit a PR adding a directory under `examples/` with a README and your configuration files.

### methodology or template changes

1. fork the repo
2. create a branch (`git checkout -b your-change`)
3. make your changes
4. run your changes through the anti-slop system if they include any prose
5. submit a PR with a clear description of what changed and why

### voice and anti-slop

the anti-slop system is opinionated by design. if you want to add or modify a pattern:

1. show 3+ real examples of the pattern in the wild
2. explain why it flags as AI-generated
3. explain when it's a false positive (context-dependent cases)
4. include severity recommendation (critical / high / medium / low)

## style guide

this repo applies its own voice rules to itself.

- no em-dashes. use periods, commas, or ellipses.
- no authority signaling ("the uncomfortable truth is...", "let me be clear...")
- no narrator setups ("here's the thing about...")
- lowercase first word of sentences (except I and proper nouns)
- substance first. show don't tell. specific examples over general claims.
- if it wouldn't pass the anti-slop check, rewrite it.

## code of conduct

be direct, be specific, be substantive. skip the ceremony. if you disagree with something, explain why with evidence. push back is welcome. hostility is not.

## license

by contributing, you agree that your contributions will be licensed under the MIT License.
