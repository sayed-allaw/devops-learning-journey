# PT-01: Read-only access to a config file for a service user

## The task
`/opt/webapp/app.conf` was owned by root with permissions `600`, so only root could read it.
A service user called `deploy` needed to read it, but must not be able to write to it. Other users should have no access.
Rules: no `777`, and `deploy` can't be the owner.

## Setup
```bash
sudo mkdir -p /opt/webapp
echo "db_password=fake123" | sudo tee /opt/webapp/app.conf > /dev/null
sudo chmod 600 /opt/webapp/app.conf
sudo useradd -M deploy
```

## First try (failed)
I only ran `sudo chmod 640 /opt/webapp/app.conf` and tested it:
```
$ sudo -u deploy cat /opt/webapp/app.conf
cat: /opt/webapp/app.conf: Permission denied
```
640 gives read access to the group, but the file's group was still `root`, and `deploy` isn't in that group.
I also moved on without noticing the test failed. Lesson: if the check fails, the task isn't done.

## Solution
```bash
sudo groupadd dep
sudo usermod -aG dep deploy
sudo chgrp dep /opt/webapp/app.conf
sudo chmod 640 /opt/webapp/app.conf
```

## Checking it (real output)
```
$ ls -l /opt/webapp/app.conf
-rw-r----- 1 root dep 20 Nov  4 15:18 /opt/webapp/app.conf

$ sudo -u deploy cat /opt/webapp/app.conf
db_password=fake123

$ sudo -u deploy sh -c 'echo test >> /opt/webapp/app.conf'
sh: 1: cannot create /opt/webapp/app.conf: Permission denied

$ id deploy
uid=1004(deploy) gid=1004(deploy) groups=1004(deploy),1005(dep)
```
deploy can read, can't write, and others get nothing.

## Part 2: what's taking space in /var/log?
My first try was `sort -h`, which sorts smallest first, so I got the 5 smallest folders. Adding `-r` fixed it:
```
$ sudo du -h /var/log | sort -rh | head -n 5
518M    /var/log
511M    /var/log/journal/5b597ba9d306433caf5e9c4eaa746233
511M    /var/log/journal
1.2M    /var/log/installer
608K    /var/log/sysstat
```
Almost all of it is the systemd journal.

## Cleanup
```bash
sudo userdel deploy
sudo groupdel dep
sudo rm -r /opt/webapp
```
The first time I typed `/otp/webapp` and got `No such file or directory`. Read the error, fixed the path.

## What I learned
- `chmod 640` = owner read/write, group read, others nothing. It only helps if the right user is in the file's group.
- `usermod -aG` adds a user to a group without removing them from their other groups.
- `chgrp` changes which group owns a file.
- `sudo -u <user>` is a quick way to test access as another user.
- `sort -h` understands sizes like K, M, G, and `-r` reverses the order.
- `777` is never the fix.
