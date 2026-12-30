---
name: visual-depth
description: Use when making anything visual that needs depth, light or life - 3D models and scenes, game environments and assets, animation, cartoon or anime shots, demo and showcase videos, motion graphics, product renders, shaders, 2.5D illustration. Also use when a visual looks flat, hollow, plastic, fake, empty, lifeless or "not good enough", or has hard or missing shadows.
---

# Visual Depth

Good shapes still look flat without light, surface detail and motion. These 20 techniques add them. They work in any tool: Three.js, Blender, Unity, Unreal, Godot, shaders, Canvas, Remotion, After Effects.

3D scenes are the main use. For 2D and cartoon work, use the last column of the table.

## Workflow

1. **Fix the target.** Note the style (realistic, stylized, cartoon), the reference, the tool, and whether it runs live or is rendered offline. Match the reference's layout, colours and proportions first. Techniques never excuse a wrong shape.
2. **Plan all 20.** Write one line for each: where it goes in this scene, or why it does not fit. Use every one that has a natural place. Do not add a pond just to use reflections.
3. **Build in this order**, looking at a render after each stage:
   - **Shape:** 17, 1, 4, 11
   - **Light:** 16, 5, 9
   - **Surface:** 2, 13, 12, 14, 3, 15
   - **Atmosphere and motion:** 6, 7, 10, 18, 8, 19
   - **Final colour:** 20. Turn it on early, tune it last
4. **Check** with the list at the end, then report which techniques were used and which were skipped.

Short on time? Do Light first. It removes the "hollow" look faster than anything else.

## The 20 techniques

| # | Technique | Use it for | How | 2D / cartoon version |
|---|---|---|---|---|
| 1 | Displacement mapping | Ground, rock, bark, cloth, waves | Move real vertices by noise along the normal, then rebuild normals. Use a normal or bump map for tiny detail | Wobble outlines and shape edges with noise |
| 2 | Procedural textures | Wood, plaster, tiles, concrete, metal | Build colour, roughness and height from noise and patterns. Vary each plank or tile slightly | Paper grain, brush or halftone fill |
| 3 | Alpha masking | Leaves, grass, hair, fences, lace | Flat cards with a cut-out texture. Use alpha test, not blending, and mask the shadow too | Cut-out layers and mattes |
| 4 | Fractal trees | Trees, roots, coral, lightning, rivers | Recursive branches: each child shorter and thinner, with random angle. Leaves only at the tips | Same recursion drawn as strokes |
| 5 | Soft shadows | Every lit scene | Sharp at contact, blurrier with distance (PCSS, area light) | Shadow shape with a blur that grows with distance |
| 6 | Planar reflections | Water, polished floor, mirror, glossy table | Render the scene from a mirrored camera, clip below the plane, add Fresnel | Flipped, faded, slightly blurred copy |
| 7 | Flow map distortion | Water, lava, smoke, magic, flowing cloth | Push UVs along a direction map. Blend two copies half a cycle apart to hide the reset | Displace a layer with moving noise |
| 8 | Particle systems | Dust, leaves, rain, sparks, snow | Small counts, varied size and speed, hidden behind objects. Fade them out near the camera | Same, on 2-3 parallax layers |
| 9 | Ambient occlusion | Corners, under eaves, where objects touch | SSAO/GTAO or baked. It darkens ambient light, so keep it weak in direct sun | Soft dark gradient at contacts and overlaps |
| 10 | Volumetric lighting | Sun shafts, fog, headlights, stage light | Ray-march through the shadow map, or use fog volumes. Keep it subtle | Soft additive light cones |
| 11 | Poisson disk sampling | Placing grass, trees, rocks, crowds, stars | Random points with a minimum distance, so there are no clumps and no grid | Same, for dots, stars and props |
| 12 | Texture splatting | Ground, terrain, dirt on walls | Weight map blends grass, soil, moss and gravel. Break the blend edges with noise | Blend painted textures with a noisy mask |
| 13 | Turbulence textures | Clouds, marble, smoke, fire, stains | Sum of absolute noise at several scales | Same noise for skies, smoke and ink |
| 14 | Edge wear | Wood, metal, stone, props, vehicles | Find edges by curvature or distance, lighten or chip them, break up with noise. Bevel hard edges | Lighter, broken line along edges |
| 15 | Subsurface scattering | Skin, leaves, wax, curtains, food | Let light through thin parts: add warm light when the sun is behind them | Warm rim or glow on backlit thin parts |
| 16 | Global illumination | Every 3D scene | Baked lightmaps or probes for static scenes, path tracing offline, hemisphere light as the minimum. Colour must bounce | Tint shadows with nearby colours, never pure black |
| 17 | SDF smooth blending | Creatures, characters, handles, melted or organic forms, joints between parts | Build shapes as distance fields and join them with a smooth minimum, so parts flow into each other instead of poking through. Then mesh it. Small blend radius for products, large for organic | Metaball or gooey merge between shapes |
| 18 | Aerial perspective | Landscapes, cities, any wide shot | With distance, shift colour toward the sky, lower contrast and saturation. Exponential with distance, thicker near the ground. Not a flat grey fog | Paint far layers lighter, bluer and softer |
| 19 | Spring secondary motion | Hair, tails, cloth, antennas, plants, characters, cameras, UI | Main part moves first, attached parts follow on a damped spring: they lag, overshoot, settle. Add squash and stretch that keeps volume. Use a fixed time step | Same springs on layers, limbs and text |
| 20 | Filmic tone mapping | Every lit render | Light in linear HDR, then set exposure, then apply AgX or ACES once at the end. Bright areas roll off softly and do not clip to flat colour. Grade after it | Soft highlight curve and one shared colour grade. Skip it when exact flat or brand colours matter |

