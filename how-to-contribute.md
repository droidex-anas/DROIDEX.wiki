# How to contribute

How to work in this codebase: picking up work, the branch-to-merge cycle, and what a finished change looks like. `CONTRIBUTING.md` is the full guide; `AGENTS.md` is the engineering standard reviews are measured against.

## Picking up work

- Bug reports and feature requests go to the `droidex-anas/droid-maxxing` repository (issues and discussions live there, not in the code repo).
- Anything labeled `good first issue` or `help wanted` is fair game; comment on the issue so two people do not build the same thing.
- For anything beyond an obvious fix, open an issue first and wait for a maintainer to agree on the approach. Typos, broken links, and clearly-scoped fixes can go straight to a pull request.
- Security problems go through `SECURITY.md`, never a public issue.

## What a change must satisfy

- The smallest coherent solution: one clear owner per concern, no more concepts than the problem needs.
- The relevant checks actually run and honestly reported in the pull request. See [Development workflow](how-to-contribute--development-workflow) for the cycle and [Testing](how-to-contribute--testing) for the test rules.
- UI built from `src/components/ui/` primitives and design tokens only; look at it in the running app, light and dark.
- A reviewable diff: every hunk traces to the task or to cleanup the task exposed. See [Patterns and conventions](how-to-contribute--patterns-and-conventions).

## Definition of done

A change is done when the requested behavior works coherently, the matching checks pass, and the code reads well without a defense of its design. Conventional Commits with a DCO sign-off on every commit; CI checks both. Push follow-up commits during review rather than force-pushing; squashing happens at merge.

## Pages

- [Development workflow](how-to-contribute--development-workflow): branch, code, validate, pull request, review.
- [Testing](how-to-contribute--testing): frameworks, rules, the regression suite, and when not to add a test.
- [Debugging](how-to-contribute--debugging): diagnostics, runbooks, and troubleshooting.
- [Patterns and conventions](how-to-contribute--patterns-and-conventions): the recurring engineering patterns.
- [Tooling](how-to-contribute--tooling): build system, lint, quality gates, CI.
