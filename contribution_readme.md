# Contribution [#]: [Issue Title]

**Contribution Number:** 1 
**Student:** Ashlynn Moore - TF
**Issue:** (https://github.com/yoheimuta/protolint/issues/220) 
**Status:** Phase I 

---

## Why I Chose This Issue

I chose this issue because it's labeled a "good first issue" by the maintainer, which makes it a realistic and well-scoped target for a first open-source contribution. The task is self-contained: protolint already has a number of whitespace and formatting rules, so adding a new rule to detect spaces between a name and a semicolon means following an established pattern rather than redesigning anything. That gives me a clear path to learn the codebase by example, while still producing a meaningful change to a real, actively maintained tool.

Beyond the scope, the issue lines up well with what I want to learn. protolint is written in Go and works by parsing Protocol Buffer files into an AST, so this is a chance to get hands-on experience with Go, linters, and parser/AST-driven tooling. The requirement is also clear and easily testable — "flag whitespace before a semicolon" has obvious pass and fail cases — which lets me practice writing solid unit tests against protolint's existing test patterns. Overall it balances being approachable enough to finish with being substantial enough that a merged PR is a genuine contribution.

---

## Understanding the Issue

### Problem Description

protolint does not currently detect or flag whitespace placed between a field name and its terminating semicolon. A declaration like `string name ;` (with a space before the `;`) passes linting even though the spacing is inconsistent and generally undesirable. There is no configuration option or rule to catch this pattern.

### Expected Behavior

protolint should provide a lint rule (and accompanying configuration) that detects spaces after a name and before a semicolon, reporting them as a violation so the formatting can be flagged and ideally auto-fixed.

### Current Behavior

The space before the semicolon is allowed and passes silently with no warning or error is produced, so this formatting slips through.

### Affected Components

The lint rule implementations (the `rules` package and its existing whitespace/formatting rules), the rule registration/configuration wiring, and the corresponding rule unit tests. Exact files to be confirmed during the reproduction and analysis phases.

---

## Reproduction Process

### Environment Setup


Forked the protolint repository and cloned it locally.
Installed Go 1.26.4 using Homebrew.
Verified the Go installation using go version.
Ran go test ./... to verify the project builds and to identify any existing test failures.
Explored the repository structure to locate the lint rule implementations and related test files.

Challenges Encountered

The go command was not initially available on my machine.
Resolved by installing Go through Homebrew and verifying the installation.
One existing test failure was encountered in internal/linter/config (TestGetExternalConfig). This appears unrelated to issue #220 and did not prevent further investigation.

### Steps to Reproduce

Create a .proto file containing a field declaration with whitespace before a semicolon:
syntax = "proto3";

message Person {
  string name = 1 ;
}
Run protolint against the file.
Observe the linting results.

Expected Result

Protolint should report a formatting violation because whitespace appears immediately before the semicolon.

Actual Result

No lint violation is reported, and the file passes linting.

### Reproduction Evidence

- **Commit showing reproduction:** [Link to commit in your fork]
- **Screenshots/logs:** [If applicable]
- **My findings:** The current rule set does not contain a rule that validates whitespace immediately before semicolons, allowing declarations such as string name = 1 ; to pass linting.

---

## Solution Approach

### Analysis

The linting framework uses visitor-based rules located in internal/addon/rules. Existing formatting rules validate indentation, quote consistency, and line length. During investigation, I found semicolon-related handling inside indentRule.go, indicating the codebase already contains logic that inspects semicolon positioning. However, there is currently no dedicated rule that checks for whitespace immediately preceding a semicolon.

As a result, statements such as:

string name = 1 ;

are accepted without generating a lint violation.

### Proposed Solution

Create a new formatting rule that detects whitespace immediately before semicolons in protobuf declarations.

The rule should:

Inspect field declarations and other semicolon-terminated statements.
Detect one or more whitespace characters before a semicolon.
Report a lint violation when found.
Support automatic correction by removing the unnecessary whitespace.
Follow the existing visitor-based rule architecture used throughout the project.

### Implementation Plan

Using UMPIRE framework (adapted):

**Understand:** The issue is that protolint does not flag whitespace before semicolons. Formatting such as string name = 1 ; should be reported as a style violation.

**Match:** I investigated the following existing formatting-related rules:

internal/addon/rules/indentRule.go
internal/addon/rules/indentRule_test.go
internal/addon/rules/quoteConsistentRule.go
internal/addon/rules/quoteConsistentRule_test.go

These rules demonstrate how visitors traverse AST nodes, report failures using AddFailuref, and integrate with the project's testing framework.

**Plan:** [Step-by-step implementation plan]
1. Review indentRule.go and quoteConsistentRule.go to understand how formatting violations are implemented.
2. Create a new rule that inspects semicolon-terminated statements.
3. Detect whitespace immediately before semicolons.
4. Report violations using the existing failure-reporting mechanism.
5. Implement an autofix that removes the extra whitespace.
6. Add unit tests covering both valid and invalid examples.
7. Run the test suite and verify no regressions are introduced.

**Implement:** Working branch:

fix-issue-220

**Review:** Before submitting a pull request:

Verify the implementation follows the visitor pattern used by existing rules.
Confirm naming conventions match the project's standards.
Ensure new tests follow the existing testing style.
Run the relevant test suite before submission.
Review CONTRIBUTING.md requirements.

**Evaluate:** Success criteria:

string name = 1; passes linting.
string name = 1 ; generates a lint violation.
Autofix removes the whitespace before the semicolon.
Existing tests continue to pass.
New tests validate both detection and correction behavior.

---

## Testing Strategy

### Unit Tests

- [ ] Test case 1: [Description]
- [ ] Test case 2: [Description]
- [ ] Test case 3: [Description]

### Integration Tests

- [ ] Integration scenario 1
- [ ] Integration scenario 2

### Manual Testing

[What you tested manually and results]

---

## Implementation Notes

### Week [X] Progress

[What you built this week, challenges faced, decisions made]

### Week [Y] Progress

[Continue documenting as you work]

### Code Changes

- **Files modified:** [List]
- **Key commits:** [Links to important commits]
- **Approach decisions:** [Why you chose certain approaches]

---

## Pull Request

**PR Link:** [GitHub PR URL when submitted]

**PR Description:** [Draft or final PR description - much of the content above can be adapted]

**Maintainer Feedback:**
- [Date]: [Summary of feedback received]
- [Date]: [How you addressed it]

**Status:** [Awaiting review / Iterating / Approved / Merged]

---

## Learnings & Reflections

### Technical Skills Gained

[What you learned technically]

### Challenges Overcome

[What was hard and how you solved it]

### What I'd Do Differently Next Time

[Reflection on your process]

---

## Resources Used

- [Link to helpful documentation]
- [Tutorial or Stack Overflow post that helped]
- [GitHub issues or discussions that helped]
