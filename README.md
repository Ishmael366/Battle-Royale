# Battle Royale

A first-person networking example that integrates Unreal Engine with Haxe and demonstrates a small replicated multiplayer setup.

## Build and run

Open `BattleRoyale.uproject` in the Unreal Engine version specified by that project. Build/package through Unreal Editor or its Automation Tool.

## Project files

The actual source files, configuration, and included assets are stored in this repository. Original documentation is retained under `docs/Source-README.md` when supplied. Original license and copyright notices remain with the source.

## Required local toolchain

This is an Unreal 4.22.3/Haxe networking example. The exact original UnrealHx plugin revision is included under `Plugins/UnrealHx`, so a ZIP download contains the plugin rather than an empty submodule directory. Its original MIT license is retained.

Install the Unreal-supported native compiler for your platform, Haxe 4.0.0, `hxcpp` and `hxcs` as specified in `docs/Source-README.md`, then open `BattleRoyale.uproject` and rebuild the module when prompted. The original setup uses `haxelib install hxcpp 4.0.64` and `haxelib install hxcs 3.4.0`. Use the documented editor dedicated-server / three-player setup to test replication.

This restores the supplied dependency; it is not a successful clean compilation or multiplayer runtime test.
