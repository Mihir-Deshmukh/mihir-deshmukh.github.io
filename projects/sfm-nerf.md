---
layout: project
title: Structure from Motion (SfM) & NeRF
permalink: /projects/sfm-nerf/
code: https://github.com/Mihir-Deshmukh/SfM_NeRF
report: https://github.com/Mihir-Deshmukh/SfM_NeRF/blob/main/Report.pdf
hero_image: /assets/img/projects/sfm_ba.png
---

- Applied the chirality condition to ensure the geometric validity of triangulated points for accurate 3D reconstruction.
- Enhanced scene depth and detail by integrating additional views through Perspective-n-Points (PnP), followed by Bundle Adjustment for optimal alignment and precision of 3D points.
- Implemented Neural Radiance Fields (NeRF) to synthesize novel views of scenes from a sparse set of input images, leveraging differentiable volume rendering for photorealistic image generation.

### Pipeline Overview (from GitHub)
- Feature matching and outlier rejection using RANSAC
- Fundamental & Essential Matrix estimation
- Camera pose estimation and cheirality check via triangulation
- Perspective-n-Point (PnP) registration and Bundle Adjustment
- NeRF novel view synthesis (Phase 2)

See the full [Report.pdf](https://github.com/Mihir-Deshmukh/SfM_NeRF/blob/main/Report.pdf) for methodology and reconstruction results.
