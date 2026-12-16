# Physarum

A slime mould simulation that runs in the browser. Tens of thousands of tiny agents leave glowing trails and steer toward each other's, and a network of veins grows with no plan. It runs on the GPU (WebGL2) and is a single HTML file with no build step and no dependencies.

Live: https://jokensho.github.io/physarum/

## Try it

Open `index.html` in a browser that supports WebGL2, or use the link above. Software rendering works but is slow.

## Controls

The standard view has three sliders and a few buttons:

- **Sensor distance**: how far ahead each agent looks for trail. Short gives a fine mesh, long a coarse one.
- **Decay rate**: how fast trails fade. Slow fade builds a dense, bright network.
- **Diffuse amount**: how much trails blur into their neighbours. Low gives thin sharp veins, high a soft web.
- **Reset** restarts the agents. **Pause** freezes the picture. **Save image** downloads a PNG. **Start capture** and **Stop capture** record the canvas into a WebM video.

**Advanced** opens the rest: agent behaviour, trail settings, population and starting distribution, a second species, colour and posterize options, a time-of-day mode, drift, and named presets that can be saved and exported.

## How it works

[HOW-IT-WORKS.md](HOW-IT-WORKS.md) explains the agent rule, what happens in every frame, and what each setting does. The page also has a deterministic test hook: open it with `?test=1&seed=7` and `window.__physarumTest` steps the simulation and reads back the picture without waiting for animation frames.

## Credit

The three-sensor agent rule follows Jeff Jones, "Characteristics of pattern formation and evolution in approximations of Physarum transport networks", Artificial Life 16(2), 2010.
