---
name: fix-sonar
description: Fix the issues and failed quality gate conditions SonarQube reported for a change, without suppressing a rule. Use when a task or a rework note lists SonarQube findings, or says a SonarQube quality gate is red.
---

# Fix SonarQube findings

The goal is code the rules accept, not a gate that happens to be green. Your task gives the findings and says how to
report what you did; this skill says how to fix them.

## 1. Read every finding first

- Start from the findings you were given. SonarQube itself is usually out of reach, and a failed check says only that
  the gate failed, not what to change.
- A finding names a file, a line, a message and a rule key. When that is not enough to fix it, read the rule from the
  message and the code it points at.
- When the repository has its own SonarQube guidance (such as `.github/instructions/sonar.instructions.md`), read it.
- The gate covers the whole change: one finding left open keeps it red.

## 2. Fix each one by its kind

| Finding          | Fix                                                                                                                                  |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| An issue         | Change the code so the rule no longer applies, and keep its behaviour.                                                               |
| Coverage         | Ask first whether the uncovered branch is needed. Remove a branch no acceptance criterion asks for; otherwise add the test it needs. |
| Duplication      | Remove the duplicated code; do not reword it until it no longer matches.                                                             |
| Security hotspot | Change the code so the risky construct is gone.                                                                                      |

## 3. Never suppress a rule

No `// NOSONAR`, no `@SuppressWarnings`, no exclusion and no lowered threshold to turn the gate green: that is the same
class of move as deleting a failing test.

## 4. Leave to a person what only a person can close

An issue that is genuinely a false positive, or a hotspot that is safe as written, can only be marked in SonarQube by a
person. Leave the code as it is and report the finding with the reason, the way your task says.

## 5. Check before you finish

Run the repository's build, tests and linters. Then go through the findings again: each one is either fixed or reported
with its reason.
