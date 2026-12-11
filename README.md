# Alicerce 0.9.74 (WIP): villager companions for Enshrouded

**Alicerce** turns one of the game's own villagers into a companion that travels and fights with you.
It is a library (dependency) that I am building for my upcoming mod **"Esquecidos por Deus"**, and it is
still **work in progress**.

> The interface and messages are in **Brazilian Portuguese** for now. English is planned.

## Requirements
- **Kiln 0.2.0-dev.32.36 or newer** (older versions: no running, and companions get stuck after getting up).
- **Single player only** for now (multiplayer is not supported yet).

## Install
1. Unzip and copy the `alicerce` folder into `Enshrouded\kiln\mods\`.
2. Start the game through Kiln.

## How to use
- Go near one of the villagers who can fight (Hannah, Marianne, Gabrielle, Kaori, Gunther, Ramone, Oscar,
  Anton, Robert or Hugo) and **hold Z** to open the companion wheel. Use *Ajustes > Trocar/Chamar* to pick
  them (or type `/alicerce amigo trocar`).
- **Hold Z** for orders: follow (*Seguir*), stay (*Ficar*), come back (*Voltar*), go home (*Casa*), heal (*Curar*),
  bag (*Bolsa*), gather (*Coletar*) and settings (*Ajustes*).

## Features
- Follows you, runs, and fights enemies near you with a real combat body; gets back up ~10 s after being downed.
- **Equipment:** weapon, shield, armor and rings change their style, damage and health. Level follows yours.
- **Bag:** craft a *Companion's Backpack* (8 slots) or *Large Backpack* (16 slots, strong companions only).
- **Companion's Chest:** put food in it; companions eat from it when you are home.
- **Needs and mood:** hunger, tiredness, mood, courage and friendship, saved per world and per character.
- **Gathering:** strong companions with an axe or pickaxe in their bag hit trees and rocks near them while
  following you (the drops are yours).
- Health panel, training dummy (*Ajustes*) and UI themes. To turn on the **Crimson Skulls** theme, type
  `/alicerce tema caveiras carmesim` in chat (`/alicerce tema` lists the themes).

## Known limits (waiting on Kiln features)
- Companions cannot walk to a tree or rock yet; they only gather what is close to them while following.
- No gathering swing animation, no bow or magic styles, no attack speed changes.
- Only the 10 villagers above can fight; craftsmen cannot.

## Commands (for testing)
`/alicerce amigo seguir | ficar | voltar | casa | trocar | nivel N | estilo ...` and `/alicerce status`.
**F8** writes a marker in `kiln.log` so you can tell me when something went wrong.
Before sharing a log, check it for personal information (your name, folders). Please report bugs in this mod's
thread or on GitHub, not in Kiln's bug-reports channel, since this is not an official Kiln mod.

## Safety
This is a DLL mod (C#). Only download it from this GitHub page.

## Credits and AI notice
Made by Gaby. Code written with the help of AI (Claude). All images in the mod (UI, themes, fonts and portraits) were made with AI tools.
Thanks to the Kiln team for the VillagerCombat API and for listening to every request.

See `LICENSE.txt` for what you may and may not do with this mod.
