# visual-depth

A skill for AI coding agents that makes visuals look deep, lit and alive instead of flat.

It gives the agent 20 techniques, when to use each one, and what order to build in. It works for 3D models and scenes, games, animation, cartoons, demo videos and motion graphics, in any tool (Three.js, Blender, Unity, Godot, Remotion and others).

## The 20 techniques

| Stage | Techniques |
|---|---|
| Shape | Displacement mapping, fractal trees, Poisson disk sampling, SDF smooth blending |
| Light | Global illumination, soft shadows, ambient occlusion |
| Surface | Procedural textures, turbulence textures, texture splatting, edge wear, alpha masking, subsurface scattering |
| Atmosphere and motion | Planar reflections, flow map distortion, volumetric lighting, aerial perspective, particle systems, spring secondary motion |
| Final colour | Filmic tone mapping |

## Install

Put `SKILL.md` in a folder named `visual-depth` inside your agent's skills folder:

| Agent | Path |
|---|---|
| Claude Code | `~/.claude/skills/visual-depth/SKILL.md` |
| Antigravity | `~/.gemini/config/skills/visual-depth/SKILL.md` |

Then start a new chat.

## Use

Ask for something visual and name the skill:

```text
Use the visual-depth skill. Build a small Japanese ramen shop at dusk as a 3D scene in Three.js.
```

The agent plans all 20 techniques, uses the ones that fit the scene, and tells you which it skipped.
