# IRR Raid AI Config

**Adjust bot difficulty while you’re playing a raid in Incursion: Red River.**    CTRL+SHFT+G to open settings 

Start with **Recruit**, **Regular**, **Veteran**, or **Elite**, then make the raid a little easier or harder without leaving it. If you want more control, scroll down and adjust individual settings like how far bots can see, how quickly they spot you, and how soon they start aiming.

**Current version** · v0.9.0 experimental  
**Requires** · UE4SS  
**Play mode** · Tested in solo raids. Open the panel in a raid you host.

## Features

- **Live AI settings.** Stage changes, review them in amber, then click **Apply** to use them in the current raid.
- **Four preset starting points.** Choose Recruit, Regular, Veteran, or Elite and keep editing from there.
- **Stackable Fine-tune controls.** Nudge sight range, spotting time, and initial aim delay together. Each click adds another step, and you can keep adjusting after Apply.
- **Individual knobs and toggles.** Every setting has a short description. While an edit is pending, the panel shows the active value beneath it so you can compare.
- **One scrolling panel.** The window opens in the upper-left corner. **Pin & play** leaves it visible while returning control to the game.
- **Raid-start reset.** Restore the editable values captured near the start of the raid at any time.

## Installation

1. Close the game and make sure UE4SS is installed.
2. Download the release ZIP and extract it.
3. Copy the extracted `IRRRaidAIConfig` folder into your game’s UE4SS `Mods` folder. If you’re updating, replace the old copy.
4. Check that `enabled.txt` and `Scripts` are directly inside `IRRRaidAIConfig`.

From the game folder, the install should look like this:

```text
Test_C/
└── Binaries/
    └── Win64/
        └── ue4ss/
            └── Mods/
                └── IRRRaidAIConfig/
                    ├── enabled.txt
                    └── Scripts/
                        ├── main.lua
                        ├── catalog.lua
                        ├── presets.lua
                        └── settings.lua
```

On Steam, you can reach the game folder through **Library → Incursion: Red River → Manage → Browse local files**.

## Using the panel

1. Enter a solo raid and close any open inventory or other menus.
2. Press **Ctrl + Shift + G**.
3. Pick a preset, use **Fine-tune**, or scroll to a setting and drag its knob up or down.
4. Review the **amber** values, then click **Apply**. Applied values return to mint.

| Control | What it does |
| --- | --- |
| **Recruit / Regular / Veteran / Elite** | Stages a preset and replaces any previous unapplied edits. |
| **A little easier / A little harder** | Adds another fine-tuning step in that direction. |
| **Original** | Stages the values you started fine-tuning from. Click Apply to use them. |
| **Reset all** | Immediately restores the editable values captured near raid start. |
| **Pin & play** | Leaves the panel on screen and returns control to the game. Press **Ctrl + Shift + G** again to edit. |
| **Close** | Closes the panel and discards unapplied edits. |

## How Fine-tune works

**A little easier** shortens sight range and gives bots more time to spot you and start aiming. **A little harder** pushes those same settings in the opposite direction.

Each click moves the three settings by **10% of their starting values**, within their individual limits. If you start at **200 m** sight range, two easier clicks take it to **180 m**, then **160 m**. You can apply at either point and keep going. The status line tells you how many settings moved, since some may already be at their limits.

**Original** goes back to where that fine-tuning started. **Reset all** goes back to the raid’s starting values.

## What you can adjust

| Section | Examples |
| --- | --- |
| **General and search** | AI count multiplier, aggressiveness, equipment level, AI memory, search distance, and searchers per target |
| **Vision and detection** | Sight range, sight angle, time to spot, peripheral vision, footstep hearing, and sharing detections with other bots |
| **Light and lasers** | Flashlight and laser detection, report cooldowns, and laser dot sight range |
| **Aim and fire** | Head aiming, initial aim delay, aim recovery, time between shots, and full-auto behavior |
| **Misses and damage** | Deliberate miss timing and chance, plus AI, boss, and player damage multipliers |
| **Grenades and suppression** | Grenade availability, throw distances, release checks, and suppression distances |
| **Patrol, investigate, and combat** | Separate stance modifiers for vision, hearing, aim, and post-cover timing |
| **Simulation** | Read-only bot movement update rate and optimization distances |

## Current scope

- Changes apply to the **current raid**. The game’s saved difficulty presets are untouched.
- The four preset buttons use **37 values captured from the game’s built-in difficulty selections**. Other settings keep their active values until you edit them.
- Settings unavailable in the current raid are marked in the panel. If the game can’t create the knob control, the panel falls back to sliders.
- Live vision changes and resetting were exercised in solo raids. The v0.9.0 fine-tuning sequence passed simulated tests and is ready for more in-raid testing.

## Reporting a bug

Include your game build, UE4SS version, mod version, and the shortest sequence that reproduces the issue. For a UI problem, a screenshot helps. For an Apply or Reset problem, include the relevant `[IRRRaidAIConfig]` lines from `UE4SS.log`, along with the value you selected and what the panel showed after applying it.