## What changes by project

| Making | Focus |
|---|---|
| 3D model or scene | All 20. Check from every side, not only the hero view |
| Model file (GLB, OBJ) | Shader effects do not travel inside the file. Bake them to textures, or say they exist only in the viewer |
| Game | Bake 16 and 9, use instancing for 3 and 11, add LODs, set a frame budget and measure it |
| Cartoon or anime | Keep clean shapes and flat colour areas. Use 5, 9, 10, 15 and 16 softly, with 2-3 tone steps. 18 and 19 matter most here. Skip realistic grime |
| Animation or demo video | Render offline with more samples. Use 19 so nothing stops dead. Add motion blur and eased, connected camera moves. Drive all motion from the frame number and fixed random seeds, so every render matches |
| Motion graphics or 2D | 5, 7, 8, 10, 13, 19 and parallax. Text stays readable above any effect |

## Common mistakes

| Looks wrong | Fix |
|---|---|
| Hollow, grey, no weight | Missing 16, 9 or contact shadows |
| Plastic | Roughness is the same everywhere. Vary it with 2 and add 14 |
| Parts look stuck together | Blend joints with 17, or add a real seam and bevel |
| Wide shot looks like a small toy | Add 18, and check texture scale |
| Motion looks robotic | Add 19 and offset the timing of each part |
| Burnt highlights, neon colours | Add 20, or lower exposure. Check it is not applied twice |
| Dirty | 9 or 14 too strong. Halve them |
| Foggy, washed out | 10 or bloom too strong |
| Grainy or blurry | More samples or accumulate frames. Do not hide noise under blur |
| Repeating pattern | Vary scale, rotation and tint per object |
| Leaves have boxes or halos | Alpha mask missing in the shadow pass, or edge colour not extended past the mask |
| Grass through water or floors | Exclude those areas when scattering |
| Flicker in video | Noise or random values change per frame. Fix the seed |

## Before calling it done

- Look at real renders: wide, close-up, and each side. Never judge from code alone.
- Compare with the reference next to it.
- Shadows touch their objects, nothing floats, no part is pure black or blown out.
- Image is sharp, with no grain, banding or flicker.
- For video, check frames across the full length, including the fastest move.
- Report used and skipped techniques, and anything not checked.
