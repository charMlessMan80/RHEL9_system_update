# RHEL 9 system update with Ansible

Playbook that updates the packages on a fleet of RHEL 9 hosts, sets the
highest installed kernel as the default and reboots only when needed.

> **Warning.** Tested only on an AlmaLinux 9.9 test virtual machine; it has
> never been run on RHEL 9 or on a real fleet. Validate before use.

## What the playbook does

One host at a time (`serial: 1`):

- refuses check mode and any target outside the `RedHat` family version 9;
- installs `python3-dnf-plugins-core` (for `dnf needs-restarting`) and
  `grubby` if they are missing;
- updates all packages; the exclusions in `dnf.conf` apply;
- sets the highest installed kernel as the default (`grubby --set-default`)
  if it is not already, then reads it again;
- reboots if the criterion below is true;
- checks that at the end the running kernel, the default kernel and the
  highest installed kernel are the same, and that `dnf needs-restarting -r`
  no longer asks for a reboot.

It does not modify `UPDATEDEFAULT` (`/etc/sysconfig/kernel`).

## Reboot criterion

```yaml
when: >-
  update_restart_hint.rc == 1
  or update_running_path != update_default_after.stdout
```

The host reboots, once, if `dnf needs-restarting -r` returns code 1, or if
the kernel running at the start of the play is not the default kernel read
again after correction.

## Requirements

- Targets: `RedHat` family, major version `9`.
- Privilege escalation: the install, update, `grubby` and reboot tasks use
  `become: true`.
- Modules: `ansible.builtin` only.

## Usage

```sh
ansible-playbook -i <inventory> --limit <host> -v update.yml
```

- The play targets `hosts: all`: without `--limit`, it applies to every host
  in the inventory, one at a time.
- `--check` is refused: `grubby --set-default` and the reboot cannot be
  simulated.
- If privilege escalation requires a password on the targets, add
  `--ask-become-pass` (`-K`).

## License

MIT — see the `LICENSE` file.
