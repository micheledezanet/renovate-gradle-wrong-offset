# Gradle: a grouped branch is rebuilt on every run when a version changes length

This is a minimal reproduction for a [Renovate](https://github.com/renovatebot/renovate) bug. Discussion: https://github.com/renovatebot/renovate/discussions/49155

## Current behavior

Renovate cannot reuse the `renovate/formatters` branch. It logs `Wrong offset`, and then rebuilds the branch from the base branch. The rebuild drops commits from `gitIgnoredAuthors` and force-pushes the branch.

## Expected behavior

Both updates are already on the branch, so Renovate reuses the branch and does not push.

## Steps

1. Run Renovate. It opens one PR that updates `compose-rules` (`0.6.10` to `0.7.0`) and `detekt` (`2.0.0-alpha.7` to `2.0.0-alpha.8`).
2. Push a commit to the PR branch from an ignored author:

   ```bash
   git fetch origin && git switch renovate/formatters
   echo generated > generated.txt && git add generated.txt
   git -c user.name=ignored-bot -c user.email=ignored-bot@example.com commit -m "Add a generated file"
   git push
   ```

3. Run Renovate again. The debug log shows `Wrong offset`, and Renovate force-pushes the branch without `generated.txt`.

## Control

Set `compose-rules` to a version with the same length as the new version, for example `0.6.9`. Renovate then reuses the branch.
