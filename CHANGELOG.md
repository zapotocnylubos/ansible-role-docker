# Changelog

## 1.0.3 (2026-12-20)

- Docs: an `apt upgrade` of Docker by hand past its pin is undone by the next apply only with the stacks stopped; with
  them running the apply refuses. Tests only otherwise: the move-over from Debian's `docker.io` as the refusal's
  message and the README give it, and Docker upgraded by hand past its pin. An upgrade changes nothing on a running
  host.

## 1.0.2 (2026-12-20)

- Docs: the metrics recipe gives the monitoring role its scrape target as `{name, url}`, the shape it takes. Tests
  only otherwise: the recipe's metrics endpoint, and the containers left running at the end of the tests. An upgrade
  changes nothing on a running host.

## 1.0.1 (2026-12-18)

- Docs: one wording for the size of a setup, from one server to a fleet.

## 1.0.0 (2026-12-18)

- Docker Engine, containerd and the Compose plugin from Docker's repository at exact versions, with the signing key
  shipped, on Debian 12 and 13 and Ubuntu 24.04. Raising or lowering a pin changes the release, with the stacks stopped.
- daemon.json with live-restore, log caps, no-new-privileges and address pools outside 192.168.0.0/16, written before
  Docker first starts; live-restore is turned on in a running daemon before any change, and a change that would stop
  running containers is refused, as is a new or older engine or containerd under running containers.
- Refuses to replace the distribution's docker.io; replaces another tool's source for Docker's repository.
- Renovate reads Docker's repository; CI checks every platform and architecture has the pins.
- Molecule tests of taking over a host set up by hand with a container running, the refusals, a rollback and an
  upgrade in a window, the baseline role's firewall beside this Docker, a stale source, a refused docker.io,
  idempotence and check mode.
