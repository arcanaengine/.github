# CLAUDE.md

Follow arcanaengine/arcana/STANDARDS.md.

- This repo holds only the shared CI workflow. Every repo calls it; a change here changes every repo's checks.
- Never add secrets or deploy steps here. Checks only.
- Change it on a branch and test it against site-template before merging.
