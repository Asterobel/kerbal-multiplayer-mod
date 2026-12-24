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

Prefer to install by hand? Copy the `GameData` folder from the zip into your KSP folder. [INSTALL.txt](INSTALL.txt) has the details.

## Host a game

Type a password in the *Kerbal Coop* window and click **Host a game on this PC**. The password is remembered. The game runs while you have KSP open.

### Let friends in from the internet (port forwarding)

Your router blocks visitors from the internet. To host, you tell it once to pass **one port** on to your PC. Friends who only join do not need this, and
neither do friends on your own home network.

**Before you start:** use a long password that you use nowhere else, and only share it with people you trust.

1. **Find your PC's address.** Press the Windows key, type `cmd`, press Enter, type `ipconfig` and press Enter. Note two numbers:
   - **IPv4 Address**, for example `192.168.0.50`: this is your PC.
   - **Default Gateway**, for example `192.168.0.1`: this is your router.
2. **Open your router's page.** Type the Default Gateway number into your web browser and log in. The login is often on a sticker on the router.
   Some internet providers use a phone app instead.
3. **Find port forwarding.** It is often under *Advanced*, *NAT*, *Firewall*, *Gaming* or *Virtual Server*.
4. **Add this rule and save it:**

   | Setting | Value |
   |---|---|
   | Name | anything, for example `KSP` |
   | Protocol | **UDP** |
   | External port (start and end) | `7667` |
   | Internal port (start and end) | `7667` |
   | Internal IP or device | your PC's IPv4 Address |

5. **Keep your PC's address the same.** Look for *DHCP reservation*, *address reservation* or *static IP* and reserve the address for your PC. Otherwise it can
   change after a restart, and the rule then points to the wrong place.
6. **Host a game,** then send your friend your **public** address (search the web for "what is my IP") and the password in a private message.
   Turn off any VPN first.

**Not working?**

- **Test from outside.** Your friend has to try it; many routers do not let you connect to your own public address.
- **Check the protocol.** It must be UDP, not TCP.
- **Check the firewall.** Run the setup program again and tick *I will host games*.
- **Compare addresses.** If the *WAN* or *Internet* address on the router's page differs from the one the website shows, there is a second router in the way or your
  internet provider shares your address between customers. Ask the provider for a public IPv4 address, or use the way below.

**Without touching the router:** a private network app such as Tailscale or Radmin VPN also works. Everybody joins the same private network, and friends enter the address
the app shows for the host's PC. Only do this with people you trust, because it connects your PCs to each other.

**Finished playing for good?** Delete the rule. Between sessions nothing on your PC answers on that port, because the server only runs while you host.

## Known limits

- Strategies are disabled, and asteroids and comets are not shared.
- Quicksave and quickload are off. The server keeps its own backups.
- Reverting a flight stops being possible once it affects the company, for example by reaching a milestone.
- Damage to space center buildings is not shared.
- Only join servers of people you trust. The encryption was written for this mod with a well-known library, but no outside expert has checked it.
- The programs are not signed, so Windows may show a warning. Signing needs a paid certificate.

Found a bug? [Open an issue](https://github.com/Asterobel/kerbal-multiplayer-mod/issues) and attach `KSP.log` from your KSP folder. Check it first: it can contain your
Windows username in folder paths.

---

Unofficial. Not affiliated with or endorsed by the makers or publishers of Kerbal Space Program. Contains no game files. The mod itself has no open-source
licence at this time; included third-party software is listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
