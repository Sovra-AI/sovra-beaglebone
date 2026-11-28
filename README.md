# Sovra BeagleBone plugin

An official [Sovra](https://github.com/Sovra-AI/SovraHarness) plugin for the
BeagleBone Black and other BeagleBoards (BeagleBone Green, AI-64, BeaglePlay,
BeagleY-AI).

## What it does

- **Set up my BeagleBone**: finds the board over USB (`192.168.7.2`) or your network
  and sets up password-free sign-in.
- **Build something for my BeagleBone**: writes a program for the board's pins,
  lights and sensors, copies it over and starts it.
- **Check on my BeagleBone**: temperature, memory, space, failing services and logs.
- **Disconnect my BeagleBone**: removes Sovra's sign-in and anything it deployed.

## Use it

1. In Sovra open **Plugins → Made by Sovra** and choose **Install** on *BeagleBone*.
2. Press **Code for my BeagleBone**. Sovra opens **Code** with a project for the board.
3. Say what you want ("blink the user lights"), check the changes, press **Deploy**.

Every command that changes your computer or the board shows a card first, and nothing
runs until you allow it.

## License

MIT. See [LICENSE](LICENSE).
