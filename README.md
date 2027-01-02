# credfeto-ssh-key-server-docker

Docker compose for the SSH key server.

## Operations

Use these scripts from the repository root:

```bash
./install
./update
./reset
./add-key
./delete-key
./list-keys
```

## Scheduled updates

`update` installs and enables `keys-update.timer`, which runs `update` as root through `keys-update.service` once an hour, at a fixed minute with no random delay. Nothing else updates the containers.

Each run:

1. Pulls the checkout (`git pull --ff-only`) and, when that brought new commits, re-runs the new `update` once.
2. Pulls the images (`docker compose pull`) and runs `docker compose up -d --remove-orphans`, which recreates only the containers whose image or config changed. A run with nothing new recreates nothing. Then removes dangling images (`docker image prune -f`), leaving tagged and in-use images.
3. When run by hand, or when the checkout is at a commit `update` has not applied yet, runs `install` too (env defaults, data directory, certificate, firewall).
4. Exits non-zero on any failure, so a failed run shows in `systemctl --failed`.

`keys-firewall-sync` pulls the same checkout, so its pull can bring new commits in before the timer's run. `update` therefore compares HEAD with the commit the last successful run applied, kept in the root-owned `/var/lib/credfeto-ssh-key-server/update-applied-head`, rather than only with what its own pull brought. It writes that file at the very end of a successful run, so a failed run sets up the host again next time. The first run with no state file sets up the host once.

A manual `update` and the timer both hold `/run/keys-update.lock`, so they never overlap: a manual run while the timer's run is active stops with an error, and a timer run while a manual one is active is skipped. `keys-firewall-sync` holds the same lock while it runs: the timer's run waits up to 2 minutes for it, and a sync run that finds `update` running is skipped. As root, `update` runs git as the checkout's owner, so the scheduled pull leaves no root-owned files in the checkout.

| Variable              | Required | Default                              | Description                                                         |
|-----------------------|----------|--------------------------------------|---------------------------------------------------------------------|
| `UPDATE_MINUTE`       | No       | minute of `WATCHTOWER_SCHEDULE`, `0` | Minute past each hour (`0`-`59`) at which `keys-update.timer` runs. |

When `UPDATE_MINUTE` is unset, the minute comes from the minute field of an old `WATCHTOWER_SCHEDULE` still in `.env` (`0 17 * * * *` or `17 * * * *` gives minute `17`), so a host keeps its old Watchtower slot without an `.env` edit; with neither set, the timer runs on the hour. After changing `UPDATE_MINUTE`, run `./update` to apply it.

To update by hand and check the timer:

```bash
./update
systemctl list-timers keys-update.timer
journalctl -u keys-update.service --since -1d
```

## Key management

These scripts manage the keys held by the running `ssh-key-server` container. Each one runs the server's admin CLI (`/usr/src/app/Credfeto.Keys.Server`) inside the container with `sudo docker compose exec`, as the container's runtime user (UID/GID `1654`), and requires `docker`, `sudo` and an existing `.env` (run `./install` first).

```bash
./add-key --host server1 --username alice --key "ssh-ed25519 AAAA... alice@laptop"
./add-key --host server1 --username alice --key-file ~/.ssh/id_ed25519.pub
./add-key --host server1 --username alice < ~/.ssh/id_ed25519.pub
./delete-key --host server1 --username alice --fingerprint SHA256:...
./delete-key --host server1 --username alice --key "ssh-ed25519 AAAA... alice@laptop"
./list-keys --host server1
```

| Script       | Arguments                                                                                    | Description                                                                                                  |
|--------------|----------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| `add-key`    | `--host` and `--username` (required); `--key <public key>` or `--key-file <file>` (optional) | Adds a public key. Without `--key` or `--key-file` the key is read from stdin. Only the first line is used.  |
| `delete-key` | `--host` and `--username` (required); exactly one of `--key` or `--fingerprint`              | Deletes a key, identified by its public key line or its fingerprint.                                         |
| `list-keys`  | `--host` and `--username` (both optional filters)                                            | Lists the stored keys.                                                                                       |

