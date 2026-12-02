<div align="center">

<a href="https://github.com/Sovra-AI/SovraHarness"><img src="https://raw.githubusercontent.com/Sovra-AI/SovraHarness/main/crates/sovra-ui/assets/branding/sovra-logo.svg" alt="Sovra logo" width="72"></a>

<h1>Sovra BeagleBone plugin</h1>

<p><strong>Build things for your BeagleBone in Sovra, put them on the board with one click, and keep it healthy.</strong></p>

<p>
  <a href="https://github.com/Sovra-AI/SovraHarness"><img alt="Official Sovra plugin" src="https://img.shields.io/badge/Sovra-official%20plugin-7c3aed"></a>
  <a href="https://github.com/Sovra-AI/sovra-beaglebone/actions/workflows/check.yml"><img alt="Checks" src="https://github.com/Sovra-AI/sovra-beaglebone/actions/workflows/check.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue"></a>
</p>

<p>
  <a href="#install">Install</a> ·
  <a href="#what-you-can-ask">What you can ask</a> ·
  <a href="#good-to-know">Good to know</a> ·
  <a href="https://github.com/Sovra-AI/SovraHarness">Get Sovra</a>
</p>

<img src=".github/readme/card.png" alt="The BeagleBone plugin's card in Sovra: what it does, and a button for a BeagleBone Black or another BeagleBoard" width="860">

</div>

An official [Sovra](https://github.com/Sovra-AI/SovraHarness) plugin for the BeagleBone Black and other BeagleBoards: BeagleBone Green, AI-64, BeaglePlay and BeagleY-AI. You say what you want in ordinary words; Sovra writes the program for the board's pins, lights and sensors, copies it over and starts it.

## Install

1. In Sovra, open **Plugins → Made by Sovra**.
2. On **BeagleBone**, answer **Which board do you have?** with one click. Sovra installs the plugin and shows the first steps.
3. Plug the board in by USB or into your network, type its password once, then press **Start developing** and say what you want, for example *“blink the user lights”*.

<p align="center">
  <img src=".github/readme/flow.png" alt="After choosing BeagleBone Black: three first steps, the board's address, and Start developing" width="860">
</p>

<p align="center"><sub>The first steps Sovra shows for a BeagleBone Black. No board was plugged in for this picture.</sub></p>

## What you can ask

Each skill also sits on Sovra's **Skills** page with a **Try the example** button.

<table>
  <tr><th align="left">Skill</th><th align="left">Say something like</th></tr>
  <tr><td><a href="skills/set-up-a-beaglebone/SKILL.md"><b>Set up my BeagleBone</b></a></td><td>“Set up the BeagleBone Black I just plugged into this computer”</td></tr>
  <tr><td><a href="skills/build-for-my-beaglebone/SKILL.md"><b>Build something for my BeagleBone</b></a></td><td>“Make the user lights on my BeagleBone Black blink one after another”</td></tr>
  <tr><td><a href="skills/check-on-my-beaglebone/SKILL.md"><b>Check on my BeagleBone</b></a></td><td>“How is my BeagleBone doing? Is anything wrong with it?”</td></tr>
  <tr><td><a href="skills/uninstall-plugin/SKILL.md"><b>Disconnect my BeagleBone</b></a></td><td>“Remove Sovra's sign-in from my BeagleBone but keep my projects”</td></tr>
</table>

## Good to know

- Sovra finds the board over the USB cable (`192.168.7.2`) or on your network (`beaglebone.local`), then sets up password-free sign-in.
- Anything that installs software or changes your computer or the board shows a card first, and nothing runs until you allow it.
- **Disconnect my BeagleBone** removes Sovra's sign-in and anything it deployed, and keeps your projects.

## License

[MIT](LICENSE).
