---
name: set-up-a-beaglebone
description: Use when someone wants to set up, connect to or start using a BeagleBone Black, BeagleBone Green, BeagleBone AI-64, BeaglePlay or BeagleY-AI board — find it over USB or the network, sign in without a password and check it works.
metadata:
  sovra-title: Set up my BeagleBone
  sovra-example: Set up the BeagleBone Black I just plugged into this computer
---

# Set up a BeagleBone

Get the person from "it's plugged in" to "Sovra can reach it" with as few questions as
possible. Ask one question at a time and explain each step in plain words.

1. **Which board.** Ask which board they have only if they haven't said. If unsure, a
   BeagleBone Black is a small board with two rows of pin headers along its long sides.
2. **Find it.**
   - Plugged in by USB: the board appears as a network connection on this computer at
     `192.168.7.2` (on macOS and Windows sometimes `192.168.6.2`). Check with
     `ping -c 2 192.168.7.2`.
   - On the home network: try `ping -c 2 beaglebone.local` (BeaglePlay: `beagleplay.local`,
     BeagleY-AI: `beagley-ai.local`).
   - If neither answers, ask them to check the power light and wait a minute after power on.
3. **Sign in once.** Current Debian images use the account `debian`. Its first-boot
   password is printed in the board's quick start guide (commonly `temppwd`); the person
   types it themselves in the terminal card, never in chat. Then set up a key so later
   steps never ask:
   - Make a key if there is none: `test -f ~/.ssh/id_ed25519 || ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519`.
   - Copy it: `ssh-copy-id debian@<address>` (the person enters the password once).
   - Prove it: `ssh -o BatchMode=yes debian@<address> 'cat /proc/device-tree/model; uname -m'`.
4. **Advise on the default password.** If it still is the published default, suggest
   `passwd` on the board and explain why: anyone on the network could sign in.
5. **Finish** by telling them the address that worked and that they can now press
   **Code for my BeagleBone** on the plugin card (or open **Code** and pick their board)
   to build something and **Deploy** it.

Look up anything board-specific (pinouts, cape support, image versions) on the web from
docs.beagleboard.org instead of guessing, and say which page you used.

## Always finish with a plain message

Your last message must be words to the person, never a tool call. Say in two or three
plain sentences what you did and whether it worked, then list what they can do next, one
short line each.
