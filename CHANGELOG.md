# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--
Please ADD ALL Changes to the UNRELEASED SECTION and not a specific release
-->

## [Unreleased]
### Security
- Firewall: the reverse proxies' Servers VLAN addresses are no longer allowed, only their DMZ ones
- Firewall: the reverse proxies' DMZ VLAN addresses are allowed alongside their Servers VLAN ones
- Host ingress/egress firewall (`firewall/configure`), observe-only until `KEYS_FIREWALL_ENFORCE=true`
### Added
- Git backup sidecar that backs up the key data to a GitHub repository using a deploy key (#27)
- Added add-key, delete-key and list-keys scripts to manage the key server's keys, with docs (#29)
### Fixed
- keys-update sets up the host for any commit not yet applied, even one firewall-sync pulled (#54)
- keys-update and keys-firewall-sync share one lock, so concurrent pulls no longer fail (#52)
- The egress script takes a lock and uses a unique temp file so concurrent runs no longer fail
- Firewall: resolved CDN-fronted destinations stay allowed for 7 days after last seen
- Set persist-credentials on checkout steps and fix zizmor findings
- ./update removes dangling images after recreating containers, as Watchtower did (#49)
### Changed
- All containers use `restart: always` instead of `unless-stopped`, so they come back after a reboot
- git-backup image is published to ghcr.io/credfeto/ssh-key-server-git-backup so watchtower updates it
- Host egress firewall is one atomic nftables table (`inet key_egress`) instead of firewalld policies
- Use shared commit action in update-egress-ranges workflow instead of git-auto-commit-action
- Replaced Watchtower with keys-update.timer, which runs ./update hourly at UPDATE_MINUTE (#49)
### Deprecated
### Removed
- Removed unused .NET src/global.json and template solution src/Credfeto.Template.slnx
### Deployment Changes
- .env requires BACKUP_SSH_KEY and BACKUP_REPO; install adds defaults for the other BACKUP_ vars (#27)

<!--
Releases that have at least been deployed to staging, BUT NOT necessarily released to live.  Changes should be moved from [Unreleased] into here as they are merged into the appropriate release branch
-->

## [0.0.7] - 2026-11-04
### Changed
- SDK - Updated DotNet SDK to 11.0.100-rc.3.26522.148
### Removed
- Removed src/FunFair.props, which is not permitted outside funfair-tech

## [0.0.6] - 2026-10-26
### Changed
- SDK - Updated DotNet SDK to 10.0.403

## [0.0.5] - 2026-10-15
### Changed
- SDK - Updated DotNet SDK to 10.0.402

## [0.0.4] - 2026-09-17
### Changed
- SDK - Updated DotNet SDK to 10.0.401

## [0.0.3] - 2026-08-20
### Added
- install opens the HTTP/HTTPS ports (incl. UDP for HTTP/3) to private networks via firewalld
- install generates a .env with a random CHALLENGE_HMAC_SECRET; install/update require it
### Changed
- SDK - Updated DotNet SDK to 10.0.400

## [0.0.2] - 2026-07-16
### Changed
- SDK - Updated DotNet SDK to 10.0.302

## [0.0.1] - 2026-06-11
### Added
- Added a docker compose deployment for the SSH key server with watchtower and helper scripts.
### Fixed
- Corrected broken #output-helpers cross-reference in github-workflows.instructions.md
- open_port_for_private_networks example no longer reloads firewall-cmd; callers must reload
### Changed
- die() must output to stderr so error messages are not swallowed by stdout pipelines
- SDK - Updated DotNet SDK to 10.0.301

## [0.0.0] - Project created