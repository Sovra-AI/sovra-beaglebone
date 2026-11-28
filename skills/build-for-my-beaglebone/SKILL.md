---
name: build-for-my-beaglebone
description: Use when someone wants to make a program or project run on their BeagleBone or BeagleBoard — blink a light, read a sensor, drive a motor, serve a web page — and put it on the board.
metadata:
  sovra-title: Build something for my BeagleBone
  sovra-example: Make the user lights on my BeagleBone Black blink one after another
---

# Build something for a BeagleBone

The easiest way is Sovra's **Code** workspace: on the plugin card press **Code for my
BeagleBone**, or open **Code** and pick the board. Describe what you want, check the
changes, then press **Deploy** to copy it to the board and start it. Say this first, in
one sentence, then help in chat if they'd rather stay here.

When working in chat:

1. Confirm the board answers: `ssh -o BatchMode=yes debian@<address> 'cat /proc/device-tree/model'`.
   If it doesn't, use the **Set up my BeagleBone** skill first.
2. Find the right pins from the board's own documentation on docs.beagleboard.org. The
   BeagleBone Black's headers are P8 and P9; name pins like `P9_12`. Use the board's
   current GPIO interface (libgpiod: `gpioinfo`, `gpioset`; in Python the `gpiod`
   package). Older guides use `Adafruit_BBIO` or `/sys/class/gpio`; mention that only if
   the image is old. The four user LEDs are under `/sys/class/leds/beaglebone:green:usr0..3`.
3. Write the smallest program that works, in a project folder on this computer, with a
   README saying how to run it.
4. Deploy: `ssh debian@<address> 'mkdir -p ~/sovra/<project>'`, then
   `rsync -az --delete --exclude .git ./ debian@<address>:~/sovra/<project>/`, install what
   it needs with `sudo apt-get install -y …` (ask first), and start it. For something that
   should keep running, offer a systemd service.
5. Show its first output and say how to stop it.

Treat pins, motors and power as physical: say what you will switch before running it,
and never drive a pin that might be wired to something the person hasn't described.

## Always finish with a plain message

Your last message must be words to the person, never a tool call. Say what now runs on the
board and how to see it, then list what they can do next, one short line each.
