# oss-loop lifecycle overview

## Stages

1. **Discover** a real, unclaimed issue with a clear reproduction.
2. **Gate** it against repository contribution policy and duplicate/open PR state.
3. **Reproduce** the failure with a focused regression test.
4. **Implement** a minimal patch in an isolated checkout.
5. **Verify** that the regression fails on the base revision and passes with the patch.
6. **Deliver** a pull request using the repository's required template and sign-off rules.
7. **Reconcile** reviews, checks, branch state, and maintainer responses.
8. **Learn** from merged and closed outcomes to adjust future scheduling.

## Pull-request states

- open and awaiting review
- changes requested
- code check failed
- blocked by external deployment or authorization check
- pending maintainer confirmation
- merge ready
- merged
- closed with a recorded reason

The lifecycle model keeps social coordination separate from code repair: when a maintainer asks for issue confirmation, code revisions pause while a concise confirmation request is posted on the issue.
