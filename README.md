# sandbox-practice

A template for running [Claude Code](https://claude.com/claude-code) in a sandboxed VS Code dev container. The agent can work with permission prompts off, because the container limits what it can reach: one project folder, a short network allowlist, and a GitHub token for one repo.

## Starting a new project from this template

Do these in a WSL Ubuntu terminal unless a step says otherwise.

1. **Create the repo.** On GitHub, open this repo and click **Use this template**. Then clone it into the Linux filesystem (not `/mnt/c`, which is much slower):
   ```sh
   cd ~/projects && gh repo clone <you>/<new-repo>
   ```
2. **Make a token for that repo only.** GitHub → Settings → Developer settings → Fine-grained tokens. Repository access: **only the new repo**. Permissions: **Contents** and **Pull requests**, read and write. Leave **Workflows** at no access. Expiry: 30 days.
3. **Create the secrets file.** It is named after the project folder, so each project has its own:
   ```sh
   mkdir -p ~/.secrets && chmod 700 ~/.secrets
   read -rsp "Paste token: " T && printf 'GH_TOKEN=%s\n' "$T" > ~/.secrets/<folder-name>.env && unset T
   chmod 600 ~/.secrets/<folder-name>.env
   ```
   If you rename the folder, rename the file. The container refuses to start without it.
4. **Add the hosts the project needs** to the allowlist in `.devcontainer/init-firewall.sh` (see [Changing the allowlist](#changing-the-allowlist)), for example a package registry other than npm.
5. **Fill in `AGENTS.md`**, starting with its Stage section, and replace this README with one about the project.
6. **Open it in the container.** `code .` from the project folder, then **Dev Containers: Reopen in Container**. Log in to Claude, then use `/mcp` to turn off connectors the project doesn't need. Each project has its own Claude settings volume, so both are needed once per project.
7. **Protect `main`** if the repo is public: Settings → Rules → add a ruleset that requires a pull request and blocks force pushes. (On a free account, rulesets only work on public repos.)
8. **Check the walls** in the container's terminal:
   ```sh
   curl -m 5 https://example.com        # must fail
   gh auth status                       # logged in via GH_TOKEN
   ```

When the token expires, make a new one, overwrite the secrets file, and restart the container.

## What's in the box

| File | Purpose |
| --- | --- |
| [`.devcontainer/Dockerfile`](.devcontainer/Dockerfile) | Image based on `node:26`. Installs git, `gh`, zsh, fzf, git-delta, jq, the tools the firewall needs, and Claude Code. Runs as the non-root `node` user. |
| [`.devcontainer/devcontainer.json`](.devcontainer/devcontainer.json) | Builds the image, grants the capabilities the firewall needs, sets up the mounts below, loads the secrets file, and runs the firewall on every start. |
| [`.devcontainer/init-firewall.sh`](.devcontainer/init-firewall.sh) | The outbound allowlist. |
| [`.github/workflows/ci.yml`](.github/workflows/ci.yml) | Runs shellcheck on the firewall script and checks `devcontainer.json` parses. |
| [`AGENTS.md`](AGENTS.md) | Instructions for the agent. `CLAUDE.md` imports it. |

### Mounts

| In the container | What it is | Access |
| --- | --- | --- |
| `/workspace` | The project folder | read-write |
| `/workspace/.devcontainer` | The sandbox's own config | **read-only** |
| `/workspace/.git/hooks`, `/workspace/.git/config` | Files that control what git runs | **read-only** |
| `/home/node/.claude` | Claude login and settings (a Docker volume, survives rebuilds) | read-write |
| `/commandhistory` | Shell history (a Docker volume) | read-write |

The read-only mounts matter because the project folder is shared with the host. A git hook or config line written from the container would run on the host the next time you use git there, and a change to `.devcontainer/` would take effect at your next rebuild. Edit those files from the host, then rebuild.

The VS Code setting **Dev › Containers: Git Credential Helper Config Location** should be `none` (it is a per-machine setting, under the **Remote [WSL: Ubuntu]** tab). Otherwise VS Code passes your own GitHub login into every container.

## Secrets

`devcontainer.json` passes `--env-file=${HOME}/.secrets/<folder-name>.env` to Docker, so each line of that file becomes an environment variable in the container. Keep the file outside the repo. Anything in it can be read by anything in the sandbox, including Claude, so use narrowly scoped tokens.

## How the firewall works

`init-firewall.sh` runs as root on every container start. A sudoers rule lets the `node` user run that one script and nothing else as root. The script builds a **default-deny** policy:

1. **Keep Docker's internal DNS rules,** flush everything else.
2. **Allow DNS to the configured resolver only** (the nameservers in `/etc/resolv.conf`), and loopback.
3. **Build the allowlist:** GitHub's address ranges from `https://api.github.com/meta`, plus the current addresses of each host in the `for domain in` list.
4. **Allow the host's `/24`,** so VS Code can talk to the container.
5. **Lock down:** default `DROP`, allow established traffic and new connections to the allowlist (any port, so SSH to GitHub works), and `REJECT` everything else so blocked requests fail at once.
6. **Self-test:** `https://example.com` must be unreachable and `https://api.github.com` reachable.

**Fail-closed:** an `EXIT` trap catches any failure, flushes all rules and sets every policy to `DROP`, printing `FIREWALL SETUP FAILED: all network traffic blocked`. The container ends up with no network rather than an open one. Flaky wifi during startup causes this; restart the container to retry.

**Re-running the script on a running container fails,** because it fetches GitHub's address list before its own allow rules exist. Restart the container instead. If you must re-run it, from the host:
```sh
docker exec -u root <container> sh -c 'iptables -P INPUT ACCEPT; iptables -P OUTPUT ACCEPT'
docker exec -u root <container> /usr/local/bin/init-firewall.sh
```

### Known gaps

- **DNS tunnelling.** Docker's resolver forwards lookups for any domain, so data could be encoded into lookups for a domain someone controls.
- **Allowed hosts are allowed for everything.** The allowlist works by IP address, so all of GitHub is reachable, and data could leave through it. The token's one-repo scope is the limit there.
- **Addresses are fixed at startup.** If an allowed service changes addresses mid-session, requests to it fail until the container restarts.
- **The host's `/24` is reachable,** including anything listening on the host.
- **IPv4 only.** IPv6 isn't configured by the script.
- **Connectors run elsewhere.** Claude's claude.ai connectors (Drive, Docs) run on Anthropic's servers, past the firewall. Turn off the ones a project doesn't need.
- **VS Code's channels to the host** (its terminal, port forwarding, credential prompts) stay open while VS Code is attached. Running Claude with `docker exec -it <container> claude` from a host terminal avoids them.

## Changing the allowlist

Edit the `for domain in` list in `.devcontainer/init-firewall.sh` **from the host** (it is read-only in the container), then **Dev Containers: Rebuild Container**. The script is copied into the image at build time, so nothing changes until you rebuild.
