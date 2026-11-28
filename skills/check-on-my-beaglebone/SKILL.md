---
name: check-on-my-beaglebone
description: Use when someone asks how their BeagleBone or BeagleBoard is doing — whether it is on, too hot, short of memory or space, what is running or failing, what its logs say — or wants a program or the board restarted.
metadata:
  sovra-title: Check on my BeagleBone
  sovra-example: How is my BeagleBone doing? Is anything wrong with it?
---

# Check on a BeagleBone

Read before you change anything. Run these one at a time over
`ssh -o BatchMode=yes debian@<address>` and explain what each shows in plain words:

- Model and uptime: `cat /proc/device-tree/model; uptime`
- Temperature: `cat /sys/class/thermal/thermal_zone*/temp` (millidegrees Celsius)
- Memory and space: `free -h; df -h /`
- Failed services: `systemctl --failed --no-pager`
- Recent problems: `journalctl -p warning -n 30 --no-pager`
- What Sovra deployed: `ls ~/sovra` and, for a service, `systemctl status <name> --no-pager`

Only restart a program or the board when the person asks, and say first that a reboot
stops everything running on it for about a minute.

## Always finish with a plain message

Your last message must be words to the person, never a tool call. Say whether the board
looks healthy, name anything that needs attention, and list what they can do next.
