# Disunity Ecosystem Overview

The following is an overview of the tool and services in the Disunity ecosystem.

## Mod Format

A unified format for mods which will has semantics that cover all the needs any mod could have. The format is used by all other Disunity tools. The semantics of the format include (but are not limited to):

- General mod details
- Version information
- Dependencies
- Content types

## Exporter

A Unity Editor extension for developing and exporting mods in the Disunity format.

## Loader

The mod loader consists of two parts:

- Pre-loader:
  The Pre-loader is implemented as a Bepin patcher, similar to how Bepinex.Monomod.Loader is implemented today. It loads Preload Assemblies from a mod. Preload Assemblies are able to modify other assemblies before they are loaded into memory by the game or Runtime Assemblies. 
- Runtime Loader:
  The Runtime Loader is implemented as a Bepin plugin, similar to how Multimod is implemented today. It loads Runtime Assemblies from a mod. Runtime Assemblies are loaded after a game has started and is able to use runtime patches, detouring and otherwise be able to interact with game systems.

Both components are built upon a core that is aware of the Disunity mod format, can handle versioning, depenendencies and other rich semantics.

## Manager

The mod manager is a native desktop application built upon Electron. It is fully aware of the Disunity mod format. It can:

- Activate the managing of any installed Unity game
- Browse and show information of mods available on the store
- Download and install any available version of a mod
- Enable and disable mods with version and dependency validation
- Convey when new versions of mods are available
- Start a managed game with a set of mods

## Store

The mod store is a Django web-application where mods are able to be published, browsed, and downloaded. It supports multiple versions per-mod, reviews and ratings and other useful features. It has an API for tooling interopability, like the manager.

## Private Infrastructure

All Disunity projects are managed by a Continuous Integration pipeline where source changes result in a build of a package automatically. These builds are made available automatically as well.

The store is deployed to serverless cloud infrastructure using "infrastructure as code" in version control. This allows the store to stay up with minimum effort and maintainence.

## Public Infrastructure

A feature of the store is that mod authors can setup Continuous Integration for their own open source mods such that source code changes result in a new build automatically appearing on the store.

## Runtime Inspector

An official game-generic mod which offers a scene hierarchy and component behaviour inspector in the game during runtime. This is very useful for mod creation as you can explore game scenes and assets from inside the game.
