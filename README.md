# MakeVTuber Creator & Developer Guide

[MakeVTuber](https://makevtuber.com/) is a browser-based 2D VTuber studio built for streamers, illustrators, and Live2D riggers who want clean avatar assets without complex desktop setup.

This guide documents the practical asset preparation workflows, layer standards, and open-source local linting tools I maintain for 2D VTuber pipelines.

## Core Studio Workflows

- **2D Character Art**: Generate character artwork on a clean white background with one-click transparent cutout via [MakeVTuber](https://makevtuber.com/ai-vtuber-model).
- **4-State PNGTuber Sprites**: Build a `2x2` mouth/eye grid (talking/closed × open/blink) with OBS-ready transparent ZIP export via [PNGTuber Maker](https://makevtuber.com/pngtuber).
- **Live2D PSD Layer Splitting**: Run progressive splitting into **20+ rig-ready named layers** with occlusion inpainting and an optional hidden `Toggle_Expressions` group via [Live2D Layer Splitter](https://makevtuber.com/live2d-layer-splitter).
- **Budget & Structure Guides**: Estimate commission scope and inspect a 47-layer PSD structure reference on [VTuber Model Cost](https://makevtuber.com/vtuber-model-cost) and [Live2D PSD Guide](https://makevtuber.com/live2d-psd-guide).

## Public Reference Assets

- **1K 20-layer Sample PSD** (`CC BY-NC 4.0`, non-commercial evaluation copy with subtle skirt stamp; face and hair edges untouched): [Peternil91/makevtuber-live2d-psd-samples](https://github.com/Peternil91/makevtuber-live2d-psd-samples)
- **Developer Documentation**: [makevtuber.com/docs/langchain](https://makevtuber.com/docs/langchain)
- **Privacy Policy**: [makevtuber.com/privacy-policy](https://makevtuber.com/privacy-policy)
- **Contact**: `hello@makevtuber.com`
