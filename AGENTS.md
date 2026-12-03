# <project name>

<One sentence: what this project is.>

## Stage

**<hobby | playtest | production>.** <Who uses it, and how many.> It is finished when <the outcome that means done>. Minor defects ship.

**Name:** <final | placeholder>. While it is a placeholder, keep it out of package names, storage keys and other identifiers that are costly to change.

Size every recommendation for this stage. "Do nothing" is a recommendation.

## Working rules

- **Simple version first.** Propose the plain option and measure it before designing a mechanism. A design that moves manual work somewhere else, rather than removing it, is worse than none.
- **Characterise before fixing.** Before proposing a rule or a fix, measure what it addresses: how often, how big, and everything else the change would move. When only a handful of cases are left over, fix them by hand.
- **Search the issues before designing.** The ticket is often already written.
- **Checked or assumed.** Mark which a claim is. Verify state you inherit (a deploy, a handoff, a previous session's summary) before building on it.
- **Gate git writes on the branch.** Test the current branch in the same command as any commit or merge: `[ "$(git branch --show-current)" = my-branch ] && git commit ...`
- **Grep, then read the range.** Find the symbol first and read the lines around it, rather than opening large files whole.
- **Plain questions.** When the maintainer has to decide, give the context, one worked example and lettered options.
- **Name by mechanism.** Coin terms for what a thing does, not for how safe or easy it seems.
- **Prose:** commas, colons or parentheses in place of em-dashes. Commit messages end with their body, with no trailer lines.

## The sandbox

You run in a dev container with permission prompts off. Its limits are deliberate; work within them and hand the rest to the maintainer.

- **Network:** only allowlisted hosts are reachable. A request that fails at once with "Couldn't connect" or "admin prohibited" hit the firewall; it is not an outage. When the work needs another host, ask the maintainer to add it to the allowlist in `.devcontainer/init-firewall.sh`.
- **Read-only here:** `.devcontainer/`, `.git/config` and `.git/hooks`. Propose changes to them as a diff for the maintainer to apply from the host.
- **Pushing:** `git push origin <branch>`. The `-u` flag writes `.git/config`, so it fails here.
- **GitHub:** `gh` and `git` use a token scoped to this repo, with contents and pull requests. Changes under `.github/workflows/` need a permission the token lacks: commit them on a branch and ask the maintainer to push.
