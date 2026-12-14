# Pull Requests Reviewed (`PULL_REQUESTS.md`)

All three pull requests below are real, public GitHub pull requests inspected directly via GitHub's API and raw source files on `2026-12-14` (`state: open` at inspection time).

| PR | Repository | PR link | Main changes |
|---|---|---|---|
| PR 1 (`#15919`): `fix(ciphers): strip spaces before length check in enigma_machine2._plugboard` | `TheAlgorithms/Python` | https://github.com/TheAlgorithms/Python/pull/15919 | Moves and fixes `pbstring = pbstring.replace(" ", "")` before the even-length check in `ciphers/enigma_machine2.py` (`+3/-2` lines) and adds a doctest for spaced input `'PO LA ND'`. |
| PR 2 (`#15921`): `Fix continued_fraction for large integers` | `TheAlgorithms/Python` | https://github.com/TheAlgorithms/Python/pull/15921 | Replaces `floor(numerator / denominator)` with arbitrary-precision integer floor division `numerator // denominator` and removes unused `from math import floor` in `maths/continued_fraction.py` (`+1/-2` lines). |
| PR 3 (`#5918`): `automatic options as separate route` | `pallets/flask` | https://github.com/pallets/flask/pull/5918 | Moves automatic `OPTIONS` handling into a separate `_automatic_options` route in `src/flask/app.py` and `src/flask/sansio/app.py`, updates `flask routes` in `src/flask/cli.py`, and adjusts `tests/test_basic.py` and `tests/test_cli.py`. |

---

## Pull Request Purpose Summary

1. **PR 1 (`TheAlgorithms/Python#15919`):** Fixes a bug where `pbstring.replace(" ", "")` in `_plugboard()` forgot to reassign the string and ran after the even-length check, causing valid spaced pairs like `"PO LA ND"` or `"PO LA"` to fail.
2. **PR 2 (`TheAlgorithms/Python#15921`):** Prevents floating-point precision loss and `OverflowError` on large `Fraction` numerators/denominators by avoiding `/` (float division) inside `continued_fraction()`.
3. **PR 3 (`pallets/flask#5918`):** Simplifies request dispatch by registering automatic `OPTIONS` as its own URL rule instead of checking `provide_automatic_options` on every request in `dispatch_request()`.
