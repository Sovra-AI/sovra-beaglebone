---
name: uninstall-plugin
description: Use when someone wants to disconnect Sovra from their BeagleBone, remove Sovra's sign-in key or deployed projects from the board, or clean up after removing the BeagleBone plugin.
metadata:
  sovra-title: Disconnect my BeagleBone
  sovra-example: Remove Sovra's sign-in from my BeagleBone but keep my projects
---

# Disconnect a BeagleBone

Ask what they want to keep. Then, on the board, with their approval for each step:

1. Stop and remove services Sovra created for deployed projects
   (`systemctl list-unit-files --no-pager | grep sovra`), only those it created.
2. Remove `~/sovra/<project>` folders they don't want, one by one. Keep the rest.
3. Remove this computer's key from `~/.ssh/authorized_keys` on the board: show the line
   that matches this computer's `~/.ssh/id_ed25519.pub` and delete only that line.
4. Check sign-in now asks for a password: `ssh -o BatchMode=yes debian@<address> true`
   should fail.

If they only installed the plugin and never connected a board, they can simply confirm
**Remove** in Plugins.

## Always finish with a plain message

Your last message must be words to the person, never a tool call. Say what was removed,
what was kept, and anything still to do.
