# Computer Graphics from scratch

- **Category:** 3D Renderer
- **Language:** JavaScript (Node.js + Browser Canvas)
- **Built from:** [Build Your Own X](https://github.com/codecrafters-io/build-your-own-x) ([Build your own 3D Renderer](https://github.com/codecrafters-io/build-your-own-x#build-your-own-3d-renderer))
- **Specific Guide & Repo:** [Computer Graphics from scratch](https://www.gabrielgambetta.com/computer-graphics-from-scratch/00-introduction.html) by Gabriel Gambetta ([ggambetta/computer-graphics-from-scratch](https://github.com/ggambetta/computer-graphics-from-scratch))

## Overview
A faithful implementation of both halves of Gabriel Gambetta's *Computer Graphics from Scratch* in zero-dependency JavaScript:
1. **Part I — Raytracer:** Ambient, point, and directional lights, Phong specular reflections, shadow rays, and recursive reflection rays.
2. **Part II — Rasterizer:** 4x4 homogeneous transforms, 5-plane Sutherland-Hodgman frustum clipping, backface culling, linear edge interpolation, and `1/z` perspective-correct depth buffering.

## What I Learned
- Why shadow rays need a small minimum ray parameter offset (`t_min`) to stop spheres from casting speckled self-shadows onto their own surface from floating-point rounding.
- How 4x4 homogeneous transformation matrices pack translation, rotation, and perspective projection into a single pipeline before projecting points onto the viewport.
- Why triangles intersecting the camera's near clipping plane must be clipped and split in view space (Sutherland-Hodgman style) before dividing by `z`, otherwise vertices behind the camera invert on screen.
- Why interpolating `1/z` linearly across triangles instead of raw `z` keeps depth-buffer occlusion accurate on strongly foreshortened faces.

## How to Run
- **Node.js (headless verification + dual ASCII previews):**
  ```bash
  node main.js
  ```
- **Browser:** Open `index.html` to view the raytraced scene alongside the rotating rasterized 3D cubes.
