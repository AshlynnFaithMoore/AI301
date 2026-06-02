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

[Notes on setting up your local development environment - challenges you faced, how you solved them]

### Steps to Reproduce

1. [Step 1]
2. [Step 2]
3. [Observed result]

### Reproduction Evidence

- **Commit showing reproduction:** [Link to commit in your fork]
- **Screenshots/logs:** [If applicable]
- **My findings:** [What you discovered during reproduction]

---

## Solution Approach

### Analysis

[Your analysis of the root cause - what's causing the issue?]

### Proposed Solution

[High-level description of your fix approach]

### Implementation Plan

Using UMPIRE framework (adapted):

**Understand:** [Restate the problem]

**Match:** [What similar patterns/solutions exist in the codebase?]

**Plan:** [Step-by-step implementation plan]
1. [Modify file X to do Y]
2. [Add function Z]
3. [Update tests]

**Implement:** [Link to your branch/commits as you work]

**Review:** [Self-review checklist - does it follow the project's contribution guidelines?]

**Evaluate:** [How will you verify it works?]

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
