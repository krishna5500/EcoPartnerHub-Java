# Git Branching Strategy
`feature/<purpose>` ──(PR + CI)──> `staging` ──(PR + CI)──> `main`
1. Never push directly to `main` or `staging`.
2. Always create `feature/<name>` from `staging`.
