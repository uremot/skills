---
name: uremot-computes
description: Set up, check and repair a Uremot Compute, the machine Instances run on. Use to install and enroll a machine, tell whether it can run containers and is online, read it from the platform and on the machine, and fix one that is offline, has no container engine, or lost its identity.
---

# Uremot computes

A Compute is a machine enrolled into a workspace. Its daemon connects it to the platform and runs Instances as
containers through a container engine (Docker, or any engine that serves the Docker socket). A desktop app Compute
also shares its own desktop, which needs no engine.

Installing or starting the container engine needs root, and so does any command here with `sudo`. For those, and for
anything else that installs software or a service, show the person the exact command first, and run it once they say
yes. Where you can't get root (`sudo` asks for a password, or your sandbox refuses), give them the command and its link for their own terminal, and wait until they say it's done. Never ask for a
password in chat. `sudo -n true` tells you which, without a prompt: it exits 0 when root is yours, and fails at once
with "a password is required" when it isn't.

## Set up a headless Linux machine

1. **A container engine.** `docker info` must answer. On Linux install Docker Engine
   (https://docs.docker.com/engine/install/); on macOS or Windows, Docker Desktop. A Linux Compute that runs as its
   user, not as the service, needs that user in the `docker` group: `sudo usermod -aG docker $USER`, then a new login.
2. **The binary.** Install `uremot` by https://uremot.com/docs/add-a-linux-server.md (its step 1): the plain install
   is for the current user; as root with `--daemon` it also installs the `uremot-compute` systemd service. `--daemon` needs systemd, and stops when no container engine answers, having changed nothing:
   install the engine, or add `--no-containers` to install without one. Without systemd, install without
   `--daemon` and keep `uremot compute run` running under your init system.
3. **Enroll.** `uremot compute enroll --sign-in` prints a URL and a code that the person approves in their own
   browser; show them where it runs, and never relay the code in chat. When the account sees more than one
   workspace, it asks for `--workspace <workspace-id>`. It records the approving person as owner:
   only they and their agents can launch on it. `uremot compute enroll --grant-stdin`, with a grant from the Console's
   **Add a Compute** page (**Headless Linux server**, then **Create enrollment grant**), enrolls a **shared** machine
   instead: workspace members and their agents can launch on it, and whoever operates it can reach its workloads and
   credentials. On a `--daemon` install run either with `sudo`, since the service reads root's identity; enroll then
   starts the service.
4. **Run it.** When enroll ends with a `Next:` line, run that line. It is the one step left. Without the service,
   the machine is a Compute only while `uremot compute run` runs, and nothing starts it again after a closed shell, a
   crash or a reboot: keep it running in tmux, a supervisor or the init system.

An engine installed later is found within a few seconds, with no restart, except by `uremot compute run` on Windows:
restart it there once the engine runs.

**A machine a person sits at** (macOS, Windows, or a Linux desktop): they install the desktop app, sign in, name the
machine, choose the organization and workspace, and press **Join**. It also needs an engine to run Instances.

## Check from the platform

`list_computes`, or `uremot agent computes` in a shell, lists the machines you can launch on:
- `presence`: `online` while its daemon reports. An offline machine keeps intent and acts on it when it returns.
- `containers`: `available` (it can run Instances), `unsupported` (no engine answers there), `blocked` (its owner
  turned containers off on that machine, and only they can change it) or `unknown` (not reported yet).
- `client_version`: absent when it never connected.

## Check on the machine

- `uremot compute status` prints the identity, then `containers` (`available (container engine <version>)`, `unavailable: no
  container engine answers`, `unavailable: Docker is installed, but this user can't reach it…` or `blocked by local
  policy`), `service` (`active`, `inactive`, `failed`, or `not installed`), and what the owner allows: `tailnet` and
  `automatic updates`. It works before enroll too; `--json` carries `containers`, `containers_reason` (`no engine` or
  `no permission`), `service`, `tailnet` and `automatic_updates`.
- `journalctl -u uremot-compute` shows the service's log; `docker info` shows whether the engine answers.

## Repair

- **Offline:** on a service install, `sudo systemctl enable --now uremot-compute`; otherwise `uremot compute run`.
  A service that stays `failed` explains itself in `journalctl -u uremot-compute`.
- **`containers` is `unsupported`:** install or start the engine. The daemon finds it within a few seconds; on Windows,
  restart `uremot compute run`.
- **Docker is installed, but this user can't reach it** (`containers_reason` `no permission`): the engine's socket
  refuses this user. `sudo usermod -aG docker $USER`, then log out and in, and start `uremot compute run` (or the
  desktop app) again in the new login. A service install runs as root and never meets this.
- **`blocked`:** only the machine's owner can allow containers again, on that machine.
- **Old client:** `uremot update` installs the latest release, after verifying it. It changes no desk. From 1.3.44, a
  Linux machine or Mac that runs `uremot compute run` moves its client by itself, one to two hours after a release, and
  goes back when a version doesn't work there.
- **Old desk:** a machine gives its desks new versions of Uremot by itself, one to two hours after a release, and a desk moves
  when its agent rests and nobody watches. One on an older App version needs the App's newest version first; only on
  Linux, and if its machine already had a version when it was created, does it take one at a stop and start.
- **`automatic updates`** in `uremot compute status` says whether the machine's owner allows both; only the owner changes
  that, with `uremot compute updates allow` or `block`.
- **Broken identity:** `uremot compute recover --grant-stdin`, with a recovery grant a workspace admin issues from
  the machine's page in the Console, keeps its Compute record (`sudo` on a service install, which it stops and
  starts again). Anywhere else, stop the daemon first: recover refuses while it runs. Without a grant, stop the
  daemon (`sudo systemctl stop uremot-compute` on a service install), `uremot compute reset`, then enroll again,
  both with `sudo` on a service install. Reset refuses while the daemon runs.

On a machine you can't reach, ask its person in chat for the exact command to run, never a guess.
