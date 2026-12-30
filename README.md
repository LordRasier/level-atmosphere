# ![Level Atmosphere · LordRasier](media/banner.webp)

<p align="center">
  <a href="level-atmosphere.zip"><strong>Skill ZIP</strong></a> · <a href="CHANGELOG.md">v1.10.0</a> · <a href="#54-techniques">54 techniques</a> · <a href="skills/level-atmosphere/references/sources.md">122 references</a>
</p>

<p align="center">
  <a href="media/farm-3d-comparison.mp4"><img src="media/harvest-farm.webp" width="100%" alt="The cube crosses the same 3D farm. The left half shows the base layout. On the right, a working mill turns above a field of wheat."></a>
</p>

**Level Atmosphere** is a Codex skill for creating and reviewing **2D and 3D game environments**. Give it a place and a moment. It works out what belongs there, who uses it and what keeps happening when the player stops.

## What changes in the scene

[Watch the cube cross the divider with sound](media/farm-3d-comparison.mp4). The jump, path and camera stay the same. Hens peck at spilled grain beside the path. A gust travels through the wheat one row at a time.

- **Start with a short brief.** A market at dawn suggests vendors unloading carts, half-open stalls and lanterns still burning. The skill infers these details from the setting.
- **Give the place an identity.** Connect a landmark to the details around it. On the farm, the turning mill, loaded cart and loose grain all point to harvest time.
- **Keep play readable.** Check foreground detail through the game camera so the player can still see the landing, the next turn and nearby hazards.
- **Refine automatically.** The first pass improves composition and craftsmanship. The second adds routines, sound and signs of use. The skill then checks the revised scene in motion.

## Mill Lights

[![Two interpretations of a mill at blue hour. The same gray cube crosses the water in both scenes.](media/mill-lights.jpg)](demo/mill-lights.html)

Download [Mill Lights](demo/mill-lights.html) and open the HTML file offline in a WebGL 2 browser. Choose **2D** or **3D**, pause at **Jump** and select **B lighting**. Move **Local lights** to see which surfaces pick up the lantern light while the left view keeps only ambient light.

**A vs B** shows two independent takes on the same brief. A used 1.9 and B used the 1.10.0 release candidate. Each scene has its own models, placement and palette. Use the lighting controls within one scene to isolate the effect of the lamps.

## Try it in your project

Extract [level-atmosphere.zip](level-atmosphere.zip) into `~/.codex/skills/` and start a new Codex session. The [skill](skills/level-atmosphere/SKILL.md) works independently of Blender and the videos.

**Create a scene**

> Use $level-atmosphere to dress a medieval market at dawn, just before opening. Keep the existing paths, collisions and camera.

**Adjust one layer**

> Use $level-atmosphere to make the dock lanterns light the planks at dusk. Keep the time of day, route, props and camera fixed. Compare the same moment with the lamps on and off.

**Review a level**

> Use $level-atmosphere to diagnose why this fishing port feels deserted during unloading. Suggest two changes I can test separately. Leave the scene untouched.

## 54 techniques

[![A harvest farm and an evening plaza, each shown from a side view and in perspective](media/four-views.webp)](media/level-atmosphere.mp4)

[Watch all four scenes with sound](media/level-atmosphere.mp4) · 32 seconds

Each technique includes a 2D example, a 3D example and a way to test one change at a time.

| Explore | Look for |
| --- | --- |
| [01–08 · Objects and traces](skills/level-atmosphere/references/techniques-01-objects.md) | Tools and wear that reveal a task |
| [09–13 · Depth and composition](skills/level-atmosphere/references/techniques-02-depth.md) | A clear route through a busy frame |
| [14–19 · Light and air](skills/level-atmosphere/references/techniques-03-light.md) | Light sources that fit the time and place |
| [20–27 · Wind and water](skills/level-atmosphere/references/techniques-04-flow.md) | A gust passing through separate rows |
| [28–33 · Weather and wildlife](skills/level-atmosphere/references/techniques-05-weather.md) | Local conditions that shape animal activity |
| [34–41 · Residents and crowds](skills/level-atmosphere/references/techniques-06-residents.md) | Routines, pauses and reactions |
| [42–48 · Environmental sound](skills/level-atmosphere/references/techniques-07-sound.md) | Sounds with a clear source and distance |
| [49–51 · Linked processes](skills/level-atmosphere/references/techniques-08-processes.md) | One event setting another in motion |
| [52–54 · Visual finish](skills/level-atmosphere/references/techniques-09-finish.md) | Ground detail, edges and material changes |

[Research sources](skills/level-atmosphere/references/sources.md) · [Review worksheet](skills/level-atmosphere/assets/worksheet.md) · [Blender source and build guide](source/README.md) · [MIT license](LICENSE)
