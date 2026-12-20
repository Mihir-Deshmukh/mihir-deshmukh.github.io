---
layout: project
title: PixelFormer - Low-Latency Monocular Depth Estimation
permalink: /projects/pixelformer/
code: https://github.com/Mihir-Deshmukh/PixelFormer_efficient_attention
report: https://github.com/Mihir-Deshmukh/PixelFormer_efficient_attention/blob/main/Towards%20Low-Latency%20Monocular%20Depth%20Estimation_Report.pdf
hero_image: https://raw.githubusercontent.com/Mihir-Deshmukh/PixelFormer_efficient_attention/main/comparison.png
---

- Implemented efficient attention within the Skip Attention module to enhance the PixelFormer baseline model, resulting in a 1.24% improvement in RMSE performance.
- Achieved 3.07% decrease in inference time by optimizing FLOPs despite transitioning from 7×7 local attention to global attention.

### Key Modifications (from GitHub)
- `SAM_cosine.py`: cosine similarity window attention instead of dot-product window attention.
- `SAM_efficient.py`: Efficient Attention inside the skip attention module for global context fusion.
- `SAM_fast.py`: FAVOR+ Attention inside the skip attention module for linear-complexity global attention.

See the full [report PDF](https://github.com/Mihir-Deshmukh/PixelFormer_efficient_attention/blob/main/Towards%20Low-Latency%20Monocular%20Depth%20Estimation_Report.pdf) for quantitative benchmarks on NYU Depth V2.
