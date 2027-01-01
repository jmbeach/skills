Skills I use on a daily basis (at least the ones I feel are worth sharing):

## [/advance](./advance/SKILL.md)

[/advance](./advance/SKILL.md) skill allows many PR's to be automatically advanced towards merge by an orchestrator agent. It relies on [gbiv](https://github.com/jmbeach/gbiv) for orchestration, [vat](https://github.com/jmbeach/vat) for task management, and [LID](https://github.com/jszmajda/lid) for spec-driven development. It lets the work flow through a state machine where it unblocks PR's to get them to a mergeable state. Requires the human (or some other means) to actually get the PR's open.

![Advance Diagram](./assets/images/advance-diagram.jpg)

## [/resume-in-cloud](./resume-in-cloud/SKILL.md)

[/resume-in-cloud](./resume-in-cloud/SKILL.md) skill picks up a disconnected Claude Code Remote Control session from a fresh cloud session. It asks which session to resume, reads its transcript, recaps where things stopped, and offers to rebuild changes that never reached GitHub.

## [/invented-terms](./invented-terms/SKILL.md)

[/invented-terms](./invented-terms/SKILL.md) skill finds the made-up terms in a project's documentation and defines each one in plain language. It then helps you decide whether to keep it, rename it, swap it for a well-known term, or drop it. Kept terms go in a shared glossary, and your decisions are saved so later runs skip them.
