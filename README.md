# Steve Goode / ai

Public website engineering repository. The local prototype leads with systemic thinking about AI's impact on engineering, followed by connected guidance, a local-only effort comparator and an optional experiment worksheet. Editorial review is required before release; no backend or account is needed.

Use Node 26 (26.3.0 or newer within major 26). Run `npm ci`, `npm run dev`, and the checks documented in `AGENTS.md`.

Maintainers should sign new Git commits with their registered signing key. Verify signatures on GitHub alongside CI results before merging. Automated contributors use their own supported signing identities; never share a maintainer's private key with automation.

## Pull request previews

Same-repository pull requests targeting main receive a preview link after the required website checks pass. Review that deployment before merging; the preview is removed when the pull request is closed or merged.
