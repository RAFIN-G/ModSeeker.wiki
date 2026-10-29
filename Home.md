# ModSeeker Wiki

<img src="https://raw.githubusercontent.com/wiki/RAFIN-G/ModSeeker/assets/modseeker.png" alt="ModSeeker" width="72" height="72">

ModSeeker checks players' reported mods and launchers against your server's rules. It runs on Paper and works with the Hidder Fabric mod on players' clients.

| What do you need? | Open |
| --- | --- |
| Set up your first server | [Quick Start](https://github.com/RAFIN-G/ModSeeker/wiki/Quick-Start) |
| Choose the right downloads | [Installation and Compatibility](https://github.com/RAFIN-G/ModSeeker/wiki/Installation-and-Compatibility) |
| Block a mod or approve specific files | [Policies and Lists](https://github.com/RAFIN-G/ModSeeker/wiki/Policies-and-Lists) |
| Use the browser panel | [Web GUI](https://github.com/RAFIN-G/ModSeeker/wiki/Web-GUI) |
| Find a command or permission | [Commands and Permissions](https://github.com/RAFIN-G/ModSeeker/wiki/Commands-and-Permissions) |
| Fix a failed connection | [Troubleshooting](https://github.com/RAFIN-G/ModSeeker/wiki/Troubleshooting) |

## Choose your policy

- **Normal mode:** block selected mod IDs, including IDs declared in bundled mod JARs.
- **Advanced mode:** require every reported mod file hash to be approved.
- **Launcher verification:** optionally restrict detected launchers alongside either mod mode, or use launcher checks alone.

Start with normal mode if you only need a blacklist. Use advanced mode when you want control over approved mod files and are prepared to maintain that list after updates. See [Verification Modes](https://github.com/RAFIN-G/ModSeeker/wiki/Verification-Modes) for the settings and their effects.

## Server owners and players

Server owners install ModSeeker and manage the rules. Java players who must pass verification install the matching Hidder build, Fabric Loader and Fabric API. ModSeeker's player whitelist and optional Floodgate support provide explicit verification bypasses.

For the client installation and the data Hidder sends, see [Installation and Compatibility](https://github.com/RAFIN-G/ModSeeker/wiki/Installation-and-Compatibility) and [Security Overview](https://github.com/RAFIN-G/ModSeeker/wiki/Security-Overview).

[ModSeeker downloads](https://modrinth.com/plugin/modseeker) · [Hidder downloads](https://modrinth.com/mod/hidder) · [Source code](https://github.com/RAFIN-G/ModSeeker)
