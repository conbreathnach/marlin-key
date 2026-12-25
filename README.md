# Marlin Key

A neon-coast heist game in a single HTML file. Grab a briefcase, shake the police, and get the cash to the safehouse on the far side of town.

**Play it:** https://conbreathnach.github.io/marlin-key/

It needs a keyboard and mouse. To run it locally, download `index.html` and double-click it. You need to be online, because Three.js r128 loads from jsDelivr.

## Controls

| Key | Action |
| --- | --- |
| W A S D | Move or drive |
| Shift | Sprint |
| Space | Jump, or handbrake in a car |
| E | Enter or exit a car |
| Click or F | Shoot at the cursor (on foot) |
| Drag or arrow keys | Look around |
| Q / M | Change radio station / mute the radio |
| P / H | Pause / hide the controls list |
| R | Restart after WASTED or BUSTED |

## How it works

- Each briefcase is worth $5,000 and triggers two stars. The money only counts once you reach the safehouse, which also clears your heat.
- Stay out of the police sight cones on the radar for 10 seconds to drop a star.
- The longer police can see you, the higher the heat climbs. Interceptors and roadblocks arrive at three stars, and ramming at four.
- Standing still near a cruiser for 2.5 seconds gets you BUSTED.

All models, textures, music and sound effects are generated in code at runtime. There are no asset files.
