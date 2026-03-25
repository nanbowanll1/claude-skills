# Test Report Template

Use this template to generate the final test report after all test cases have been executed and all failures resolved.

---

# Test Report: {Feature/Module Name}

**Date:** {YYYY-MM-DD}
**Tester:** Claude Code
**Version/Branch:** {branch name}
**Base URL:** {tested URL or file path}

---

## Summary

| Metric | Value |
|--------|-------|
| Total Test Cases | {N} |
| Passed | {N} |
| Failed | {N} |
| Skipped | {N} |
| Pass Rate | {%} |
| Total Duration | {Xs} |

**Overall Status:** PASS / FAIL

---

## Test Environment

- **Browser:** Chromium (headless)
- **OS:** {OS}
- **Server Command:** {e.g., `npm run dev`}
- **Port:** {port}

---

## Test Cases

### TC-{ID}: {Test Case Name}

| | |
|-|-|
| **Status** | PASS / FAIL |
| **Category** | {Functional / UI / Edge Case / Regression} |
| **Description** | {What this test verifies} |
| **Steps** | 1. {step} 2. {step} |
| **Expected** | {expected behavior} |
| **Actual** | {actual result} |
| **Screenshot** | `{path/to/screenshot.png}` (if applicable) |

*(Repeat for each test case)*

---

## Defects Found and Fixed

| ID | Description | Severity | Status | Fix Summary |
|----|-------------|----------|--------|-------------|
| BUG-{N} | {description} | High/Medium/Low | Fixed | {what was changed} |

---

## Regression Results

After all fixes were applied, all previously-passing tests were re-run:

- All {N} previously-passing tests: **PASS**
- All {N} fixed tests: **PASS**

---

## Conclusion

{1-2 sentence summary of the feature's quality and readiness.}

---

## Attachments

- Screenshots: `{path/}`
- Test scripts: `{path/}`
