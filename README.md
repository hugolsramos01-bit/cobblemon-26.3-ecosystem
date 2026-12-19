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
| [Mega Showdown](https://github.com/hugolsramos01-bit/mega-showdown-26.3-fabric-port) | Mega Evolution and other battle mechanics | [1.3.1 pre-release](https://github.com/hugolsramos01-bit/mega-showdown-26.3-fabric-port/releases/tag/mega-1.3.1-26.3-dev.4-resource-candidate); Mega Evolution tested, see limitations |
| [Aventura addon](https://github.com/hugolsramos01-bit/cobblemon-aventura-26.3-public) | Sanctuaries, gyms and encounters | [0.7.0 pre-release](https://github.com/hugolsramos01-bit/cobblemon-aventura-26.3-public/releases/tag/aventura-0.7.0-26.3-dev.1) |

**Source candidate** means code can be reviewed and built; it does not mean a
published installer or finished multiplayer compatibility exists. Check each
repository for its precise dependencies, test results, license and releases.
These projects have different licenses: source availability does not imply
that every component is open source under the same terms.

## Getting started

**Want the complete adventure?** Start with the [Aventura modpack release](https://github.com/hugolsramos01-bit/aventura-modpack-26.3/releases/tag/aventura-0.7.0-26.3-public.9)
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

[**Aventura public.9**](https://github.com/hugolsramos01-bit/aventura-modpack-26.3/releases/tag/aventura-0.7.0-26.3-public.9) adds Mega sound-registration and Wishing Weald palette fixes. Public.8 fixed a raid target-selection crash in public.7. It pins 19 downloadable mods; the archive itself does not contain them. JEI is required on the client and dedicated server.

| Scenario | What has been checked |
| --- | --- |
| Installation | Prism imported public.8; its 19 installed JARs matched the manifest. The imported client connected to an offline dedicated server and received 1,559 trainers. |
| Starter and trainer | The Prism-imported public.8 client connected to an offline dedicated server and won a trainer battle with a level-100 test Pokémon. Starter selection was checked in the imported public.7 client. |
| Mega Evolution | A client GameTest with the installed public.8 JARs checked a GUI-selected Mega Evolution, a battle turn, victory and reversion. |
| Raid | Separate offline client/server processes using the exact public.8 JARs defeated a Zubat and saved a raid pouch, with a test-only client helper. |
| public.9 raid | Exact locally assembled public.9 client and server defeated Zubat and saved a raid pouch with a test helper. |
| Still to test | Physical keypress, Pokémon capture reward, authenticated multiplayer and two-player raids. |

The [local assembly guide](https://github.com/hugolsramos01-bit/aventura-modpack-26.3#local-curseforge-and-server-assembly) can create a CurseForge-format ZIP and matching server ZIP. The generated CurseForge ZIP has not yet been tested in the CurseForge app; check component redistribution terms before sharing the generated archives.

Private test packages are separate and do not automatically receive public updates. The public Cobblemon source does not contain the user's private Pokémon audio. The [optional ambience guide](https://github.com/hugolsramos01-bit/cobblemon-26.3-fabric-port/blob/fabric/26.3-cobblemon-1.8.4/docs/custom-pokemon-ambience.md) explains how to supply audio you are authorized to use.

See the [modpack's installation and test guide](https://github.com/hugolsramos01-bit/aventura-modpack-26.3) and the [archived validation history](docs/validation-history.md) for the earlier candidates and exact limits.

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

Status last reviewed: 19 December 2026.
