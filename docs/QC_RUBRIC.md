# QC rubric — Touchward (post-change checklist)

Scorecard to fill in after a change is written and before it is pushed or a PR is opened. Self-contained: this repo is public. The reviewer should not be the author (another person, or a fresh session reading the real diff and running the commands).

Run everything from the repo root. Nothing here installs software, signs anything, touches the system's input devices or needs a touchscreen attached, except the hardware row H5, which is manual.

## How to score
- Each row is PASS / FAIL / N/A. N/A needs a one-line reason, otherwise it counts as FAIL.
- **BLOCK** rows: one FAIL means do not push. No trade-offs.
- **SCORE** rows: 0 = clear fail, 1 = partial (say what is missing), 2 = pass. N/A rows drop out of the total.
- **Overall pass** = every BLOCK row passes AND score is at least 70 % of the maximum (8 SCORE rows, 16 points, so at least 12).
- Evidence is the output line of a command run during this review, not memory of an earlier run.
- A failing row is fixed in the change itself. Never edit this rubric, a test or a tolerance to get a pass. The rubric may only be tightened; loosening needs the maintainer's explicit approval.

## Rubric
| ID | Check (command or diff reading) | Pass when | Type |
|---|---|---|---|
| A1 | Read the diff against the request | every part of the request has a change; no behaviour changed beyond it | BLOCK |
| A2 | Read the diff for options and code paths "just in case" | nothing without a current use | SCORE |
| A3 | `git grep -n "<new symbol>"` | every new type or function has a caller or a test | BLOCK |
| B1 | `swift build` (and `swift build -c release` before a release) | exit 0, no new warnings (debug build: `Build complete!` on 09/12; release: 13.5 s) | BLOCK |
| B2 | `swift test --filter <TestCase>` for the touched area | 0 failures, with a new test for each new rule: one case that triggers it and one that does not | BLOCK |
| B3 | `swift test` | all green: 96 tests, 0 failures on 09/12 (about 1 s); the count does not go down and nothing is disabled | BLOCK |
| B4 | N/A unless a real run is possible: see H5 | pure-logic changes are covered by B3 | BLOCK when `Sources/touchward` changed |
| C1 | `git grep` the new names or pasted blocks | no second copy of existing logic | SCORE |
| C2 | Read the diff for literals (thresholds, timings, sizes, device ids) | thresholds are named constants in `TouchwardCore`, not inline magic numbers | SCORE |
| C3 | `wc -l` on changed files | new file at most 800 lines, new function at most about 80; an oversized file may only shrink | SCORE |
| C4 | `git grep -n "<removed name>"` | no orphan references, no commented-out code | SCORE |
| C5 | Read the diff for `try?`, ignored return values (IOKit / CGEvent status codes) | every ignored result says why; a failed call to seize or release a device is handled, not dropped | BLOCK |
| D1 | run a secret scan (any scanner) and read the diff | 0 findings; no signing identity, certificate, keychain export, token or `.env` file committed | BLOCK |
| D2 | Read the diff for new network use | none: the app has no network code | BLOCK |
| D3 | Read the diff of `scripts/` | device names, paths and user input are quoted in shell; scripts do not run with `sudo` unless the README already says so | BLOCK |
| D4 | `git diff origin/main -- scripts Resources` (entitlements, plist, usage strings) | no new permission or entitlement without a reason in the commit and the README | BLOCK |
| E1 | `swift test` plus the README feature list | gestures, mapping and keyboard behaviour listed in the README still work as documented | BLOCK |
| E3 | run the changed install or build script twice | second run changes nothing, duplicates nothing | SCORE |
| G1 | README.md and README.vi.md | user-facing changes are in both files, with matching content | BLOCK |
| G2 | `git log -1 --format=%B` | subject `type(scope): what and why` | SCORE |
| G3 | the filled scorecard is pasted in the PR description | every row has evidence | SCORE |

Rows not listed (E2, E4, E5, F1) are N/A: no stored data, no remote provider, no background services started by tests.

### H — specific to this repo
| ID | Check | Pass when | Type |
|---|---|---|---|
| H1 | `grep -rn "^import" Sources/TouchwardCore` | the core imports only `Foundation` and `CoreGraphics` (7 and 3 imports on 09/12): no IOKit, no AppKit | BLOCK |
| H2 | `git grep -nE "vendorID|productID|0x[0-9a-fA-F]{4}" -- Sources` | no hardcoded device identifiers: behaviour comes from what the device reports | BLOCK |
| H3 | Read the diff of `Sources/touchward` | touch behaviour stays off until the panel is connected and on; on exit or crash paths the app releases any device it seized and never leaves an input device grabbed | BLOCK |
| H4 | `git diff origin/main -- Package.swift` | still no third-party dependency; platform and tools version unchanged unless the change is about that | BLOCK |
| H5 | change touches `Sources/touchward` (IOKit, event synthesis, panel) | the author states which real hardware it was run on and what was observed; a reviewer cannot give PASS from reading alone. Hardware claims (tested panels, controllers) in the README come from a real run | BLOCK when that folder changed |
| H6 | `npm/release.json` and `npm/package.json` | version, download URL and sha256 are changed together and only when a release is made, never by hand without a built disk image | BLOCK when either file changed |
| H7 | `git rev-parse --abbrev-ref HEAD` | change goes through a pull request from a branch, not straight to `main` | BLOCK |

## Known baseline, measured 09/12/2026
- Toolchain on the measuring machine: Swift 6.0.3, macOS arm64. `swift build` and `swift build -c release` exit 0; `swift test` ran 96 tests, 0 failures, in 9 test files.
- Secret scan: 0 findings.
- No SwiftLint or SwiftFormat is installed or configured, and there is no CI workflow: style and C3/C4 are checked by hand.
- Not run: the app itself, the install, signing and disk-image scripts, anything needing a touchscreen (H5 stays a manual row).

## Scorecard template
```
QC touchward @ <short sha> · reviewer: <name> (not the author) · <date>
| ID | Result (PASS/FAIL/N-A, points) | Evidence (command -> output line) |
| B3 | PASS | swift test -> Executed 96 tests, with 0 failures |
Total: BLOCK <passed>/<total> · SCORE <x>/16 (need 12) -> PASS / FAIL
```
