# Fjord Flyer

A 3D flying game that runs in the browser. Walk around an airfield, choose one of six planes, take off from the runway and fly up a fjord, past waterfalls and above a sea of clouds.

## Play

Open `index.html` in Chrome or another modern browser. An internet connection is needed, because the page loads three.js from a CDN. There is nothing to install or build.

## Controls

| Keys | Action |
|---|---|
| `W` `A` `S` `D`, `Shift` | Walk, run |
| Mouse | Look around (click first when walking) |
| `E` | Get in or out of a plane |
| `W` / `S` | Throttle up / down |
| Arrow keys | Climb, descend, turn |
| `A` / `D` | Rudder, steering on the ground |
| `Space` | Wheel brakes |
| `F` / `G` | Flaps / landing gear |
| `R` | Move to the runway start |
| `C` / `K` / `T` | View / smoke / time of day |
| `M` | Mouse stick on or off |
| `Esc` or `P` | Menu |

Touch controls appear on phones and tablets.

## Flying modes

- **Easy** (default): the plane levels itself, holds its height, avoids stalls and helps with landing.
- **Normal**: direct control with automatic trim. Loops and rolls are possible.
- **Realistic**: no trim help.

## How it is made

Everything is in `index.html`: terrain, water, clouds, aircraft, flight physics and sound are all generated in code with [three.js](https://threejs.org), with no image or audio files.
