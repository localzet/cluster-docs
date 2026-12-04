# Localzet Cluster documentation guide

This repository contains the documentation site for Localzet Cluster. It is not the Cluster runtime; verify behavior, versions, configuration names, and examples against the current Cluster source and release.

## Documentation changes

- Write product documentation in Russian and English, following the existing page and navigation structure.
- Keep version claims, installation commands, examples, metadata, canonical URLs, sitemap, and `llms.txt` consistent when a page or release changes.
- Do not publish secrets, private cluster addresses, customer data, or unsupported capabilities.
- Before editing, inspect `git status` and preserve all existing work.

## Validation

Use the scripts declared in `package.json`:

- `npm run lint`
- `npm run build` (the build runs the sitemap generator)
- `npm run sitemap` when only the sitemap needs regeneration

Push or deploy only when the user explicitly authorizes the target and operation; use the repository's configured release path.
