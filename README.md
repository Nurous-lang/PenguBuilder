# Pengu Builder

A quiet winter colony and penguin-builder simulation set in a snowy night scene.

## What It Is

Pengu Builder is a browser simulation inspired by calm systems-driven games. You customize a main penguin with different bodies, scarves, hats, and items while keeping a growing penguin colony, snow cover, and hearth warmth in balance.

## How It Works

- Built as a single `index.html` file using HTML5 Canvas, CSS, and plain JavaScript.
- Snowflakes fall with depth based on flake size, react to mouse movement as wind, and respect `prefers-reduced-motion`.
- Clicking the snow melts spots and lowers snow cover; `Call Snow` and `Shake Wind` shift weather conditions and form snowdrifts you can click away.
- When `Music` is toggled on, a simple winter melody plays using the Web Audio API with no external audio files.

## Winter Theme

Winter drives the core loop rather than serving as decoration: snow levels, wind gusts, cold spells, snowdrifts, and hearth warmth determine whether the colony stays steady and grows.
