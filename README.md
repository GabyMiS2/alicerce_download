# Alicerce 0.9.128 (beta): villager companions for Enshrouded

**Alicerce** turns the game's own fighting villagers into companions that travel, fight and gather with you.
It is a library (dependency) that I am building for my upcoming mod **"Esquecidos por Deus"**, and it is
still in **beta**. The goal is also to support other mods that add new characters, so they can become companions too.

## Requirements
- **Kiln 0.2.0-dev.33.3 or newer** (the mod uses features added in 33.3).
- **Single player only** for now (multiplayer is not supported yet).

## Install
1. Unzip and copy the `alicerce` folder into `Enshrouded\kiln\mods\`.
2. Start the game through Kiln.

## Who can be a companion
- **Strong:** Gabrielle Fairburn, Gunther Galeforth, Anton Godwin, Robert Gibson (shield and heavy weapons, big backpack, axe and pickaxe gathering).
- **Agile:** Marianne Reed, Kaori Conway, Oscar Godwin (dual daggers, pick plants by hand).
- **Coming later:** the mages (Ramone Jones, Hannah Reed, Hugo van der Hall) and bows for the agile ones, once Kiln supports them on villagers.

## How to use
- Go near one of them and **hold Z** to open the companion wheel, then choose **Swap/Call**.
- **Main wheel:** Follow, Wait, Swap/Call, Attack (what you aim at), How they're doing, Inventory, Go home, More.
- **More:** Gather (everything around, axe, pickaxe or by hand), Hunt (the animal you aim at), Store in chests.

## Features
- Follows you, runs, and fights enemies near you with a real combat body; gets back up ~10 s after being downed.
- **Equipment:** weapon, shield, armor and rings change their style, damage and health, and show on their body.
- **Bag:** craft a *Companion's Backpack* (8 slots) or *Large Backpack* (16 slots, strong companions only).
- **Gathering:** chops trees with a real chopping swing, mines rocks, ore and clay veins, picks plants; loot goes to their bag.
- **Store in chests:** drops off what each of your nearby chests already holds.
- **Peaceful animals:** they leave them alone unless you order them to hunt.
- **Needs and friendship:** hunger, fatigue, mood, courage and 8 friendship levels, saved per world and character.
- **Companion's Chest:** put food in it; companions eat from it when you are home.
- Health panel, class portraits and UI themes (`/alicerce tema` lists them).

## Known limits (waiting on Kiln features)
- The pickaxe uses the tool's attack swing, not the mining swing.
- No bows or mages yet. Craftsmen cannot be companions.

## Commands
`/alicerce friend follow | stay | back | home | swap | attack | hunt | gather | store`, `/alicerce dummy` (training dummy) and `/alicerce status`.
**F8** writes a marker in `kiln.log` so you can tell me when something went wrong.
Before sharing a log, check it for personal information (your name, folders). Please report bugs in this mod's
thread or on GitHub, not in Kiln's bug-reports channel, since this is not an official Kiln mod.

## Safety
This is a DLL mod (C#). Only download it from this GitHub page or the mod's Nexus page.

## Credits and AI notice
Made by Gaby. Code written with the help of AI (Claude). All images in the mod (UI, themes, fonts and portraits) were made with AI tools.
Thanks to the Kiln team for the VillagerCombat API and for listening to every request.

See `LICENSE.txt` for what you may and may not do with this mod.
