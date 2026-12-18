# Black Hole in Blender — Tivan Hajiloo

A black hole project with an animated accretion disk and camera-responsive lensing. The main showcase is the cinematic scene below.

![4K cinematic black hole render](renders/4K/Gargantua_4K_Hero.png)

## Project files

- **BlackHole_4K_Cinematic.blend** — the main cinematic 3D scene. The `renders/4K` folder contains three 3840 × 2160 renders from this scene. The saved Blender file currently opens with render resolution set to 1920 × 1080. Set it to 3840 × 2160 to render at 4K.
- **Gravity3D.blend** — the earlier 3D scene with Geometry Nodes controls. Its 1080p renders are in `renders`.
- **Gravity2D.blend** — an earlier 2D ray-mapping experiment. Its renders are in `renders/2D`.

The cinematic scene has its image resources packed into the `.blend` file. Open it in Blender 5.3 or later. Render Board history inside the file requires the Render Board add-on to view, but the scene itself opens without it.

The lensing is a visual approximation inspired by Schwarzschild optics. It is not a full general-relativistic ray tracer or a rotating Kerr black hole simulation.

Made by Tivan Hajiloo.
