# Neon Magnetic Dance

A pendulum with a magnetized bob swings over a grid of fixed magnets. Magnetic forces perturb the pendulum's motion, creating chaotic, mesmerizing trajectories with glowing neon trails. Click to add/remove magnets and reshape the dance.

**Live:** https://kiloooai.github.io/neon-magnetic-dance

## Features

- **Chaotic pendulum dynamics** — Double interaction: gravity + magnetic attraction/repulsion
- **Interactive magnet grid** — Click to toggle magnets on/off; right-click clears all
- **Neon trail** — Fading history of the bob's path with color cycling
- **Full control** — Gravity, damping, magnet strength, pendulum length, trail fade, grid size, magnet polarity mode
- **Real-time physics** — Torque-based integration with configurable parameters

## Controls

| Parameter | Effect |
|-----------|--------|
| **Gravity** | Strength of downward pull |
| **Damping** | Velocity decay (air resistance) |
| **Magnet Strength** | Force magnitude between bob and grid magnets |
| **Pendulum Length** | Distance from pivot to bob |
| **Trail Fade** | How quickly old trail points fade |
| **Magnet Grid Size** | Number of magnets in the grid (3–12) |
| **Magnet Polarity** | Random / All N / All S / Checkerboard |

- **Left-click grid** — Toggle a magnet (N ↔ S)
- **Right-click canvas** — Clear all magnets
- **Pause** — Freeze simulation
- **Clear Trail** — Erase the path history
- **Reset Pendulum** — Return to initial angle and zero velocity

## Physics

The pendulum follows standard angular dynamics: `α = -(g/L)·sin(θ)`. Each grid magnet exerts an inverse-square force on the bob (treated as a magnetic monopole for toy purposes). The force vector is converted to a torque about the pivot and added to angular acceleration.

The result is a semi-chaotic system where small changes in magnet placement produce wildly different dances.

## Running

Open `index.html` directly.

```bash
npx serve .
```

MIT License.
