# Validation history (archived 9 December 2026)

This snapshot preserves the previous index and historical test notes. For current recommendations see the [main README](../README.md).

<div align="center">

# Cobblemon · 26.3 community ports

**A shared starting point for an experimental Fabric adventure.**

[The ports](#the-ports) · [Getting started](#getting-started) · [The adventure pack](#the-adventure-pack) · [Help improve it](#help-improve-it) · [Português](README.pt-BR.md)

</div>

> These are **unofficial community ports**, built on the work of their original
> authors. They are experimental, are not endorsed by the original teams, and
> may change or break worlds. Keep backups and test with a separate instance.

## The ports

| Project | What it adds | Current public status |
| --- | --- | --- |
| [Cobblemon](https://github.com/hugolsramos01-bit/cobblemon-26.3-fabric-port/tree/fabric/26.3-cobblemon-1.8.4) | Pokémon, battles and exploration | [1.8.4 pre-release](https://github.com/hugolsramos01-bit/cobblemon-26.3-fabric-port/releases/tag/cobblemon-1.8.4-26.3-dev.2) |
| [Asymmetric Battles API](https://github.com/hugolsramos01-bit/asymmetric-battles-26.3-port) | Battle formats used by addons | [1.5.1 pre-release](https://github.com/hugolsramos01-bit/asymmetric-battles-26.3-port/releases/tag/asymmetric-1.5.1-26.3-dev.2) |
| [Raid Dens](https://github.com/hugolsramos01-bit/cobblemon-raiddens-26.3-fabric-port) | Cooperative raid encounters | [0.14.4 pre-release](https://github.com/hugolsramos01-bit/cobblemon-raiddens-26.3-fabric-port/releases/tag/raiddens-0.14.4-26.3-dev.5) |
| [RCT API](https://github.com/hugolsramos01-bit/rctapi-26.3-fabric-port) | Trainer battle and progression API | [0.16.2 pre-release](https://github.com/hugolsramos01-bit/rctapi-26.3-fabric-port/releases/tag/rctapi-0.16.2-26.3-public.1) |
| [Radical Cobblemon Trainers](https://github.com/hugolsramos01-bit/rctmod-26.3-fabric-port) | Trainers and progression | [0.19.2 pre-release](https://github.com/hugolsramos01-bit/rctmod-26.3-fabric-port/releases/tag/rctmod-0.19.2-26.3-public.3) |
| [Mega Showdown](https://github.com/hugolsramos01-bit/mega-showdown-26.3-fabric-port) | Mega Evolution and other battle mechanics | [1.3.1 pre-release](https://github.com/hugolsramos01-bit/mega-showdown-26.3-fabric-port/releases/tag/mega-1.3.1-26.3-dev.2); offline client/server startup verified; gameplay pending |
| [Aventura addon](https://github.com/hugolsramos01-bit/cobblemon-aventura-26.3-public) | Sanctuaries, gyms and encounters | [0.7.0 pre-release](https://github.com/hugolsramos01-bit/cobblemon-aventura-26.3-public/releases/tag/aventura-0.7.0-26.3-dev.1) |

**Source candidate** means code can be reviewed and built; it does not mean a
published installer or finished multiplayer compatibility exists. Check each
repository for its precise dependencies, test results, license and releases.
These projects have different licenses: source availability does not imply
that every component is open source under the same terms.

## Getting started

**Want the complete adventure?** Start with the [Aventura modpack release](https://github.com/hugolsramos01-bit/aventura-modpack-26.3/releases/tag/aventura-0.7.0-26.3-public.8)
and its [installation guide](https://github.com/hugolsramos01-bit/aventura-modpack-26.3#install).
For a single mod, choose its release from the table above and follow its own
dependency instructions. The Aventura addon and the assembled modpack are
separate downloads.

The ports target **Minecraft Java 26.3**, **Fabric** and **Java 25**. Use the
exact loader, API and addon versions documented by the individual project.
For a server, every player and the server need matching builds; older 1.21.1
mods cannot be assumed compatible. Experimental JARs are linked above; a
fully verified public pack and complete multiplayer coverage are not yet
available. Building the sources may require local development dependencies.

The [Cobblemon port](https://github.com/hugolsramos01-bit/cobblemon-26.3-fabric-port/tree/fabric/26.3-cobblemon-1.8.4)
is the base. Raid Dens also needs the compatible Asymmetric Battles port; RCT
requires RCT API. Consult each project's README before combining versions.

## The adventure pack

Aventura is an [addon with public source](https://github.com/hugolsramos01-bit/cobblemon-aventura-26.3-public)
and an [experimental public modpack](https://github.com/hugolsramos01-bit/aventura-modpack-26.3/releases/tag/aventura-0.7.0-26.3-public.8).
The public.2 `.mrpack` pinned 19 public downloads; an external offline client joined the
exact set and loaded 1,559 trainer records. The public.2 `.mrpack` was imported
with Prism Launcher 12.0.0 and its 19 downloads matched their hashes. The
imported client joined a local offline server, received the trainer snapshot
and selected a starter. Public.3 updates RCT to fix malformed trainer ID
render crashes, verified with the pack in a separate client and server. The public.3 `.mrpack` was also imported in Prism and all 19 JARs matched
their hashes. The imported client selected a starter, started a trainer battle,
played a turn and forfeited. Trainer victories, Mega, raids and authenticated
multiplayer remain unverified in this installation. Private test packages are separate and do not
automatically include the latest public port commits.

Public.4 updates Raid Dens to dev.4. A client/dedicated-server GameTest verified
crystal entry with and without key requirements; the exact public.4 client JAR
set also connected to an external offline server. The public.4 `.mrpack` itself
has not yet been imported in a launcher, and the external check did not start a raid.

The public Cobblemon source does not include private Pokémon audio. If you
have audio you are permitted to use, the
[optional ambience guide](https://github.com/hugolsramos01-bit/cobblemon-26.3-fabric-port/blob/fabric/26.3-cobblemon-1.8.4/docs/custom-pokemon-ambience.md)
explains how to supply it yourself.

## Help improve it

Report a reproducible issue in the repository responsible for the affected
mod. Include Minecraft, Fabric, Java and exact mod versions, whether it happens
in single-player or on a dedicated server, and steps to reproduce. Attach logs
or screenshots after removing account information and private files. Use this
repository for questions spanning several ports or the future integrated pack.

Automated tests cover selected scenarios; real-player multiplayer and some
cross-mod combinations still need testing. Please distinguish a source-build
result from a test of a released artifact.

## Credits

Cobblemon is created by the [Cobblemon Team](https://gitlab.com/cable-mc/cobblemon).
Raid Dens and Asymmetric Battles are by [necro50n3 and contributors](https://github.com/necro50n3).
Radical Cobblemon Trainers and its API are by [HDainester and contributors](https://gitlab.com/srcmc/rct).
Each port retains the original project's notices; consult the individual
repositories for complete attribution and license terms.

Status last reviewed: 6 December 2026.

The public.5 pack updates Cobblemon to dev.2 to fix an owned Pokémon AI memory crash seen when starting a raid. The exact Cobblemon JAR passed a client/dedicated-server raid-start GameTest and a separate offline server startup with a similar server set using Mega Showdown dev.1 and two client-only mods. All 19 public.5 downloads passed hash verification. Importing public.5 in a launcher, completing the raid, trainer victory, Mega and authenticated multiplayer remain unverified for this exact pack.

Raid Dens dev.5 fixes a Jade provider registration crash; the public.5 pack still pins Raid Dens dev.4 and does not include Jade.

The public.6 pack now pins Raid Dens dev.5. All 19 downloads passed hash verification; completing a raid remains pending.

A disposable offline server started and stopped with the exact 17 public.6 server-supported JARs, checked against the manifest; no client connected in that check.

On 9 December 2026, Prism Launcher 12.0.0 imported public.6 into a separate instance; the 19 installed JARs matched the manifest hashes. Gameplay in that instance remains to be validated.

Public.7 marks JEI required on the server as well as the client, fixing a recipe synchronization disconnect seen in public.6. Prism imported public.7 and its 19 client JARs matched the manifest. The imported client connected to an offline server with the 18 exact server JARs, received 1,559 trainers, selected a starter and defeated a trainer with a command-created level 100 Pokémon. It entered a command-created raid arena, but the battle did not start in that automation attempt. A complete raid and Mega Evolution in this exact installed pack, as well as authenticated multiplayer, remain unverified.

In a separate development GameTest loading the 19 public.7 JARs, Mega Evolution passed through the battle GUI, a Showdown turn, victory and reversion. Another client-to-test-server check opened a Zubat den and started a raid battle by sending its challenge packet. An initial in-process run logged trainer initialization exceptions; after fixing test-only server bridge timing, the scenarios passed and 1,559 trainers registered. Another run invoked the party-send keybind release handler and opened the raid battle. This simulates that handler, not a physical keypress, and does not test raid victory or rewards. Authenticated multiplayer remains pending.

Public.8 updates Asymmetric Battles to dev.2 to fix a crash when selecting a raid move. An offline separate-process client/server test with the candidate reached raid victory and an item reward; the saved player inventory contained a raid pouch. The public.8 archive itself still needs launcher import and authenticated multiplayer testing.
