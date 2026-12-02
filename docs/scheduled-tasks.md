# Light OS — Scheduled Tasks (cron and at)

Light OS uses Slackware's `dcron`. Jobs only run while the system is up, and
in a LIVE session they disappear at reboot unless you use
[persistence](persistence.md).

## crontab

```bash
crontab -e      # edit your jobs
crontab -l      # list them
crontab -r      # remove all of them
```

Each line is: `minute hour day-of-month month day-of-week command`

```cron
# Every day at 02:30 — sync home to an external disk
30 2 * * *   rsync -a /home/guest/ /mnt/sdb1/backup/home/

# Every 15 minutes
*/15 * * * * /usr/local/bin/check-vpn.sh

# Mondays at 09:00
0 9 * * 1    /home/guest/bin/weekly-report.sh

# At every boot
@reboot      /home/guest/bin/on-boot.sh
```

Tips:

- Use full paths: cron runs with a minimal `PATH`.
- Redirect output, or it will be mailed to the local user:
  `... >> /tmp/job.log 2>&1`
- Check that the daemon is running: `pgrep -a crond`

## System-wide directories

Scripts placed in these directories run as root on the matching schedule:

```
/etc/cron.hourly/
/etc/cron.daily/
/etc/cron.weekly/
/etc/cron.monthly/
```

Make them executable: `chmod +x /etc/cron.daily/myjob`.

## at — run once, later

```bash
echo "shutdown -h now" | at 23:00
echo "/home/guest/bin/remind.sh" | at now + 30 minutes
atq             # list pending jobs
atrm 3          # remove job number 3
```

## Quick one-off timers

For a quick one-off in a terminal:

```bash
sleep 600 && notify-send "Tea is ready" &
```
