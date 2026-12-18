# Changelog

## Unreleased

- Docker Engine, containerd and the Compose plugin from Docker's repository at exact versions, with the signing key
  shipped, on Debian 12 and 13 and Ubuntu 24.04. Lowering a pin rolls back, on a host with nothing running.
- daemon.json with live-restore, log caps, no-new-privileges and address pools outside 192.168.0.0/16, written before
  Docker first starts; live-restore is turned on in a running daemon before any change, and a change that would stop
  running containers is refused, as is a rollback or a minor or major upgrade while containers run.
- Refuses to replace the distribution's docker.io; replaces another tool's source for Docker's repository.
- Renovate reads Docker's repository; CI checks every platform and architecture has the pins.
- Molecule tests of an upgrade and a rollback with a container running, the baseline role's firewall beside this
  Docker, a stale source, a refused docker.io, idempotence and check mode.
