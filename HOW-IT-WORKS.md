# How Physarum works

This explains `index.html`. Every claim names the function or shader in that file it comes from.

## The idea

Physarum is a slime mould. It has no brain, yet it grows vein networks that connect its food. This piece imitates that with thousands of simple agents. Each agent does three things, over and over:

1. **Look.** Sample the trail at three points just ahead: straight, a bit left, a bit right.
2. **Turn.** Steer toward whichever point has the most trail. Add a small random wobble.
3. **Move and leave trail.** Step forward and add a little glowing trail at the new spot.

The trail fades and blurs over time. Agents follow trail, and trail is made by agents. A path that more agents use gets stronger, which attracts more agents. Veins appear from that loop alone. No agent knows the plan, and nothing in the code draws a network.

## What happens in every frame

`loop()` runs once per screen refresh and calls `step()` once (unless paused). `step()` does five things on the GPU, in this order:

1. **Agent update** (shader `fs-agentUpdate`). Each agent's state is one pixel in a texture: x, y, heading. The shader reads the trail at the three sensor points (`sampleTrail`). If straight ahead is strongest it does not turn. Otherwise it turns left or right by the turn rate toward the stronger side. On a tie it turns randomly. Jitter adds a random wobble to every turn. Then it moves forward by the speed and wraps around the screen edges.
2. **Copy the trail** into a second buffer (`blitFramebuffer`), so the next step can add to it without reading and writing the same texture.
3. **Deposit** (shaders `vs-deposit` and `fs-deposit`). One point is drawn per agent at its new position, added on top of the trail (`blendFunc(ONE, ONE)`). The point has a soft round edge. Its strength is the deposit setting.
4. **Decay and diffuse** (shader `fs-decay`). The trail is blurred with a 3 by 3 average, mixed with the unblurred trail by the diffuse amount, then multiplied by `1 - decay/100` so it fades.
5. **Display** (`drawDisplay`, shader `fs-display-main`). The trail value is softened with `1 - exp(-3.2 * v)`, then optionally solarized and posterized, then coloured with the chosen palette.

Then the two agent textures swap roles and the next frame starts. The trail is the only memory shared between agents. It is stored as an 8-bit texture (`makeTrailTexture`), so it cannot get brighter than full.

One consequence: the simulation takes one step per screen refresh, so on a 120 Hz screen it runs about twice as fast as on a 60 Hz one.

## What each setting does

Agent behaviour:

- **Sensor distance:** how far ahead the three sensors look.
- **Sensor angle:** how far left and right of straight ahead the side sensors point.
- **Turn rate:** how many degrees an agent turns when it steers.
- **Speed:** how far an agent moves each step.
- **Jitter:** random extra turning added every step.

Trail:

- **Decay rate:** percent of trail removed each frame.
- **Diffuse amount:** how much each frame's trail blurs into its neighbours.
- **Deposit amount:** how much trail each agent adds per step.
- **Point size:** size of the dot each agent draws.

Population:

- **Agent count:** number of agents (1,000 to 400,000, nine steps; default 50,000). Changing it restarts the simulation.
- **Starting distribution:** scatter, ring or grid. Choosing one restarts the agents.
- **Multi-species, Species ratio, Species mix:** split agents into two groups with their own trail channel. Mix sets how much each group senses and leaves the other's trail.

Look:

- **Classic veins / Firefly glow:** two bundles of the settings above (`MODE_PRESETS`). Choosing one restarts the simulation.
- **Palette, Posterize, Bands:** colour scheme and optional flat colour steps.
- **Solarize, Amount, Threshold:** reverses the brightest tones for a photographic-negative edge.

Time of day:

- **Seasons, Clock, Clock source, Day length, Structure follows the hour:** a slow change of palette, brightness and tint across a 24 hour day. With Structure on it also moves decay and diffuse.

Playback and output:

- **Pause:** stops stepping and keeps the last image on screen.
- **Drift:** lets the agent and trail settings wander slowly on their own (`makeDrift`).
- **Presets (Save, Load, Delete, Export, Import):** keeps named sets of settings in the browser.
- **Reset:** restarts the agents from the chosen starting distribution and clears the trail (`reseed`). It does not change any setting.
- **Save image, Day in one image, Start/Stop capture:** save a PNG, a strip of eight times of day, or a WebM recording.

## The three settings that matter most

The simple view shows **Sensor distance, Decay rate and Diffuse amount**, plus Reset, Save image, Start and Stop capture, and a Pause button on the canvas. Everything else is under Advanced.

How they were chosen: one setting at a time was moved from the defaults, in a headless browser using the file's own seeded test hook (`?test=1&seed=N`), and measured the image after 250 steps. Two summary numbers: coverage (share of pixels brighter than 10 percent) and fineness (edge strength relative to brightness, higher means a finer mesh). Three runs at different seeds gave the noise floor.

- **Decay rate** changed the picture most. Coverage went from 15 percent at the default to about 49 percent at decay 1, and fell to about 7 percent at decay 10. It is the "how long is the trail remembered" setting.
- **Diffuse amount** changed the mesh most. At diffuse 10 fineness rose about 90 percent over the default. At 90 it fell about 17 percent.
- **Sensor distance** is the agent-behaviour setting with the largest effect on the mesh. Fineness rose about 25 percent at distance 4 and fell about 47 percent at distance 40.

Point size, deposit and agent count also changed brightness a lot, but they mostly change how much ink there is rather than the shape of the network, so they stay under Advanced. Caveats: one seed per setting, 250 steps, 10,000 agents on a 500 by 400 field, summary statistics picked for the purpose, and only the two extreme values per setting. The three picks are a judgement from these numbers, not a statistical result.
