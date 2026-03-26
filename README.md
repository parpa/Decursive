# Decursive

Decursive is a World of Warcraft addon for quickly cleansing curable debuffs from friendly targets, party members, raid members, and pets.

This repository is a Turtle WoW focused maintenance branch based on the existing Decursive addon, with local compatibility and UI adjustments on top.

## Upstream

Original repository source used for this branch:

- Gitee: https://gitee.com/twow-cn/Decursive

## Current Branch Notes

This branch keeps the original Decursive workflow and UI while carrying project-specific updates.

Recent local changes include:

- Class-colored player names in the afflicted live list
- Class-colored names in the priority list and skip list
- Name color remains compatible with range fading, because range is handled by frame alpha rather than text color

Pets currently fall back to the default Decursive name color instead of using class colors.

## Main Features

- One-key decurse / cleanse workflow
- Scans target, self, party, raid, and optional pets
- Priority list support
- Skip list support
- Live afflicted list
- Range fading in the live list
- Configurable cure types and scan behavior

## Commands

- `/decursive` - run a cleanse
- `/dcrshow` - show the main Decursive window
- `/dcrhide` - hide the main Decursive window
- `/dcroption` - show or hide the options window
- `/dcrreset` - reset window positions
- `/dcrpradd` - add current target to the priority list
- `/dcrprclear` - clear the priority list
- `/dcrprshow` - show the priority list UI
- `/dcrskadd` - add current target to the skip list
- `/dcrskclear` - clear the skip list
- `/dcrskshow` - show the skip list UI

## Installation

Place the `Decursive` folder under:

`Interface/AddOns/Decursive`

Then reload the UI or restart the game.

## Notes

- The legacy project documentation is still available in [Readme.txt](./Readme.txt).
- This repository is intended for maintenance and distribution on GitHub, while acknowledging the existing Gitee source history above.
