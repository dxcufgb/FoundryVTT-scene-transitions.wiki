# Transitions

| Transition | What it does |
|---|---|
| Fade through black | The old scene fades to black, the new one fades in. |
| Fade through white | The same through white: a flash, for magic or teleports. |
| Crossfade | The old scene fades straight into the new one. |
| Iris | A circle closes on the old scene and opens on the new one. |
| Wipe | The new scene sweeps in from the left with a soft edge. |
| Slide | The old scene slides out to the left as the new one slides in. |
| Curtain | The old scene opens like two doors onto the new one. |
| Blur | The old scene blurs away and the new one comes into focus. |
| Pixelate | The old scene breaks into blocks, the new one resolves from them. |
| Zoom | Moving forward: the old scene zooms in and fades, the new one settles in. |
| Tiles | The new scene appears tile by tile. |
| Dissolve | The new scene seeps in through drifting blobs. |
| Stairs down / Stairs up | The old scene moves up (or down) into darkness and the new one rises from the other side. |
| Stairs down: pass through | The old scene rushes towards you until it passes your point of view, revealing the new scene below. |
| Stairs up: from behind | The new scene comes from behind you, over your head, and settles into view as the old one sinks away. |
| Magic portal | A glowing portal opens in the scene: a whirlpool of violet and blue light inside, a ring of drifting magic smoke, flickering lightning and sparkles around it. You move into it, and the new scene opens out of its centre as the ring rushes past you. The vortex keeps swirling while the new scene loads. |
| Burn away | The old scene catches fire at the bottom and burns upward: a ragged glowing edge with flames, scorch marks and rising embers, the new scene showing where it has burnt through. |
| Smoke | Smoke billows up from the bottom until it fills the view, keeps drifting while the new scene loads, then clears from the middle outward. |
| Shatter | The old scene cracks like glass and breaks apart from the middle, the shards tumbling away to reveal the new scene. |
| Lightning strike | The scene darkens as a storm comes in, lightning strikes a few times, and a final strike floods everything with white light that fades onto the new scene. |
| Ink wash | Blots of the new scene bleed into the old one like ink on wet paper, with dark wet edges, until they meet. |
| Frost | Frost creeps in from the edges until the view is frozen over; cracks race out from the middle and the ice falls away to reveal the new scene. |
| Page turn | The old scene is turned like a book page from the bottom-right corner, showing its pale back and a soft shadow, uncovering the new scene. |
| Old film | The picture turns into an old film reel (sepia, grain, scratches, flicker, a jittering frame) until the frame jams and burns through; the new reel starts overexposed and settles. |
| Sandstorm | A sandstorm blows in from the side until the view is lost in sand, keeps raging while the new scene loads, then dies down over the new scene. |
| Rain on glass | Rain runs down the glass in front of the view while the old scene blurs into the new one behind it; each drop shows the scene upside down. |

Each binding also has a **duration**, an optional **title card** (the scene's name, or your own text) and an optional **sound**. The title card shows **before** (from the start, over the scene you leave), **during** (around the middle) or **after** the transition (over the new scene once it's live). Before and during never pause the transition: the text fades in and out while it plays. The sidebar and other UI stay usable during a transition.

In the pickers the transitions are listed under **Classic**, **Stairs** and **Cinematic**; transitions other modules add show under **From other modules**.

If something goes wrong during a transition (the graphics card loses the game canvas, the transition fails to start, or it runs longer than it possibly could), the transition stops and the screen is uncovered, so it never stays covered. On very large or HiDPI screens the transition is drawn at most at 4K resolution, to keep the graphics card's memory free.

## Credits

The textures of the Magic portal, Burn away, Smoke, Lightning strike and Sandstorm come from Kenney's [Particle Pack](https://kenney.nl/assets/particle-pack) (CC0). See `assets/textures/LICENSE.txt` in the repository.
