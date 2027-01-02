<div align="center">

<h1>
<picture>
<source media="(prefers-color-scheme: dark)" srcset="docs/assets/brand/lockup.svg">
<img src="docs/assets/brand/lockup-on-light.svg" alt="Pentad Greeter" height="72">
</picture>
</h1>

**A quiet door to your desktop.**

The clock, your name, one field.<br>It looks like the Pentad lock screen and stands in front of your session.

[![License: GPL-3.0-only](https://img.shields.io/badge/license-GPL--3.0--only-869677)](LICENSE)
[![Status: experimental](https://img.shields.io/badge/status-experimental-869677)](#status)
[![greetd](https://img.shields.io/badge/login-greetd-869677)](https://sr.ht/~kennylevinsen/greetd/)

![The login screen on an emerald wallpaper: a large clock, the date, a capsule with the user name and a small dock at the bottom](docs/assets/greeter.png)

[Status](#status) · [What it does](#what-it-does) · [Try it](#try-it) · [Manual](docs/MANUAL.md) · [The family](#the-pentad-family)

</div>

## Status

> [!WARNING]
> This is an experimental prototype. Do not replace a login screen that works. Nobody has logged in to a real computer through it yet, so try it only on a virtual machine that you can throw away.

What has been checked is the real interface running against an imitation of greetd. A real password check, a real display and a real keyboard have not. The [manual](docs/MANUAL.md) lists what is proven and what is not, with the steps to go back.

## What it does

- **Shows little.** A clock, the date, who is logging in, and a dock with the session, the keyboard layout, the theme and power.
- **Leaves the password to greetd.** greetd asks the system and starts your session. Greeter only shows the questions and passes on the answers.
- **Types without a keyboard.** An on-screen keyboard with US and German layouts opens when you need it. Your real keyboard keeps working with any layout.
- **Matches your desktop.** With your administrator password, the colors and wallpaper of your desktop can be copied to the login screen, and taken back.
- **Stands alone.** It needs Python, Qt 6, greetd and Cage. It does not need Pentad, Quickshell or a running desktop.

<p align="center"><img src="docs/assets/greeter-keyboard.png" alt="The password field with the on-screen keyboard open under it, German layout chosen" width="880"></p>

The pictures come from the test setup with an invented user.

## Try it

This puts the files in a temporary folder and runs the tests. It changes nothing in your system:

```sh
git clone https://github.com/maxxxbond/pentad-greeter
cd pentad-greeter
stage="$(mktemp -d)"
DESTDIR="$stage" ./install.sh
find "$stage" -type f
PYTHONPATH=. python3 -m unittest discover -s tests -p "test_*.py"
```

To go further, read [the manual](docs/MANUAL.md) first, all of it.

## The Pentad family

<p align="center">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="docs/assets/family.png">
<img src="docs/assets/family-on-light.png" alt="The marks of the six pieces: Ring, Capture, Tools, Download, Greeter and Core" width="880">
</picture>
</p>

[Pentad](https://github.com/maxxxbond/pentad) is a desktop shell for Hyprland. These are the pieces of it that have a repository of their own. You take the one you need.

- [Ring](https://github.com/maxxxbond/pentad-ring): Your own actions in a round menu under the pointer.
- [Capture](https://github.com/maxxxbond/pentad-capture): A screenshot editor.
- [Tools](https://github.com/maxxxbond/pentad-tools): Your file tools, in a side panel or from a script.
- [Download](https://github.com/maxxxbond/pentad-downloader): Saves what a link points at. An extension for Pentad and Tools.
- **Greeter**: A login screen for greetd. Experimental.
- [Core](https://github.com/maxxxbond/pentad-core): The contracts the apps share. For developers.

The marks are cut like the Pentad mark: straight cuts, clear gaps, light from the upper left. The palest stone in each one stands for your work.

Technology should give us time back, not take it. That is the idea behind Pentad, and each piece is held to it: it does its one job and gets out of the way.

## License

[GPL-3.0-only](LICENSE). The bundled font and icons have their own licenses in [LICENSES](LICENSES).
