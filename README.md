# Shinobi Unleashed

**An unofficial Master System ROM hack of Sega's *Shinobi* by theboy181.**

Shinobi on the Master System is one of my favourite ports. Shinobi Unleashed improves its gameplay and graphics and brings it up to the quality it deserves. It is still a Master System game: every change runs on the original 8-bit hardware design. No emulator tricks are required.

**Follow the project and support it:** **[linktr.ee/theboy181](https://linktr.ee/theboy181)** · **[YouTube: @theboy181](https://www.youtube.com/@theboy181)**

![Shinobi Unleashed: The Street](screenshots/street-scroll.gif)

## Download

Get **[Shinobi-Unleashed-v1.0.bps](patch/Shinobi-Unleashed-v1.0.bps)**, or the ZIP on the [Releases](../../releases) page.

No ROM is included. You need your own copy of the original cartridge. The patch is a BPS file, so it copies the original game code from your ROM and contains none of it.

## Original vs Unleashed

Original on the left, Unleashed on the right.

**Title screen**
![Title screen, original vs Unleashed](screenshots/compare-title.png)

**The Street**
![The Street, original vs Unleashed](screenshots/compare-street.png)

**The Warehouse**
![The Warehouse, original vs Unleashed](screenshots/compare-warehouse.png)

**Black Turtle**
![Black Turtle, original vs Unleashed](screenshots/compare-black-turtle.png)

**Mandara**
![Mandara, original vs Unleashed](screenshots/compare-mandara.png)

**The Foundry**
![The Foundry, original vs Unleashed](screenshots/compare-foundry.png)

### More screenshots

| | |
|---|---|
| ![Ken Oh](screenshots/02-ken-oh.png) | ![The Pier](screenshots/03-pier.png) |
| ![The Hills](screenshots/05-hills.png) | ![The Factory](screenshots/06-factory.png) |
| ![Lobster](screenshots/08-lobster.png) | ![The Wall](screenshots/09-wall.png) |

## What's new

### Graphics
- **Parallax scrolling** throughout the game. Skylines, stars, harbours, mountains, cavern walls, factory walls, brickwork, bamboo canopies and dojo doors scroll behind the playfield at their own speed. The original background tiles still sit in front.
- **A new Street.** It has a recoloured city, a half-speed skyline and a balcony railing that characters stand behind.
- **Moving shadows** in the Foundry and the Shaft. They slide across the brickwork as the camera moves.
- **Black Turtle rebuilt.** The fight now takes place in a wider arena with a following camera, an animated harbour, sprite explosions and a full crash sequence.
- **Mandara and the other boss rooms** are redrawn, with new lighting and defeat effects.
- **Joe animated after the arcade game:** new walk, crouch and attack poses.
- **A new HUD.** It shows a hostage counter and stacked magic cards, and messages are centred.
- **Arcade-style mission and stage-clear cards.**

### Gameplay
- **Arcade-style ninja magic.** Each gold card you pick up is one charge, and you can carry up to four. Cast with **Up + 1 + 2**. Each stage's spell (Eight Hands, Lightning or Tornado) has its own effect and damage, including against bosses.
- **Less sprite flicker.** Enemy sprites are split into fewer pieces per scanline. They look the same, so less of the screen flickers.
- **Less slowdown** in many rooms, from faster scrolling and drawing code.
- **Fixes:**
  - Fast jumps no longer push Joe into walls.
  - Columns no longer get misdrawn after changing floors.
  - Blue ninjas always land on a floor.
  - The rescue messages and stage exits work in every rescue room.
- **Bonus stage polish:** new ninja entrances, score display and a PERFECT reward.

## Patching

1. Start with **Shinobi (USA, Europe, Brazil) (Rev 1)**. It must match these hashes:

   | | |
   |---|---|
   | Size | 262,144 bytes (256 KB) |
   | CRC32 | `0C6FAC4E` |
   | MD5 | `3dd2c025185e19ac9bf1ed16b695c629` |
   | SHA-1 | `7c0778c055dc9c2b0aae1d166dbdb4734e55b9d1` |

2. Apply `Shinobi-Unleashed-v1.0.bps` with [Floating IPS (Flips)](https://www.romhacking.net/utilities/1040/) or the [RHDN online patcher](https://www.romhacking.net/patch/).

3. The patched ROM is expanded to 2 MB (16 Mbit, standard Sega mapper):

   | | |
   |---|---|
   | Size | 2,097,152 bytes |
   | CRC32 | `A1C0F3A3` |
   | MD5 | `77b6f1beef74ab23c0766468b402d8aa` |
   | SHA-1 | `cc13af37c8b3af67aed5da64b1868dd110f74642` |

## Compatibility

- Tested in emulation with both PSG sound and the FM Sound Unit.
- **It has not been tested on a real console or flash cartridge yet.** Reports are welcome. Please include your console model, region and flash cart.
- Use an emulator or flash cart that supports 2 MB Master System ROMs with the standard Sega mapper.

## Support projects like this

Fan projects like Shinobi Unleashed take hundreds of hours. If you enjoyed it, please consider supporting the work: follow along, share it, or leave a tip if you can.

**[linktr.ee/theboy181](https://linktr.ee/theboy181)** · **[YouTube: @theboy181](https://www.youtube.com/@theboy181)**

## Credits

- **Shinobi Unleashed:** theboy181
- **Original game:** *Shinobi* © 1987-1988 Sega, and the Master System development team

## Legal

This is an unofficial fan project, not affiliated with or endorsed by Sega. *Shinobi* and *Master System* are trademarks of Sega Corporation. No ROM images are distributed here. The patch contains only the changes made by this project. Please use a cartridge you own.
