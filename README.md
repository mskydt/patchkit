# patchkit

Automatic patching for Ubuntu and Debian machines, with push notifications through [Pushover](https://pushover.net).

One shared config file covers servers, LXC containers and desktops. The setup script detects the machine type and configures `unattended-upgrades` to match.

## Contents

- [Purpose](#purpose)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [How it works](#how-it-works)
- [Setup options](#setup-options)
- [Configuration](#configuration)
- [Notifications](#notifications)
- [Testing](#testing)
- [Updating and removing](#updating-and-removing)
- [Troubleshooting](#troubleshooting)
- [Security](#security)
- [Limitations](#limitations)

## Purpose

- Install updates twice a day without manual work.
- Reboot only when an update requires it, and only at a fixed time.
- Make a sound only when someone needs to act.
- Report failures that normally go unnoticed, such as broken repositories.

## Prerequisites

| Requirement | Details |
|---|---|
| Operating system | Ubuntu or Debian based, with `apt` and `systemd` |
| Access | Root or `sudo` |
| Network | The package repositories and `api.pushover.net` over HTTPS |
| Pushover | A user key and an application token |
| Git | To clone this repository |

Setup installs `unattended-upgrades` and `curl` if they are missing.

**Not supported:** Proxmox hosts (setup refuses to run) and systems without `apt`, such as Alpine.

**Time zone:** all times use the machine's own time zone. Check it with `timedatectl`, and change it if needed:

```bash
sudo timedatectl set-timezone Europe/Copenhagen
```

## Installation

1. Clone the repository:

   ```bash
   sudo apt install -y git
   sudo git clone https://github.com/mskydt/patchkit.git /opt/patchkit
   ```

2. Preview the settings. This changes nothing:

   ```bash
   sudo /opt/patchkit/patchkit-setup --dry-run
   ```

3. Install:

   ```bash
   sudo /opt/patchkit/patchkit-setup
   ```

Setup asks for the Pushover keys the first time and ends by sending a test message.

## How it works

| Time | What happens |
|---|---|
| 04:00 and 16:00 | Package lists are downloaded |
| 04:30 and 16:30 | Updates are installed, then `patchkit-notify` runs |
| 06:00 | The machine reboots, if an update requires it and automatic reboot is on |

Download and install times vary by up to 10 minutes.

If a scheduled run was missed, systemd catches up as soon as it can. Running setup can therefore start an update run right away.

Keep the schedule clear of backups. A backup that stops the machine during an update can leave packages half installed.

### Files in this repository

| File | Purpose |
|---|---|
| `patchkit.conf` | Shared settings for all machines |
| `patchkit-setup` | Applies the settings to a machine |
| `patchkit-notify` | Reads the result of each run and sends a message |

### Files on each machine

| File | Purpose |
|---|---|
| `/etc/patchkit/patchkit.conf` | Installed copy of the shared settings |
| `/etc/patchkit/secrets.conf` | Pushover keys, readable by root only |
| `/etc/patchkit/local.conf` | Exceptions for this machine, created with every setting commented out |
| `/etc/patchkit/effective.conf` | The detected type and active level, written by setup |
| `/usr/local/sbin/patchkit-notify` | Installed notification script |
| `/etc/apt/apt.conf.d/zz-patchkit` | Settings for `unattended-upgrades` |
| `/etc/systemd/system/apt-daily*.d/patchkit.conf` | Schedule and notification hook |
| `/etc/systemd/system/patchkit-boot.service` | Reports a start of the machine in test mode |
| `/var/lib/patchkit/` | Remembers what has already been reported |

## Setup options

| Option | What it does |
|---|---|
| (none) | Installs, or applies changed settings |
| `--dry-run` | Shows what would be configured, changes nothing |
| `--reset-local` | Resets this machine's own settings to the shared defaults |
| `--uninstall` | Removes patchkit's settings |
| `--help` | Shows the help page |

## Configuration

`patchkit.conf` explains every setting. The defaults are:

| Machine type | Notification level | Automatic reboot |
|---|---|---|
| Server | `changes` | Yes, 06:00 |
| LXC container | `action` | Yes, 06:00 |
| Desktop | `action` | No |

A machine with a graphical login counts as a desktop.

### Change one machine only

The first time setup runs, it creates `/etc/patchkit/local.conf` with every setting commented out.

1. Open the file:

   ```bash
   sudo nano /etc/patchkit/local.conf
   ```

2. Remove the `#` in front of a setting and change its value:

   ```bash
   REBOOT_TIME=06:30
   ```

3. Apply it:

   ```bash
   sudo /opt/patchkit/patchkit-setup
   ```

Setup prints the active exceptions under `Local exceptions`. Settings that are still commented out follow the shared `patchkit.conf`.

Setup keeps your changes in `local.conf`. To undo all of them, or to get a fresh file after new settings have been added:

```bash
sudo /opt/patchkit/patchkit-setup --reset-local
```

This saves the old file as `local.conf.bak`, creates a new one with everything commented out, and applies the shared settings. The Pushover keys are not affected.

### Which updates are installed

Set `UPDATE_SCOPE` to one of these. Each one includes the ones above it.

| Value | Installs |
|---|---|
| `default` | What the distribution selects, mainly security updates |
| `all` | Regular updates from the distribution |
| `third-party` | Updates from every other repository on the machine, such as Docker or PPAs |

With `third-party`, a vendor can release a new major version that is installed unattended. Hold back packages you want to update yourself:

```bash
sudo apt-mark hold docker-ce docker-ce-cli containerd.io
```

Use `apt-mark showhold` to list them and `apt-mark unhold` to release them. Held packages get no updates at all, including security fixes, so update them by hand.

Software installed outside `apt`, such as snaps, Flatpaks and Docker images, is not covered.

## Notifications

### Levels

Each level includes the ones above it in this table.

| Level | You are told about |
|---|---|
| `none` | Nothing |
| `errors` | Failures |
| `action` | A reboot you need to do yourself |
| `changes` | Installed updates and automatic reboots |
| `all` | Runs with nothing to update |

### Messages

| Title | Meaning | Alert |
|---|---|---|
| ✅ OK | Updates installed, or nothing to do | Silent |
| 🔄 REBOOT | Reboots by itself at the set time | Silent |
| 🔄 REBOOT NEEDED | Reboot the machine when convenient | Sound |
| ❌ FAILED | Check the machine today | Sound |

Silent messages are deleted after 7 days. An unchanged failure is repeated at most once every 24 hours.

### Examples

```
✅ server1: OK
Action: none
Updated: 3 (openssl curl libssl3t64)
```

```
🔄 desktop1: REBOOT NEEDED
Action: reboot when convenient
Updated: 2 (linux-image-generic linux-generic)
```

```
❌ container1: FAILED
Action: check today
Planned updates: 0
E: The repository 'http://... Release' does not have a Release file.
Log: journalctl -u apt-daily-upgrade
```

### Test mode

Set a date in `local.conf` to follow everything that happens on a machine, then run setup:

```bash
TEST_UNTIL=2027-01-10
```

Up to and including that day you also get these messages, all with sound:

| Title | When |
|---|---|
| ▶️ RUN STARTED | An update run begins |
| ✅ OK, 🔄 REBOOT or ❌ FAILED | Every run ends, with the full package list, updates still waiting and any planned reboot |
| 🟢 MACHINE STARTED | The machine starts, and whether patchkit planned it |

Test mode overrides the notification level and turns itself off after the date.

### What counts as a failure

- `unattended-upgrades` logs an error.
- A package repository cannot be read, after one retry.
- The update service ends with an error.
- `unattended-upgrades` has not run for 3 days.

## Testing

### Test a machine

```bash
# Send a test message
sudo patchkit-notify --test

# Show the next scheduled runs
systemctl list-timers 'apt-daily*'

# Simulate an update run without installing anything
sudo unattended-upgrade --dry-run --debug

# Start a real update run now, including the notification
sudo systemctl start apt-daily-upgrade.service
```

The last command installs updates. If one of them requires a reboot, the machine reboots at the set time.

### What has been tested

| Area | Status |
|---|---|
| Real upgrade run on Ubuntu 24.04 | Tested |
| `third-party` updates and held packages, with local test repositories | Tested |
| Every message type and notification level | Tested, with Pushover simulated |
| Repeated failures, broken repository, failed delivery | Tested, with Pushover simulated |
| Setup from a fresh clone, key entry, uninstall | Tested, with systemd simulated |
| Setup, schedule and Pushover in one LXC container | Tested |
| Test mode | Tested, with systemd and Pushover simulated |
| Virtual machines, desktops, Raspberry Pi OS | Not tested |

Try it on one unimportant machine first.

## Updating and removing

Update:

```bash
sudo git -C /opt/patchkit pull
sudo /opt/patchkit/patchkit-setup
```

The Pushover keys and `local.conf` are kept.

Remove:

```bash
sudo /opt/patchkit/patchkit-setup --uninstall
```

This removes patchkit's settings but keeps `/etc/patchkit` and the installed packages. The distribution's own update settings apply again.

## Troubleshooting

| Problem | What to do |
|---|---|
| No test message | Check the keys in `/etc/patchkit/secrets.conf`, then run setup again |
| Wrong machine type | Set `PROFILE` in `local.conf`, then run setup again |
| Setup turns automatic reboot off | `systemd-logind` does not respond. In an LXC container, enabling nesting often fixes it |
| Reboot at the wrong hour | Check the time zone with `timedatectl` |

Logs:

```bash
journalctl -u apt-daily-upgrade
sudo less /var/log/unattended-upgrades/unattended-upgrades.log
```

## Security

- The Pushover keys are stored only on each machine, never in this repository.
- The scripts run as root. Review changes before you pull them, and do not automate `git pull`.
- Never commit `secrets.conf` or `local.conf`. Both are listed in `.gitignore`.

## Limitations

- A machine that is down cannot send a message. Use an external monitor to detect that.
- Containers share the host's kernel, so kernel updates must be installed on the host.
- A reboot can interrupt running jobs, such as backups. Plan `REBOOT_TIME` around them.
