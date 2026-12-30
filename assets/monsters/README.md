# Monster models (low-poly, game-ready GLB)

Built in Blender (`blender/monsters/mk_monsters.py`), flat-shaded, ~50-70 KB each.
All have emissive parts so they self-light in the dark — good with the day/night cycle.

| file | look | scale (m) | notes |
|------|------|-----------|-------|
| `wisp.glb`   | floating orb, halo ring, 5 glowing tendrils | ~1.9 tall | hovers, eyes glow cyan |
| `crawler.glb`| 6-legged low beast, armoured shell, orange glow spots | ~1.0 wide × 0.85 tall | ground crawler |
| `sentinel.glb`| floating ring-eye with a segmented spine and 4 shards | ~2.6 tall | watcher / hovering enemy |

Materials are exported (Base + Emission). No rig/animations yet — animate in code
(bob, spin, tendril sway) or add an armature in Blender later.
To rebuild: `blender -b -P .../blender/monsters/mk_monsters.py`
