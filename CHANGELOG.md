# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

_(no unreleased changes yet)_

## [1.1.27] - 2026-12-23

### Changed

- **`ghcr.io/gethomepage/homepage:v2.10.0` moved to `ghcr.io/gethomepage/homepage:v2.11.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.1.26] - 2026-12-18

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:941d9c397e4e…` to `sha256:1701c98c915d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.25] - 2026-12-17

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:dfa0119fead6…` to `sha256:941d9c397e4e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.24] - 2026-12-11

### Changed

- **`ghcr.io/gethomepage/homepage:v2.9.1` moved to `ghcr.io/gethomepage/homepage:v2.10.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.1.23] - 2026-12-11

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:e7db1d52872c…` to `sha256:dfa0119fead6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.22] - 2026-12-09

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:00c9734983e7…` to `sha256:e7db1d52872c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **ShellCheck 0.12.0 no longer fails this template's CI.** The test scripts had `grep -q` at the end of a pipe under `pipefail`. `grep -q` quits at the first match, the producer can then die of SIGPIPE, and the pipeline's exit code becomes a race: a check could fail or pass by timing. They now read the whole stream (`grep PATTERN >/dev/null`), which keeps the same meaning without the race (ShellCheck SC2337). The lint job runs ShellCheck 0.12.0 pinned by digest instead of `:stable`, so a new ShellCheck arrives as a refresh on a branch and not as a red main.

## [1.1.21] - 2026-12-03

### Changed

- **`ghcr.io/gethomepage/homepage:v2.8.0` moved to `ghcr.io/gethomepage/homepage:v2.9.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **Traefik 3.7 moved to 3.8.** Traefik 3.7 left support on 2026-11-23; 3.8.0 is the supported line. The pin moved from `3.7` to `3.8@sha256:00c9734983e7…` (the multi-arch index digest, checked against Docker Hub). Nothing in this template's Traefik configuration is on the 3.8 migration list: the changes are to the Kubernetes Gateway API and Ingress-NGINX providers, wildcard ACME hosts, BasicAuth passwords over 1024 bytes and path-sanitising edge cases. Deployment Verification runs the stack on it.

## [1.1.20] - 2026-11-24

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:649c6476d4c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.19] - 2026-11-14

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c1ea95f3b3ea…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.18] - 2026-11-13

### Changed

- **`ghcr.io/gethomepage/homepage:v2.7.0` moved to `ghcr.io/gethomepage/homepage:v2.8.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.1.17] - 2026-11-12

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:c1ea95f3b3ea…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [1.1.16] - 2026-11-07

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:2e0b81d60597…` to `sha256:bfe7ceb9f09e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.15] - 2026-11-04

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.14] - 2026-10-31

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.13] - 2026-10-27

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.12] - 2026-10-24

### Changed

- **`ghcr.io/gethomepage/homepage:v2.6.0` moved to `ghcr.io/gethomepage/homepage:v2.7.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.1.11] - 2026-10-23

### Security

- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:d406446bc05b…` to `sha256:2e0b81d60597…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.10] - 2026-10-23

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:22a759fb803a…` to `sha256:c8a121e4bb13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.9] - 2026-10-22

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:6d3e069ee484…` to `sha256:22a759fb803a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:822614ea121e…` to `sha256:d406446bc05b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.8] - 2026-10-22

### Security

- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:5291449c3df7…` to `sha256:822614ea121e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.7] - 2026-10-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:0f6150202bc1…` to `sha256:6d3e069ee484…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.6] - 2026-10-17

### Changed

- **`ghcr.io/gethomepage/homepage:v2.5.0` moved to `ghcr.io/gethomepage/homepage:v2.6.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.1.5] - 2026-10-16

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:575fa15b1350…` to `sha256:0f6150202bc1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.4] - 2026-10-11

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

### Changed