- Every script accepts `-h` or `--help` to print its usage.
- Output is whatever the server's CLI prints; the scripts add nothing to it.
- Exit codes:
  - `0`: the command succeeded.
  - `1`: `docker`, `sudo` or `.env` is missing.
  - `2`: usage error (missing or unknown argument, both `--key` and `--key-file`, both `--key` and `--fingerprint`, or an empty key); the usage is printed to stderr.
  - Any other code is passed through unchanged from `docker compose exec` and the server's CLI.

## Runtime data

- The key server data is stored in `/data/keyserver`.
- `install` and `update` ensure `/data/keyserver` exists, is owned by UID/GID `1654`, and is mounted into Docker as the external `keyserver-data` volume.
- `install` also creates `certs/server.pfx` locally when it is missing and mounts it into the container for TLS.
- The container image defaults to `docker-registry.markridgwell.com/credfeto/ssh-key-server:latest`.

## Secrets

- `install` generates a `.env` file (git-ignored) containing `CHALLENGE_HMAC_SECRET`, a random value passed to the container as `Challenge__HmacSecret`, if one does not already exist. It is never overwritten once created.
- `install` and `update` both refuse to run if `.env` is missing or `CHALLENGE_HMAC_SECRET` is unset - `update` never generates it, so a missing `.env` on an existing deployment means `install` needs to be run first.
- `docker-compose.yml` requires `CHALLENGE_HMAC_SECRET` to be set and will refuse to start otherwise.

## Backup

The `git-backup` sidecar backs up the key data to a private GitHub repository using a deploy key.

### Setup

1. Create a private GitHub repository to hold the backup.
2. Generate a dedicated SSH key pair, for example `ssh-keygen -t ed25519 -N '' -f ~/.ssh/ssh-key-server-backup`.
3. Add the public key to the repository as a deploy key with write access.
4. Run `./install` once on a fresh checkout: it creates `.env` and then stops because the backup settings are missing.
5. Add the settings below to `.env`, then run `./install` again.

| Variable                  | Required | Default                                          | Description                                          |
|---------------------------|----------|--------------------------------------------------|------------------------------------------------------|
| `BACKUP_SSH_KEY`          | Yes      |                                                  | Path on the host to the deploy key's private key.    |
| `BACKUP_REPO`             | Yes      |                                                  | SSH URL of the backup repository.                    |
| `BACKUP_GIT_NAME`         | No       | `ssh-key-server-backup`                          | Author name of the backup commits.                   |
| `BACKUP_GIT_EMAIL`        | No       | `ssh-key-server-backup@users.noreply.github.com` | Author email of the backup commits.                  |
| `BACKUP_INTERVAL_SECONDS` | No       | `300`                                            | Seconds between backup rounds.                       |

- `install` refuses to run if `BACKUP_SSH_KEY` or `BACKUP_REPO` is missing or the key file does not exist, and adds the defaults for the optional settings to `.env`.
- `docker-compose.yml` requires `BACKUP_SSH_KEY` and `BACKUP_REPO` and will refuse to start otherwise.
- The key must be readable by UID `1654`, which the sidecar runs as: `install` sets its owner to UID/GID `1654` and its mode to `600`.
- The key is mounted read-only into the sidecar and is never copied, logged or built into the image.

### How it works

- The sidecar keeps its own clone of the backup repository in the `git-backup-work` volume, so the key server's data directory never contains any git metadata.
- The key data volume is mounted read-only into the sidecar, so it cannot modify the live key data.
- Every `BACKUP_INTERVAL_SECONDS` it copies the key data into its clone, commits only when something changed, rebases onto the remote and pushes. A round with no changes makes no commit and logs nothing.
- A failed rebase is aborted and retried in the next round.
- The backup repository's root holds the contents of `/data/keyserver` directly.

### Restore

