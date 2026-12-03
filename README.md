# sandbox-practice

A VS Code dev container for running [Claude Code](https://claude.com/claude-code) in a sandbox. The container has Claude Code and a standard set of dev tools. A firewall lets it reach only a short allowlist of hosts, so an agent running inside can't reach the rest of the internet.

## What's in the box

Everything lives in [`.devcontainer/`](.devcontainer):

| File | Purpose |
| --- | --- |
| [`Dockerfile`](.devcontainer/Dockerfile) | Image based on `node:20`. Installs git, `gh`, zsh (with Powerlevel10k), fzf, git-delta, jq, the networking tools the firewall needs (`iptables`, `ipset`, `iproute2`, `dnsutils`, `aggregate`) and `@anthropic-ai/claude-code`. Runs as the non-root `node` user. |
| [`devcontainer.json`](.devcontainer/devcontainer.json) | Builds the image, grants the `NET_ADMIN`/`NET_RAW` capabilities the firewall needs, installs VS Code extensions, mounts persistent volumes, and runs the firewall script on every start. |
| [`init-firewall.sh`](.devcontainer/init-firewall.sh) | Sets up the outbound allowlist with `iptables` + `ipset`. |

## Getting started

1. Install Docker and the VS Code **Dev Containers** extension.
2. Create the secrets file the container loads its environment from (see [Secrets](#secrets)):
   ```sh
   mkdir -p ~/.secrets && touch ~/.secrets/sandbox-practice.env
   ```
3. Open this folder in VS Code and run **Dev Containers: Reopen in Container**.
4. Wait for the firewall to finish. `waitFor: postStartCommand` keeps the editor from attaching until it's done. Then run `claude` in the terminal.

The repo is bind-mounted at `/workspace`. Two named volumes survive rebuilds: shell history (`/commandhistory`) and the Claude Code config/auth directory (`/home/node/.claude`).

## Secrets

Secrets are kept **out of the repo**. `devcontainer.json` passes `--env-file=${HOME}/.secrets/sandbox-practice.env` to `docker run`, so variables in that host file become environment variables in the container. A typical file:

```sh
GH_TOKEN=github_pat_...
```

Docker fails to start the container if the file doesn't exist, so create it even if it's empty. Use a narrowly scoped token: anything in this file can be read by anything running in the sandbox, including Claude.

## How the firewall works

`init-firewall.sh` runs as root on every container start (`postStartCommand: sudo /usr/local/bin/init-firewall.sh`). A sudoers rule lets the `node` user run that one script without a password, and nothing else as root. The script builds a **default-deny** policy:

1. **Keep Docker's internal DNS.** It saves the NAT rules for Docker's embedded resolver (`127.0.0.11`), flushes all existing iptables rules and ipsets, then restores only those DNS rules.
2. **Allow basic traffic.** Outbound DNS (UDP 53), outbound SSH (TCP 22), and loopback are allowed.
3. **Build the allowlist.** It creates an `ipset` called `allowed-domains` and fills it with:
   - **GitHub:** the `web`, `api` and `git` CIDR ranges from `https://api.github.com/meta`, merged with `aggregate`.
   - **Other hosts:** each of these names is resolved with `dig`, and its current A records are added:
     `registry.npmjs.org`, `api.anthropic.com`, `sentry.io`, `statsig.com`, `marketplace.visualstudio.com`, `vscode.blob.core.windows.net`, `update.code.visualstudio.com`.
   Every CIDR and IP is checked against a strict IPv4 pattern before it's added.
4. **Allow the host network.** It finds the host IP from the default route and allows traffic to and from that `/24`, so VS Code can talk to the container.
5. **Lock it down.** It sets the `INPUT`, `OUTPUT` and `FORWARD` policies to `DROP`, allows `ESTABLISHED,RELATED` traffic, and allows new outbound connections only to addresses in `allowed-domains`. Everything else outbound is `REJECT`ed with `icmp-admin-prohibited`, so blocked requests fail at once instead of timing out.
6. **Self-test.** It checks that `https://example.com` is **unreachable** and that `https://api.github.com` **is** reachable. If either check fails, the script exits with an error.

### Fail-closed

The script runs under `set -euo pipefail` and has an `EXIT` trap. If any step fails (GitHub meta can't be fetched, a domain doesn't resolve, a self-test fails), the trap flushes all rules and sets every policy to `DROP`. The container ends up with **no** network access rather than open access, and prints `FIREWALL SETUP FAILED: all network traffic blocked`. To recover, fix the cause and run `sudo /usr/local/bin/init-firewall.sh` again, or rebuild the container.

### Known gaps and limits

- **IPs are fixed at startup.** Hostnames are resolved once, when the container starts. If a CDN-backed service like npm or Anthropic moves to new IPs, requests start failing until the firewall is re-run (restart the container or re-run the script).
- **Outbound SSH is open to any host.** Port 22 is allowed to every destination, not just GitHub, so something in the container can reach any SSH server.
- **DNS is open.** Outbound UDP 53 goes to any server, which could be used to tunnel data out over DNS.
- **The host `/24` is fully reachable.** Anything listening on the host or on other machines in that subnet can be reached from the container.
- **IPv4 only.** Only `iptables` (IPv4) rules are set. IPv6 isn't configured by this script, so check that it's disabled or blocked in your Docker network if that matters to you.
- **Allowed hosts are allowed for everything.** The allowlist works by IP, not by URL. Any repo, gist or API on github.com can be reached, so data can still leave through an allowed service.

## Changing the allowlist

Add or remove hostnames in the `for domain in ...` loop in [`init-firewall.sh`](.devcontainer/init-firewall.sh), then rebuild the container (**Dev Containers: Rebuild Container**). The script is copied into the image at build time, so editing the copy in the repo has no effect until you rebuild.
