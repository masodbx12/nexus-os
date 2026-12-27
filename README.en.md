<p align="center"><img src="assets/nexus-os.png" alt="Nexus OS" width="720"></p>

<p align="center"><b>An Arabic interface that turns your PC into a console, all from the controller</b><br><a href="README.md">العربية</a></p>

## What is it?

Nexus OS is a theme and an extension for [Playnite](https://playnite.link) on Windows. It puts your games on one screen, and you browse and start them with a controller, with no mouse or keyboard.

It does not replace Windows. It is an interface that runs on top of it.

## Features

- **Your games in one place:** Steam, Epic, Xbox and Playnite's other libraries, plus the Ubisoft Connect and PS2 games on your PC.
- **All from the controller:** PlayStation and Xbox controllers, with an Arabic on-screen keyboard.
- **Leave a game and come back:** hold the touchpad button on a PlayStation controller. The system mutes the game while you are out of it.
- **Quick buttons:** R3 with another button starts a game, a program or an action you choose.
- **PS2 games continue where you stopped.**
- **Seasons:** a look of their own for Ramadan, both Eids and the Saudi National Day, and a New Year celebration.
- **Tools:** net check, free games, downloads, storage, achievements, and moving your settings to another PC.
- **Arabic and English.**

## What you need

- Windows 10 or 11
- [Playnite](https://playnite.link) version 10
- A controller. A keyboard works too

This is a personal project, tried on Windows 11 with Playnite 10.68. You may find bugs on other PCs.

## First install

The install file is not on this page, because the theme builds on another designer's work and we do not have permission to publish it. You get **Nexus-OS-Setup** from the system's owner directly, then:

1. Install Playnite, open it once, then close it.
2. Extract the whole **Nexus-OS-Setup** zip.
3. Open **Install Nexus OS.cmd** and wait until it says Done.
4. Open Playnite. In Settings, Fullscreen, choose the **Nexus OS** theme.
5. Press **F11**.

The files under [Releases](../../releases) are updates only. They do not install the system on a PC that does not have it.

## Updates

From version 123 on, the system looks for a new version every 6 hours. When it finds one, it downloads it and asks: install or later. It installs nothing without your yes.

To look yourself: Settings, System, **Look for an update**.

To install by hand: download **Nexus-OS-(version).zip** from [Releases](../../releases) into Downloads while the system is running, and it asks you. Or extract it and open **Update Nexus OS.cmd**.

Not happy with a version? In the same zip, **Go back to the version before.cmd** takes you back.

## Security and privacy

- Every update carries the owner's signature, and the system refuses a file without it.
- The update check only asks GitHub for the version number. It sends none of your data and nothing about your games.
- Some features reach other services when they need them, such as Steam and Epic for prices and pictures, and Cloudflare for the net check.

## Removing it

1. In Playnite, choose another fullscreen theme, then close it.
2. Open `%APPDATA%\Playnite` and delete the folder `Extensions\RunningGames_Coldy`, and the folder starting with `NexusOS_` inside `Themes\Fullscreen`.

Your games and library stay as they are.

## Found a problem?

Write it in [Issues](../../issues) with your version number and what you were doing. Please do not attach the problem report file here: it lists your games, and this page is open to everyone.

## Credits

- The theme is based on [PlayniteLike](https://github.com/Kosnix/PlayniteLike) by Kosnix.
- Runs inside [Playnite](https://playnite.link).
- Font: Tajawal, SIL Open Font License.
- Names of games, stores and devices belong to their owners. This is an independent project with no official link to any of them.

There is no open licence for this project at the moment.
