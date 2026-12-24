# Kerbal Multiplayer Mod

Cooperative multiplayer for Kerbal Space Program 1.12.5, by [Asterobel](https://github.com/Asterobel). Fly, dock and run one space program together.

**[Download the latest version](https://github.com/Asterobel/kerbal-multiplayer-mod/releases/latest)**

> Early version. Back up your saves first. It has been tested with two players on one PC, including a simulated poor connection, but not yet
> over the real internet, with three or more players, or in Science and Sandbox modes.

## What you share

- **One universe and one clock.** See each other launch, meet in orbit, dock, undock, spacewalk and board.
- **One company.** Funds, science, tech, crew, contracts and milestones belong to everybody.
- **Clear control.** Each ship has one pilot. Ask for control, hand it over, or take over a ship whose pilot lost the connection.
- **Fair time warp.** One player controls warp at a time, and pilots can ask everybody to hold.
- **Shared Engineering Bay.** Work on one craft together, passing the editor back and forth.
- **Private.** Traffic is encrypted, and the password is never sent over the network.
- **No accounts.** Servers recognize your PC, so you always get your own player back.
- **A server that keeps everything safe.** Host with one click from the main menu, or run the included server separately.

## Install

You need Windows, KSP 1.12.5, the same version of this mod, and the same DLC and part mods as the other players. Visual mods may differ.

1. Download **KerbalMultiplayerSetup.exe** from the [latest release](https://github.com/Asterobel/kerbal-multiplayer-mod/releases/latest) and run it.
   Windows may say "Windows protected your PC", because the program is not signed: click *More info*, then *Run anyway*.
2. Click **Install**. It finds KSP, backs up your saves and installs the mod. If you will host, tick the box and choose a password.
3. Start KSP. The *Kerbal Coop* window is on the main menu.

### Hosting over the internet

Type a password and click *Host a game on this PC*. The mod asks your router to let friends in while you host, and closes it again when you quit. The *Operations* tab shows whether
that worked and has a button to copy your address for friends. This needs UPnP, which some routers lack or have turned off. Then turn it on
in the router's settings, or forward **UDP port 7667** to your PC by hand.

Prefer to install by hand? Copy the `GameData` folder from the zip into your KSP folder.
[INSTALL.txt](INSTALL.txt) explains hosting, passwords and connection problems.

## Known limits

- Strategies are disabled, and asteroids and comets are not shared.
- Quicksave and quickload are off. The server keeps its own backups.
- Reverting a flight stops being possible once it affects the company, for example by reaching a milestone.
- Damage to space center buildings is not shared.
- Automatic router setup has been tested against a simulated router only.
- Only join servers of people you trust. The encryption was written for this mod with a well-known library, but no outside expert has checked it.
- The programs are not signed, so Windows may show a warning. Signing needs a paid certificate.

Found a bug? [Open an issue](https://github.com/Asterobel/kerbal-multiplayer-mod/issues) and attach `KSP.log` from your KSP folder. Check it first: it can contain your
Windows username in folder paths.

---

Unofficial. Not affiliated with or endorsed by the makers or publishers of Kerbal Space Program. Contains no game files. The mod itself has no open-source
licence at this time; included third-party software is listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
