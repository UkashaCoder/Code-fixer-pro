# Code Fixer Pro

**DEBUG • REPAIR • OPTIMIZE — your AI software repair engine.**

A Claude Skill that acts as a debugging engineer: it analyzes your whole project, finds the actual root cause, repairs the code, and delivers complete corrected files.

## What it does
- Bug detection: syntax, logic, runtime, broken imports/paths, config and environment problems
- Error intelligence: stack traces, root-cause analysis, severity, related-error detection
- Smart repair with complete replacement files
- Security scanning (injection, XSS, exposed secrets, unsafe patterns)
- Performance optimization and refactoring
- Test generation and honest validation (never invents results)
- Build, dependency, API, database, UI, game and plugin fixing
- Conversion, documentation, changelogs and PR summaries

## Install
**Claude.ai / Claude app:** Settings → Capabilities → Skills → upload `code-fixer-pro.skill` (or the zipped folder).
**Claude Code:** copy the `code-fixer-pro/` folder into `~/.claude/skills/` (or `.claude/skills/` in a project).

## Usage
Just describe the problem or paste the code/error. Optional shortcuts:
`/fix` `/deep-fix` `/scan` `/optimize` `/secure` `/explain` `/refactor` `/test` `/build-fix` `/project-fix` `/compare` `/review` `/convert` `/document`

Settings you can state in your prompt: depth (Quick / Deep / Expert), output (minimal / complete files / optimized), explanation (short / detailed / beginner), testing (run checks / generate tests / manual steps).

## Safety rules
Never deletes functionality without permission, never rewrites unrelated files, never claims code works without verification, never exposes secrets, explains breaking changes first, and asks for missing files when needed.

## Structure
```
code-fixer-pro/
├── SKILL.md
├── README.md
├── LICENSE
├── CHANGELOG.md
├── references/   (error-patterns, debugging-workflow, security-checklist, testing-guide)
└── templates/    (repair-report, bug-report, code-review)
```

## License
MIT - see LICENSE.
