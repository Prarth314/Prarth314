# GitHub Security Review

| # | Severity | File | Lines | Vulnerability | Confidence |
|---|----------|------|-------|---------------|------------|
| 1 | CRITICAL | GitHub repository settings | — | 13 of 14 repositories lacked adequate default-branch protection or had no default branch. | 10/10 |
| 2 | HIGH | Account-wide GitHub settings | — | Secret scanning and secret-push protection could not be verified for most repositories because the current integration lacks alert access. | 9/10 |
| 3 | MEDIUM | Cognexus-HPC absent elsewhere | — | CodeQL/code scanning was configured only in Cognexus-HPC; 13 repositories lacked detected CodeQL analysis. | 9/10 |
| 4 | MEDIUM | Mira and Portfolio workflows | — | GitHub Actions used mutable `@v4` tags instead of commit-SHA pinning. | 9/10 |
| 5 | MEDIUM | Private repository settings | — | Dependabot security updates were disabled or unavailable for private repositories. | 8/10 |
| 6 | MEDIUM | Cognihood collaborators | — | Cognihood granted write access to numerous collaborators, expanding the compromise/blast radius. | 8/10 |
| 7 | LOW | Cosmoanalytics/src/main.tsx | 30 | Initialization errors were inserted through `innerHTML`, creating a conditional DOM-XSS risk. | 6/10 |

## Remediation status

- Replaced `innerHTML` with DOM text nodes in Cosmoanalytics.
- Pinned mutable GitHub Action tags to immutable commit SHAs in Mira, Portfolio, and ColorParty.
- Account-level branch protection and security settings require repository write authorization outside the source work.
