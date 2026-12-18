# Black Hole in Blender — Tivan Hajiloo

A 3D black hole scene with an animated accretion disk and camera-responsive gravitational lensing. Two Blender project files are included:

- **Gravity3D.blend** — the main 3D scene, built with Geometry Nodes and rendered in Cycles.
- **Gravity2D.blend** — an earlier 2D ray-mapping experiment.

The `renders` folder contains images from both versions. The 3D scene uses procedural materials and has no external image dependencies. Open the `.blend` file in Blender 5.3 or later and select the `GRAVITY` object to adjust the Geometry Nodes controls.

The lensing is a visual approximation inspired by Schwarzschild optics. It is not a full general-relativistic ray tracer or a rotating Kerr black hole simulation.

Made by Tivan Hajiloo.

![3D black hole render](renders/Black_Hole_Hero.png)
