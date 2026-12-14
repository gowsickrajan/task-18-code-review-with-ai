# Lessons Learned (`LESSONS_LEARNED.md`)

> [!NOTE]
> Sections covering classmate feedback reflect its current **Pending classmate review** status and will be completed once classmate review comments are received.

---

## 1. What AI Found Well

- **Quick pattern recognition in diffs:** AI immediately spotted the broad `except Exception: pass` block in Flask PR `#5918`, the uncopied `methods = rule.methods or set()` mutation in `src/flask/cli.py`, and the bare `Exception` raises in `TheAlgorithms/Python#15919`.
- **Structured checklists:** Asking AI to check logic, edge cases, exception types, and missing tests ensured every file in a PR (not only the headline function) got examined.

---

## 2. What AI Missed

- **Cross-type Python quirks outside the diff lines (`PR 2`):** When reviewing only the 2-line patch in `maths/continued_fraction.py`, initial AI focus centered on `//` vs `floor(/)` and missed checking that `float` and `int` *also* have `.as_integer_ratio()`, which silently bypasses the `Fraction` accuracy intent if a `float` is passed.
- **Test-to-bug traceability (`PR 3`):** Manual review specifically noticed that `tests/test_cli.py` checked printed text rather than checking whether `rule.methods` was mutated in memory.

---

## 3. What Manual Review Found

- Reading surrounding lines (not just the `git diff` hunk) revealed why existing behavior mattered:
  - Checking lines 133–164 of `ciphers/enigma_machine2.py` showed `if pbstring == "": return {}` already existed before PR `#15919`, preventing a false-positive bug report about `"   " -> {}`.
  - Reading line 35 of `maths/continued_fraction.py` (`Fraction("-2.25") -> [-3, 1, 3]`) proved that Python's floor division `//` is mathematically required for negative fractions.
  - Reading `src/flask/cli.py` and `tests/test_cli.py` together exposed how an untested inspection command can mutate live routing state.

---

## 4. Why Classmate Feedback Is Useful

- **Status:** Currently **Pending classmate review** in [`CLASSMATE_REVIEW.md`](CLASSMATE_REVIEW.md).
- **Expected value once added:** A third human reviewer brings independent mental models, different Python/framework experience, and fresh eyes that can catch blind spots shared by both me and the AI assistant (for example, domain assumptions or readability issues for newcomers).

---

## 5. Why AI Comments Need Verification

1. **False positives happen easily without full context:** Without checking existing doctests (`Fraction("-2.25")`) or default parameters (`plugb: str = ""`), AI can flag correct behavior as a bug.
2. **Diff-only blindness:** AI tools often miss how a change interacts with callers, shared mutable objects (`rule.methods`), or missing regression tests unless explicitly given surrounding code.
3. **Human accountability:** As the reviewer submitting feedback to maintainers (or merging team code), a developer must verify every line number, snippet, and claim against the actual source code before posting or acting on it.

---

## 6. What I Learned About Code Review

- Always inspect **both the diff and the surrounding file context**, including the **tests**.
- Verify **test coverage matches the PR's claim** (e.g., a "large integers" PR must actually test large integers!).
- Look out for **mutable aliasing** (`methods = rule.methods or set()`) and **overly broad exception swallowing** (`except Exception: pass`).
- Separate **confirmed real bugs**, **missing tests**, **maintainability suggestions**, and **false positives** so reviews stay clear, respectful, and actionable.
