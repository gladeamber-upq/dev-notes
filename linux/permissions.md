# Linux permissions

## The three bits people forget

```bash
chmod 4755 /usr/local/bin/tool   # setuid: runs as the file owner
chmod 2755 /srv/shared           # setgid on a dir: new files inherit the group
chmod 1777 /tmp                 # sticky: only the owner can delete
```

`ls -l` shows them as `s`, `s`, `t` in the execute position.

## umask

`umask 022` means new files are `644` and directories `755` (the mask is
subtracted from `777` for dirs, `666` for files). `umask 077` gives private
files, which is what you want for anything containing a secret.

Check what a running process actually uses:

```bash
grep -i umask /proc/$(pgrep -f myapp | head -1)/status
```

## ACLs, when group membership is not enough

```bash
setfacl -m u:deploy:rx /srv/app
getfacl /srv/app
```

ACLs survive `chmod` only partially: `chmod` rewrites the mode bits and the ACL
mask follows. Prefer ACLs over adding people to groups when the access is
one-off.

## Common mistakes

| Symptom | Cause |
| --- | --- |
| `Permission denied` despite `777` | SELinux or AppArmor, check `ausearch -m avc -ts recent` |
| Script runs but cannot read its config | systemd unit has `ProtectHome=yes` |
| New files in a shared dir are `root:root` | dir missing setgid bit |
| `sudo` works, cron does not | `PATH` and environment differ, use absolute paths |

## Checking a service's view

```bash
sudo -u app -- /srv/app/app --check-config
```

Running the exact command as the exact user catches 90% of permission bugs
before they reach production.
