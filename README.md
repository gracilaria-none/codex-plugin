# program-audit-report

Codex Skill for program reviews. Each check produces a logic/runtime report and a separate overview/maintenance report, with evidence and impact recorded for each finding. If the same logic or runtime issue remains unresolved in two consecutive checks, the Skill creates a regression script and links it from the issue. Non-runtime findings never trigger test scripts.

## Install

Copy `skills/program-audit-report/SKILL.md` to `~/.codex/skills/program-audit-report/SKILL.md`. Start a new Codex conversation to load the Skill.
