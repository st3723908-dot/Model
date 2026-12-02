# SparkBaton

An importable Roblox Tool model.

## Contents
- `SparkBaton` Tool
- `Handle` Part (required Tool handle)
- `PulseCore` and `CoreCollar` decorative parts, welded to the Handle
- `CoreLight` PointLight
- `SparkBatonServer` Script: gives the holder a 4-second WalkSpeed boost (26) with a 10-second cooldown and a character Highlight
- `SparkBatonClient` LocalScript: pulses the core visually when activated

## Install
1. Import `SparkBaton.rbxmx` into your place.
2. Move the `SparkBaton` Tool into `StarterPack` in Explorer.
3. Play-test. The Tool should appear in the player's Backpack.

The server Script controls gameplay. The LocalScript only handles local visual feedback.