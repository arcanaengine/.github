# .github

## What it is
Shared GitHub settings for every Arcana repo. It holds the one CI workflow that every repo calls (`workflows/arcana-checks.yml`), so a check changed here applies everywhere. See `arcanaengine/arcana/STANDARDS.md` section 6.

## How it's used
Each repo's `.github/workflows/ci.yml` is three lines that call this workflow. Never write checks by hand in a repo.

## Status
Skeleton. Build, types, security audit and secrets scan run now. The card contract, accessibility and speed checks are placeholders until the engine and showroom exist.

## Owner
Patrick (Chicane Creative)