- **`ghcr.io/gethomepage/homepage:v2.4.0` moved to `ghcr.io/gethomepage/homepage:v2.5.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.1.3] - 2026-10-09

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b588cb566045…` to `sha256:575fa15b1350…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.2] - 2026-10-07

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:24841fe2de73…` to `sha256:b588cb566045…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [1.1.1] - 2026-09-28

### Security

- **The HTTPS entry point's read timeout is no longer zero.** `HOMEPAGE_READ_TIMEOUT` and
  the fleet-wide `TRAEFIK_READ_TIMEOUT` defaulted to `0s`, which tells
  Traefik to wait for a request body for ever. A request that carries a
  `Content-Length` and sends no body then holds its connection until the
  connections run out, the shape of CVE-2024-28869, which Traefik closed in
  2.11.2 by giving that timeout a default. The comment justified the zero
  with the length of the responses this stack serves; a long response is
  the write timeout's business, and that stays `0s`. The default is now
  `60s`. A slow widget backend delays the response, not the request, so Traefik's own 60 seconds is enough here.

## [1.1.0] - 2026-09-26

### Added

- **Traefik's timeouts also answer to the fleet-wide names.**
  `TRAEFIK_READ_TIMEOUT`, `TRAEFIK_WRITE_TIMEOUT` and `TRAEFIK_IDLE_TIMEOUT` now
  set the HTTPS entry point's timeouts here as in every other Traefik template
  in the fleet. When set they win; `HOMEPAGE_READ_TIMEOUT`, `HOMEPAGE_WRITE_TIMEOUT`, `HOMEPAGE_IDLE_TIMEOUT` keep working exactly as before,
  and a deployment that sets neither gets the same defaults.

## [1.0.6] - 2026-09-23

### Fixed

- **CI had never run the restore script.** The test restored with its own
  copy of the commands. The script read `DATA_PATH` and `DATA_BACKUPS_PATH`
  from the shell that ran it rather than from `.env` or the stack, so a path
  set in `.env` was not the one it listed or cleared, and it cleared with
  `rm -rf dir/*`, which leaves every dotfile of the newer state in place. It
  now takes every path and name from the running backups container, accepts
  the backup file name as an argument, starts the application again whatever
  happens, and CI runs it: a file written before a backup and deleted after it
  must be back once that backup is restored.

### Changed

- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.

## [1.0.5] - 2026-09-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1c32e7c36820…` to `sha256:24841fe2de73…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.4] - 2026-09-19

### Security

- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:365499d9dccb…` to `sha256:5291449c3df7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.3] - 2026-09-18

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f86a2cab1b5c…` to `sha256:1c32e7c36820…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:14358309a308…` to `sha256:365499d9dccb…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.2] - 2026-09-17

### Changed

- **`ghcr.io/gethomepage/homepage:v2.3.0` moved to `ghcr.io/gethomepage/homepage:v2.4.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.0.1] - 2026-09-11

### Fixed

- **The socket proxy is watched and scanned like every other pinned image.** It
  was added as a fourth image and then left out of both the daily freshness
  check and the Trivy matrix. A pin nobody watches goes stale in silence, and
  this is the one container in the stack holding the Docker socket — the last
  image that should be scanned by nobody.

  Found by the fleet conformance rule that asserts every digest-pinned image
  has a freshness job behind it. The gap was invisible from inside this
  repository, where every build was green.

## [1.0.0] - 2026-09-11

First release. A production deployment of Homepage behind Traefik, built to the
fleet standard established in
[keycloak-traefik-letsencrypt-docker-compose](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose).

### Added

- **Homepage v2.3 behind Traefik with Let's Encrypt TLS.** Four images pinned by
  `tag@sha256:<digest>` in the compose `x-images` block: the dashboard, a
  Docker socket proxy, Traefik, and a plain alpine used by both the seeding
  container and the backups sidecar.
- **Homepage never gets the Docker socket**, and there are two reasons. The
  obvious one: a container holding it has root on the host unless restricted,
  and `:ro` on the mount is cosmetic. The practical one: a direct socket mount
  *and* `no-new-privileges: true` fails with `connect EACCES`, because the
  hardening blocks the supplementary-group access needed to open the socket
  file. The advice in circulation is to drop the hardening. This keeps it and
  hands Homepage a proxy that forwards only the container endpoints with `POST`
  denied. Asserted every run: `GET /containers/json` answers 200, `POST
  /containers/<id>/restart` answers 403, and the Homepage container has no
  socket among its mounts.
- **A configuration directory that git never owns.** Homepage is configured by
  hand-written YAML, so the starting point ships as `config.example/`, a
  seeding container copies it into an empty config directory once, and the
  directory is gitignored. Without that, every `git pull` would collide with
  your edits and `update.sh` — which refuses to run over local changes — would
  refuse to run at all. CI asserts both directions: an empty directory gets
  seeded, and a second run leaves an edited file byte-for-byte alone along with
  files `config.example` has never heard of.
- **A smoke test that goes through Traefik**, not through the container's own
  loopback. See the note on host validation below: the loopback check is
  exactly the one that cannot see the most common failure.
- **The shipped configuration is parsed and served back in CI.**
  `config.example/` is the first thing a new deployment sees, and a typo in it
  is a blank dashboard for everyone who clones this. The deploy job asks
  Homepage for the services, bookmarks and widgets it parsed and checks they
  are the ones the files define.
- **A backup loop that reads its own archive back before naming it a backup**,
  an end-to-end suite that requires `services.yaml` and `settings.yaml` in the
  archive by name, a restore script, `update.sh`, `cap_drop: ALL` on every
  service, resource limits and reservations, and OpenSSF Scorecard.

### Notes

- **`HOMEPAGE_ALLOWED_HOSTS` is required since v1.0, and its failure mode hides
  behind a green health check.** The value is compared against the Host
  *header*, which carries the port whenever the port is not the scheme's
  default — so on 443 the hostname alone is right, and behind anything on
  another port it is not. When it does not match, every request is answered
  with 400 while the container reports itself healthy, because its own probe
  talks to `127.0.0.1:3000` and never sends the header. Found on this
  template's first local boot, on port 8443.
- **Homepage needs `DAC_OVERRIDE`, and nothing else.** It writes a logs
  directory inside the config directory on every start; that directory belongs
  to whichever uid owns it on the host, and the container runs as root, which
  without that capability cannot create anything inside a directory it does not
  own. The symptom is the confusing kind: the server starts, passes its own
  health check, and answers 500 to every page with `EACCES: permission denied,
  mkdir '/app/config/logs'` in its log. Found by CI on a real host; Docker
  Desktop virtualises bind-mount ownership and never shows it.
- **The seeding container hands the files to the config directory's owner.**
  The first version used `cp -a` with every capability dropped, which worked on
  the maintainer's Docker Desktop — where bind-mount ownership is virtualised —
  and failed on a real host with `Permission denied` for every file. Two
  separate things were wrong: a root process without `DAC_OVERRIDE` cannot
  write into a directory owned by someone else, and `cp -a` tries to preserve
  ownership, which needs `CHOWN`. It now copies without preserving and then
  chowns everything to whatever uid owns the directory — because files you
  cannot edit without sudo, in a directory the README calls yours, are not much
  use.
- **Homepage's container tags carry the leading `v`** (`v2.3.0`). The freshness
  check compares the git tag as it comes rather than stripping it.
- **There is no Buffering middleware, deliberately.** Traefik streams bodies
  unless one is attached; attaching it is what turns buffering on, and `0` on
  its limits means *no size ceiling*, not *off*. Measured against a response
  that takes four seconds to produce: 0.03s to the first byte without it, 4.15s
  with it.

[Unreleased]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.27...HEAD
[1.1.27]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.26...v1.1.27
[1.1.26]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.25...v1.1.26
[1.1.25]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.24...v1.1.25
[1.1.24]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.23...v1.1.24
[1.1.23]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.22...v1.1.23
[1.1.22]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.21...v1.1.22
[1.1.21]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.20...v1.1.21
[1.1.20]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.19...v1.1.20
[1.1.19]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.18...v1.1.19
[1.1.18]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.17...v1.1.18
[1.1.17]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.16...v1.1.17
[1.1.16]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.15...v1.1.16
[1.1.15]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.14...v1.1.15
[1.1.14]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.13...v1.1.14
[1.1.13]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.12...v1.1.13
[1.1.12]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.11...v1.1.12
[1.1.11]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.10...v1.1.11
[1.1.10]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.9...v1.1.10
[1.1.9]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.8...v1.1.9
[1.1.8]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.7...v1.1.8
[1.1.7]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.6...v1.1.7
[1.1.6]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.5...v1.1.6
[1.1.5]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.4...v1.1.5
[1.1.4]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.0.6...v1.1.0
[1.0.5]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.0.4...v1.0.5
[1.0.4]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/releases/tag/v1.0.1
[1.0.0]: https://github.com/heyvaldemar/homepage-traefik-letsencrypt-docker-compose/releases/tag/v1.0.0
