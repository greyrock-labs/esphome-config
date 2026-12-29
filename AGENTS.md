# Repository instructions

ESPHome configurations for the devices at home. Each `*.yaml` in the root is one device; the
directories hold what they share. `CLAUDE.md` is a symlink to this file.

Home Assistant's ESPHome works from its own checkout of `main`. Merging changes no device: the owner
installs a new build from there.

## Changes

- Everything reaches `main` through a pull request: squash merge, branch deleted afterwards. Never
  merge past a failing or pending check; only the owner overrides one, per pull request.
- `yamllint --config-file .yamllint.yaml .` is what CI runs. `just validate <file>` checks a device
  with ESPHome, which needs the `secrets.yaml` that is not in the repository.
- Kritika reviews every pull request. Answer all findings in one ordinary
  comment that does not mention the bot, because every reply in a thread starts another model run.
  Then resolve only the threads that are fixed or do not apply: resolving one dismisses its finding.
  Ask for a new review with the comment `@greyrock-kritika review` only on a Renovate pull request
  that the check blocks; on others it passes anyway.
- Renovate's pull requests merge by themselves once Kritika scores them 5 and CI passes. Don't
  merge, relabel or push to an open one unless the owner says so for that one.
- Don't install a build on a device unless the owner asked for it.
- `gh pr` doesn't work in cloud sessions. Use the API there:
  - open: `gh api repos/greyrock-labs/esphome-config/pulls -f title=... -f head=<branch> -f base=main -F body=@<file>`
  - merge: `gh api -X PUT repos/greyrock-labs/esphome-config/pulls/<n>/merge -f merge_method=squash`

## Credentials

These are the owner's hard rules, in every repository. This one is public.

- Never commit a credential, or print one in a log, comment or pull request. Device keys and the
  Wi-Fi password are `!secret` references.
- **Never reused.** A token, API key or other credential has exactly one app, host or purpose. A new
  consumer gets its own, unless the owner says otherwise for that case.
- **Always recorded.** The pull request that starts using a credential records its name at the
  issuer, the issuer, where it is stored and what uses it. Never the value, a hash or a prefix.
- **Never stale.** A change that leaves a credential unused also gets it revoked and removed.

## Identity

- Agents act on GitHub only as `greyrock-agent-smith`: every commit, push, pull request, comment,
  merge and read. Never as the owner, and never with the owner's `gh` login, git identity or keys.
- Commits have no `Co-Authored-By: Claude` line. GitHub would show the agent as two authors.
- Local Claude Code sessions use the wrappers in `$XDG_RUNTIME_DIR/bao-claude-code/`: `tgit` for git
  and `tgh` for `gh`. Never change the repository's or the global git config.
- Cloud sessions have no wrappers. Before the first write there, `gh api user --jq .login` must answer
  `greyrock-agent-smith`; if it answers anything else, stop.
- If that account fails, fix it or tell the owner; never fall back to the owner's.
