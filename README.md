# .github

## What it is
Shared GitHub settings for every Arcana repo. It holds the one CI workflow that every repo calls (`workflows/arcana-checks.yml`), so a check changed here applies everywhere. See `arcanaengine/arcana/STANDARDS.md` section 6.

## How it's used
Each repo's `.github/workflows/ci.yml` is three lines that call this workflow. Never write checks by hand in a repo.

## Status
Running now: secrets scan, build, types, security audit, and page checks on every built page (accessibility, images, page weight, six screen widths). The engine checks its cards inside its own `npm run check`. Still to come, once the showroom exists: the speed score.

## Owner
Patrick (Chicane Creative)
