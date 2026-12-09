# Nano Banana 3 · Visual Perception & 3D Relighting Studio

Interactive WebGL G-buffer relighting and visual perception demo powered by **Nano Banana 3** RGB-contract prompts (no separate specialist vision models).

- **Live Demo:** https://codecoded.github.io/nano-banana-3-relighting-studio/

## Included Maps (all generated from a single photo)
1. **Camera-space 3D surface normals** (`XYZ → RGB`)
2. **Monocular first-surface depth map** (used for 36-step ray-marched shadows & 2.5D parallax)
3. **6-object zero-shot instance segmentation masks** (per-object Chrome / Neon / Gold material overrides & mask isolation)
4. **Occlusion-removed 3D surface normals** (marble sphere & glass tumbler erased in normal space to reconstruct hidden geometry behind them)
