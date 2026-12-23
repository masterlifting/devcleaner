# DevCleaner Agent Guidance

## Sources of truth

- **Execution:** the native sub-issues of [#48](https://github.com/masterlifting/devcleaner/issues/48), including [mcp-store#160](https://github.com/masterlifting/mcp-store/issues/160), own task scope, acceptance criteria and dependencies (native `blocked by` edges). #48 records the approved decisions.
- **Requirements:** [`docs/DevCleaner-v1-requirements-review.md`](docs/DevCleaner-v1-requirements-review.md) owns product decisions, the engineering contract (§1A), the safety invariants (§4) and the development rules (§5). It is not an execution plan.

Before acting, recheck `main`, the issue's blockers and open PRs. If an issue and the requirements conflict, stop and resolve the conflict in the owning issue; do not create a parallel plan.

## Rules

Follow requirements §1A, §4 and §5 and the shared Harness instructions; do not copy their text here. There is no CI/CD (requirements §8). Verify each change with the documented local build and the risk-based tests its issue requires.