- When `/data/keyserver` is empty, `install` clones the backup repository with the deploy key and copies its contents (without `.git`) into `/data/keyserver`, owned by UID/GID `1654`. It never touches a data directory that already contains files.
- To restore by hand, clone the backup repository into a temporary directory, copy its contents (without `.git`) into the empty `/data/keyserver`, and run `sudo chown -R 1654:1654 /data/keyserver`.

## Network

- HTTP is published on `${PORT:-8080}` and mapped to container port `8080` for HTTP/1.1 and HTTP/2 cleartext.
- HTTPS is published on `${HTTPS_PORT:-8081}` and mapped to container port `8081` for HTTP/1.1, HTTP/2, and HTTP/3.
- `install` opens the configured HTTP and HTTPS ports (including UDP on the HTTPS port for HTTP/3) to private networks (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `fc00::/7`, `fe80::/10`) via `firewall-cmd` when `firewalld` is present. Those zone rules do not filter the published container ports (Docker translates them before firewalld's rules run); the host firewall below does.

## Host firewall

`install` (and so `update`) runs `firewall/configure`, which locks the key server down for ingress and egress, the same way as the DNS and monitoring servers:

| Filter                               | Traffic                     | Allowed                                                                                                                                                                                     |
|--------------------------------------|-----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `key_ingress` (nftables)             | LAN -> published ports      | the HTTP and HTTPS ports (tcp and udp) from the reverse proxies only, since every host's sshd looks keys up through `keys.markridgwell.com`                                                 |
| `host_out` (nftables `key_egress`)   | host -> anywhere            | DNS to the fleet's DNS servers, NTP to the router, HTTPS to the proxies, journald uploads to monitoring, GitHub, ghcr.io, Docker Hub, Cloudflare, chaotic-aur, pkgstats, the Arch WKD, ICMP |
| `docker_fwd` (nftables `key_egress`) | containers -> outside world | DNS, HTTPS to the proxies, GitHub over SSH (git-backup) and HTTPS, ghcr.io, Docker Hub and Cloudflare                                                                                       |

SSH to the host is left to the host's base configuration.

Ingress is an nftables table of its own (`firewall/ingress.nft.template`, loaded by `keys-ingress-firewall.service` before Docker starts) because firewalld accepts Docker's translated traffic before its policies run. Egress is a table of its own too: the whole table, address sets included, is replaced in a single `nft -f` transaction, so a refresh never makes firewalld reload, and a ruleset that fails to load leaves the previous one in place.

Two timers keep it current:

- `keys-egress-refresh.timer` (30 seconds after boot, then every 10 minutes) rebuilds the table's address sets for destinations without a stable address: names resolved from DNS (a name that does not resolve keeps its last good addresses), plus GitHub's and Cloudflare's published ranges (`firewall/github-egress-ranges` and `firewall/cloudflare-egress-ranges`). It only loads the table when it differs from the loaded one.
- `keys-firewall-sync.timer` (every 15 minutes) pulls the checkout and re-runs `firewall/configure` when anything under `firewall/` changed since the commit it last applied. It skips a run while `update` is running, since that run pulls and applies the firewall itself. Container and compose changes are applied by `keys-update.timer` (see [Scheduled updates](#scheduled-updates)).

The `Repo: Update egress ranges` workflow regenerates the two range files daily and commits any change to main, refusing a list that has shrunk by more than a fifth.

`KEYS_FIREWALL_ENFORCE` in `.env` is the only switch. Unset or anything other than `true` is observation mode: every rule is in place, but traffic that matches none of them still flows and is logged with the prefix `key-ingress-unmatched:`, `key-egress-unmatched:` or `key-egress-docker-unmatched:` (rate-limited to 30 a minute). Run in observation mode first and check the journal for anything legitimate that is not covered:

```sh
sudo journalctl -k --since -1d | grep -E 'key-[a-z-]+-unmatched'
```

then set `KEYS_FIREWALL_ENFORCE=true` and run `./update`. Every host's SSH logins depend on this server answering the proxies, so check `curl -fsS https://keys.markridgwell.com/ping` from another host straight after enforcing. To see the live egress rules:

```sh
sudo nft list table inet key_egress
```
