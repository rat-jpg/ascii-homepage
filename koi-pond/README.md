# koi-pond

A Chrome home page: a living koi pond drawn entirely in text characters, with a clock and four editable links.
One file (`index.html`), no dependencies, no images. It also works opened straight from disk.

## What is in the pond
- 8 koi (3 to 12 in the gear panel) that swim in long curves, keep apart from each other, and now and then rise to the surface
- lotus leaves along the edges and in a few spots, lotus flowers that bloom and close over about two minutes
- ripples from raindrops, rising koi, and your clicks (click or tap the water)
- clear water: you see the pond bed through it, bent by the ripples, with koi shadows on the bed
- a diagonal patch of sun (moonlight at night) that enters from the upper left and slowly drifts across the water
- soft leaf shadows from outside the frame that sway in the breeze
- day, night and dream (buttons at the bottom, or press T to cycle). Dream is a twilight mood: deeper greens and blues, a violet-pink light from the upper left, and little pink, lilac and aqua lights that drift and twinkle over the water. It starts in your system's light/dark setting.

## Controls
- Gear (top right): time, sunlight, leaf shadows, ripples, number of koi, lotus bloom speed, sparkle on the water, zoom (how close the view feels), character size (more characters across = finer detail; 480 is the finest)
- Links: hover a tile and click "edit", or click "+" to add one. Keys 1-4 open them.
- If the page feels slow on your computer it lowers its own detail automatically.

## Use it as your home page
Chrome -> Settings -> On startup -> Open a specific page. Use a web address (for example GitHub Pages), or `file:///path/to/index.html`.

## Make it yours
Everything is in `index.html`. The layout of leaves and flowers is `LAYOUT_LEAVES` / `LAYOUT_FLOWERS`, the fish are `KOI`, the colours are `PAL`.
Test stills: add `?theme=night|dream&skip=40` (skip = seconds the pond runs first) or `?seed=3` for a different pond.
