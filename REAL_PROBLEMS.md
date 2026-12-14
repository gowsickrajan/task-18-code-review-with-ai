# Confirmed Real Problems (`REAL_PROBLEMS.md`)

All findings below were verified directly against the actual GitHub pull request diffs and surrounding source files. **No open-source repositories were modified; fixes are documented here only.**

---

## Problem 1 (PR 3): `flask routes` Mutates `rule.methods` In-Place

- **PR link:** https://github.com/pallets/flask/pull/5918
- **File and location:** `src/flask/cli.py`, `routes_command()`, lines 1078–1081 (head commit `a82e942`)
- **Problem description:** `methods = rule.methods or set()` assigns a reference to the existing `rule.methods` set, and `methods.add("OPTIONS")` mutates `rule.methods` directly when `provide_automatic_options` is truthy.
- **Why it is a real problem:** Inspection commands (`flask routes`) should be read-only. Mutating `rule.methods` in memory silently puts `"OPTIONS"` back onto the primary `Rule` object, contradicting PR #5918's own design of keeping automatic `OPTIONS` isolated on `_automatic_options`.
- **Evidence:**
  ```python
  methods = rule.methods or set()

  if getattr(rule, "provide_automatic_options", False):
      methods.add("OPTIONS")
  ```
- **Recommended fix:** Copy the set before adding `"OPTIONS"`:
  ```python
  methods = set(rule.methods or ())
  if getattr(rule, "provide_automatic_options", False):
      methods.add("OPTIONS")
  ```
- **Verification status:** Verified by reading `src/flask/cli.py` lines 1074–1084 in PR head `a82e942`.

---

## Problem 2 (PR 3): Broad `except Exception: pass` in `add_url_rule()`

- **PR link:** https://github.com/pallets/flask/pull/5918
- **File and location:** `src/flask/sansio/app.py`, `add_url_rule()`, lines 660–671 (head commit `a82e942`)
- **Problem description:** Registering the `_automatic_options` rule is wrapped in a bare `except Exception: pass`.
- **Why it is a real problem:** Even though the PR intends only to ignore duplicate `_automatic_options` routes when multiple routes share a URL, catching every `Exception` silently suppresses unrelated bugs (such as invalid rule options raising `TypeError` or `ValueError`), making failures invisible to developers.
- **Evidence:**
  ```python
  if provide_automatic_options:
      try:
          self.url_map.add(
              self.url_rule_class(
                  rule,
                  methods={"OPTIONS"},
                  endpoint="_automatic_options",
                  **options,
              )
          )
      except Exception:
          pass
  ```
- **Recommended fix:** Catch only the specific duplicate-rule exception (or check whether an identical `_automatic_options` rule already exists before adding) instead of using `except Exception: pass`.
- **Verification status:** Verified by reading `src/flask/sansio/app.py` lines 660–671 and the PR description.

---

## Problem 3 (PR 3): Missing Tests for Non-Mutation and Duplicate `_automatic_options` Handling

- **PR link:** https://github.com/pallets/flask/pull/5918
- **File and location:** `tests/test_cli.py` (lines 482–497) and `tests/test_basic.py` (lines 56–60)
- **Problem description:** The added tests do not check whether `rule.methods` stays unmodified after invoking `flask routes`, and do not exercise two view functions sharing the same URL path to test the duplicate-rule path.
- **Why it is a real problem:** Because that test was missing, Problem 1 (`methods.add("OPTIONS")` mutating `rule.methods`) passed existing CLI output assertions unnoticed.
- **Evidence:** `tests/test_cli.py` only asserts output strings and endpoint ordering (`if r.endpoint != "_automatic_options"`).
- **Recommended fix:** Add a test asserting `"OPTIONS" not in rule.methods` after calling `invoke(["routes", "--all-methods"])`, plus a test registering `@app.get("/item")` and `@app.post("/item")` on the same URL.
- **Verification status:** Verified in PR diff (`tests/test_basic.py` and `tests/test_cli.py`).

---

## Problem 4 (PR 2): Missing Regression Test for Large Integers

- **PR link:** https://github.com/TheAlgorithms/Python/pull/15921
- **File and location:** `maths/continued_fraction.py`, doctests lines 21–37 (head commit `62cb5b7`)
- **Problem description:** The PR title and code fix specifically address large integers in `continued_fraction()`, yet no large-integer test case was added.
- **Why it is a real problem:** Without a regression test using integers above `2**53` or `10**308`, CI will not catch anyone accidentally reverting `//` back to `/` + `floor()`.
- **Evidence:** Complete PR diff only deletes `from math import floor` (line 8) and edits line 41 (`integer_part = numerator // denominator`), with zero test changes.
- **Recommended fix:** Add a doctest such as:
  ```python
  >>> continued_fraction(Fraction(10**400, 3))
  [333... , 3]  # or e.g. Fraction(10**30 + 1, 10**30) -> [1, 1000000000000000000000000000000]
  ```
- **Verification status:** Verified by inspecting full `maths/continued_fraction.py` (lines 1–56).

---

## Problem 5 (PR 2): Pre-existing Missing `Fraction` Type Validation

- **PR link:** https://github.com/TheAlgorithms/Python/pull/15921
- **File and location:** `maths/continued_fraction.py`, `continued_fraction()`, lines 10 and 38
- **Problem description:** The function calls `num.as_integer_ratio()` directly without verifying `isinstance(num, Fraction)`.
- **Why it is a real problem:** Passing a Python `float` like `0.1` succeeds silently (because `float` also has `.as_integer_ratio()`) and returns `[0, 9, 1, ...]` for binary `3602879701896397 / 36028797018963968`, contradicting the docstring's accuracy warning; passing `"0.75"` raises `AttributeError`.
- **Evidence:** Line 38: `numerator, denominator = num.as_integer_ratio()`.
- **Recommended fix:** Add an explicit check (or convert carefully) if strict `Fraction` input is required:
  ```python
  if not isinstance(num, Fraction):
      raise TypeError("num must be a fractions.Fraction instance")
  ```
- **Verification status:** Verified by reading `maths/continued_fraction.py` lines 10–38.

---

## Problem 6 (PR 1): Missing Odd-Length Spaced Doctest & Broad `Exception`

- **PR link:** https://github.com/TheAlgorithms/Python/pull/15919
- **File and location:** `ciphers/enigma_machine2.py`, `_plugboard()`, lines 122–155 (head commit `cf60800`)
- **Problem description:**
  1. PR #15919 adds `'PO LA ND'` (valid spaced input) but does not test odd-length spaced input like `'PO LA N'`, which is directly related to moving `replace(" ", "")` before `len(pbstring) % 2 != 0`.
  2. Lines 142, 151, and 154 raise generic `Exception(msg)` instead of `ValueError(msg)` (pre-existing pattern).
- **Why it is a real problem:** Missing the negative spaced boundary test leaves the moved length check unverified in doctests, and raising generic `Exception` forces callers to catch `Exception` broadly.
- **Evidence:** Lines 139–142:
  ```python
  pbstring = pbstring.replace(" ", "")
  if len(pbstring) % 2 != 0:
      msg = f"Odd number of symbols ({len(pbstring)})"
      raise Exception(msg)
  ```
- **Recommended fix:** Add an odd-length spaced doctest (`_plugboard('PO LA N')`) and, if backward-compatible with callers/tests, replace `Exception` with `ValueError`.
- **Verification status:** Verified by reading `ciphers/enigma_machine2.py` lines 114–165.
