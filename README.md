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
- **A server that keeps everything safe.** Host with one click from the main menu, or run the included server separately.

## Install

You need Windows, KSP 1.12.5, and the same DLC and part mods as the other players. Visual mods may differ.

1. Close KSP and back up your `saves` and `GameData` folders.
2. Copy the `GameData` folder from the zip into your KSP folder.
3. Start KSP. The *Kerbal Coop* window is on the main menu.

To play over the internet, the host forwards **UDP port 7667**. Set a password first: without one, anybody who finds the address can join.
[INSTALL.txt](INSTALL.txt) explains hosting, passwords and connection problems.

## Known limits

- Strategies are disabled, and asteroids and comets are not shared.
- Quicksave and quickload are off. The server keeps its own backups.
- Reverting a flight stops being possible once it affects the company, for example by reaching a milestone.
- Damage to space center buildings is not shared.
- Traffic is not encrypted. Use a password you use nowhere else, and only join servers of people you trust.
- The server program is not signed, so Windows may show a warning.

Found a bug? [Open an issue](https://github.com/Asterobel/kerbal-multiplayer-mod/issues) and attach `KSP.log` from your KSP folder. Check it first: it can contain your
Windows username in folder paths.

---

Unofficial. Not affiliated with or endorsed by the makers or publishers of Kerbal Space Program. Contains no game files. The mod itself has no open-source
licence at this time; included third-party software is listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
