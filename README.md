# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) rules.

- One grouped pull request on Monday mornings with minor and patch updates that are at least 3 days old.
- Renovate merges it once all checks pass. If a check fails, the pull request stays open.
- No major updates, and no minor updates of `0.x` packages.

## Use it in a repository

1. Give the [Renovate app](https://github.com/apps/renovate) access to the repository.
2. Make sure CI runs the tests on pull requests. Without any checks, Renovate does not merge.
3. Add `renovate.json`:

   ```json
   {
     "$schema": "https://docs.renovatebot.com/renovate-schema.json",
     "extends": ["github>pondi/renovate-config"]
   }
   ```

Pin tool versions per repository when lockfile updates need them:

```json
{
  "constraints": { "php": "~8.5.0", "npm": "^11.0.0" }
}
```
