# oss-loop

A local-first pull-request lifecycle toolkit for open-source maintenance workflows.

oss-loop separates issue discovery, repository contribution policy, preflight validation, pull-request delivery, maintainer confirmation, and merge-oriented lifecycle tracking.

## Design goals

- Check repository contribution policy before doing expensive work.
- Make one small, independently verified change at a time.
- Keep public communication concise, accurate, and free of private context.
- Distinguish code failures from deployment, coverage, licensing, and bot checks.
- Track pull requests from opened to merged, not only at submission time.

## Modules

- repository policy and preflight checks
- issue discovery and claim workflow
- isolated test execution and patch verification
- pull-request delivery and review feedback handling
- maintainer confirmation and issue-first outreach
- merge-oriented metrics and lifecycle monitoring

See [docs/design.md](docs/design.md) for the lifecycle overview.
