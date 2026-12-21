# Ansible role: docker

[![CI](https://github.com/zapotocnylubos/ansible-role-docker/actions/workflows/ci.yml/badge.svg)](https://github.com/zapotocnylubos/ansible-role-docker/actions/workflows/ci.yml)

Docker Engine from Docker's own repository, at the versions you pin, set up so that restarting or upgrading it does
not stop your containers. Use it for every host that runs containers, from one server to a fleet.

## What you get

- **Exact versions.** docker-ce, containerd and the Compose plugin are installed at the versions you pin.
  - Raising a pin upgrades and lowering it rolls back, with the stacks stopped.
  - Renovate proposes each new release as a pull request. CI checks that it exists for every platform and
    architecture.
- **Restarts that keep containers running.** With live-restore, restarting the daemon for new settings leaves
  running containers alone. The role switches live-restore on in a running daemon before it changes anything, so
  even the first apply on a host set up by hand stops nothing. It refuses what running containers would not
  survive: a daemon coming back without live-restore, or a new or older engine under them. Those wait for a
  maintenance window; see [Upgrading and rolling back](#upgrading-and-rolling-back).
- **Safe defaults** in `daemon.json`:
  - logs capped at 3 × 10 MB per container;
  - no process in a container can gain privileges through setuid;
  - networks drawn from `172.16.0.0/12`. Docker's default spills into `192.168.0.0/16`, where home networks and VPN
    routes live.
- **Docker's packages only, set up the same way on every host.**
  - Docker's signing key is shipped with the role.
  - A source for Docker's repository written by another tool is replaced, since a second one makes apt fail.
  - Debian's own `docker.io` is never removed behind your back: the role stops and says how to move over.
- Four variables. Safe to run again. Check mode reports no change on a host nobody touched.

Nobody is added to the `docker` group, which amounts to root. Admins use `sudo docker`. The role does not deploy
stacks, log in to registries, or install buildx, since a production host builds nothing.

## Requirements

- Debian 12 or 13, or Ubuntu 24.04, on amd64 or arm64.
- `python3-apt` on the host for check mode. Debian's cloud images have it.

## Install

```yaml
# requirements.yml
roles:
  - name: zapotocnylubos.docker
    src: git+https://github.com/zapotocnylubos/ansible-role-docker.git
    version: v1.0.3
```

The role needs no collection.

## Quick start

```yaml
# playbook.yml
- name: Docker hosts
  hosts: docker
  become: true
  roles:
    - zapotocnylubos.docker
```

That installs the role's pinned versions. To hold a fleet at versions of your own, set them in inventory:

```yaml
# group_vars/docker.yml
docker_version: 29.10.2-1
docker_containerd_version: 2.4.3-1
docker_compose_version: 5.8.1-1
```

## Options

| Variable                    | Default     | What it does                                                         |
| --------------------------- | ----------- | -------------------------------------------------------------------- |
| `docker_version`            | `29.10.2-1` | docker-ce and docker-ce-cli, as in Docker's repository without epoch and suffix. |
| `docker_containerd_version` | `2.4.3-1`   | containerd.io.                                                       |
| `docker_compose_version`    | `5.8.1-1`   | The Compose plugin.                                                  |
| `docker_daemon`             | `{}`        | More `daemon.json` settings, merged over the role's own.            |

The merge is recursive. Setting `log-opts: {max-size: 50m}` keeps `max-file`. A list such as
`default-address-pools` is replaced whole. The role's own settings are in [`vars/main.yml`](vars/main.yml).

## Upgrading and rolling back

A new engine or containerd release, or a rollback to an earlier one, happens in a maintenance window:

1. stop the stacks (`docker compose down` in each);
2. change the pins and apply;
3. start the stacks (`docker compose up --detach`).

With containers running, the role refuses to change the engine or containerd. Live-restore would keep them
running across the change, but their shim would be gone, so their next restart would fail, after a crash too,
until they are recreated. CI tests both. A new Compose plugin needs no window: it is only the `docker compose`
command. Renovate labels engine and containerd updates `needs-window`.

Live-restore does cover the daemon restarting on the same release: for new settings, or after a crash. Containers
keep running, and restart normally afterwards.

An `apt upgrade` by hand that moves Docker past its pin is undone by the next apply in a window: with the stacks
running it refuses, as for any change of the engine; with them stopped it installs the pinned version again. Stacks
that ran through the hand upgrade were already left on the new engine; recreating them in that window fixes them.
Unattended upgrades leave Docker alone where the baseline role is applied: it keeps Docker out of them.

## Recipes

**Allow a service to gain privileges.** A third-party image that relies on setuid (`sudo`, `su`, a setuid `ping`)
needs to opt out, in its compose file:

```yaml
security_opt:
  - no-new-privileges=false
```

**Other address pools**, if `172.16.0.0/12` clashes with a network you route to:

```yaml
docker_daemon:
  default-address-pools:
    - base: 10.200.0.0/16
      size: 24
```

**Expose the engine's metrics** to the monitoring agent on the host itself:

```yaml
docker_daemon:
  metrics-addr: 127.0.0.1:9323
```

Then have the monitoring role scrape it:

```yaml
monitoring_agent_scrape_targets:
  - name: docker
    url: http://127.0.0.1:9323/metrics
```

**With the other roles.** Apply this one after
[`zapotocnylubos.baseline`](https://github.com/zapotocnylubos/ansible-role-baseline) and before
[`zapotocnylubos.monitoring`](https://github.com/zapotocnylubos/ansible-role-monitoring):
- The baseline's firewall filters the ports Docker publishes. Declare them in `baseline_firewall_open`. CI applies
  both roles together and checks that an undeclared published port stays closed.
- The monitoring agent finds Docker by its socket when the monitoring role is applied, and then joins the `docker`
  group to read container logs and metrics. It reports a newer Docker release waiting in the repository as
  UpgradePending after a week.

## Good to know

- **Switching from Debian's `docker.io`** stops its containers, so the role leaves that to you. In a window:
  `docker ps` to note what runs, `apt-get remove docker.io containerd runc`, apply the role, then start the stacks
  again. Images and volumes in `/var/lib/docker` stay.
- **Hosts set up by hand** keep `docker0` and their existing networks on the subnets they already have. New
  networks come from the role's pool, which skips subnets already in use.
- **New log settings** apply to containers created after the change; running ones keep theirs until recreated.
- **On a new host** `daemon.json` is in place before Docker first starts, so `docker0` takes its subnet from the
  role's pool.
- **An existing `daemon.json` is replaced** by the role's settings and `docker_daemon`. Move any setting of your own,
  such as `data-root`, into `docker_daemon` first. A setting also given as a flag in a systemd drop-in for
  docker.service makes the daemon refuse to start.
- **Swarm mode** does not work with live-restore. The role is for standalone hosts and Compose.
- **AppArmor** is installed with Docker, so containers get Docker's default profile.

## Development

```sh
bin/setup                   # the pinned tools in .venv, and the collections
.venv/bin/yamllint .
.venv/bin/ansible-lint
bin/check-versions          # the pins exist for every platform and architecture
.venv/bin/molecule test     # Debian 12 and 13 and Ubuntu 24.04 containers with Docker inside: needs Docker
```

Molecule runs Docker inside Debian 12, Debian 13 and Ubuntu 24.04 containers booted with systemd. It covers:
- the pinned versions installed, with live-restore on and the `json-file` log driver;
- `no-new-privileges` by default, and a container opting out of it;
- new networks taken from the address pool, clear of `docker0`;
- a Compose stack started with `docker compose up --wait`;
- taking over a host set up by hand, with a container running and no live-restore: the container keeps running
  through the daemon's restart, and restarts normally afterwards;
- a new daemon setting, with the container still running;
- the engine's metrics on `127.0.0.1:9323`, set through `docker_daemon` as the recipe does;
- refusing a new or older engine under running containers, and a rollback and an upgrade with the stacks stopped;
- Docker upgraded by hand past its pin: the next apply refuses while the stacks run, and with them stopped installs
  the pinned version again;
- refusing to restart the daemon without live-restore under running containers, and check mode reporting what that
  refused run left behind;
- the baseline role's firewall applied beside this Docker, filtering the ports it publishes;
- a source for Docker's repository written by another tool;
- a host with Debian's `docker.io`, which the role must refuse, and the move-over its message gives: the image, the
  volume and the container from `docker.io` working on Docker's packages;
- idempotence, and check mode on new, hand-built and converged hosts;
- at the end, every container still running, never restarted by Docker and never killed for memory.

Docker inside a container needs real Docker underneath, so this runs in CI rather than on rootless Podman.

## License

MIT
