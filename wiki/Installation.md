# Installation

You need:

- Minecraft with **Fabric Loader** 0.14.21 or newer
- **Axiom** for the same Minecraft version
- The zDspRocks4Axiom file that matches your Minecraft version (see the table)

Download it from [Modrinth](https://modrinth.com/mod/zdsprocks4axiom).

Drop the jar into your `mods` folder next to Axiom and start the game. The tool shows up in Axiom's tool bar with a rock icon (Axiom's own rock symbol). Hover it and it says *zDspRocks: Rock Formation*.

## Which file do I download?

| Minecraft | Axiom | File |
|---|---|---|
| 1.20.1 | 6.0.0 or newer | `zDspRocks4Axiom-<version>+mc1.20.1-1.21.11.jar` |
| 1.21 – 1.21.11 | 6.0.0 or newer | `zDspRocks4Axiom-<version>+mc1.20.1-1.21.11.jar` |
| 26.1 – 26.3 | 6.1.0 or newer | `zDspRocks4Axiom-<version>+mc26.1-26.3.jar` |

Yes, one file covers everything from 1.20.1 to 1.21.11. Minecraft 26.1 stopped using obfuscated names, so it needs its own build.

1.20.2 – 1.20.6 aren't supported: the last Axiom for those versions is 5.4.2, and the tool hasn't been tested on it.

Fabric API is not required.

## If the icon is a pencil

On some Axiom versions the tool can't be registered the normal way, so it falls back to Axiom's addon API. It still works, but you get the default pencil icon and no move/rotate gizmo (the keyboard controls still work). If that happens, open `logs/latest.log`, search for `zDspRocks` and send those lines in an issue.
