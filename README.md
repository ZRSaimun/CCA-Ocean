# https://zrsaimun.github.io/CCA-Ocean

# CCA Ocean

**Planet → Ocean → Reef → Vision**

CCA Ocean is a cinematic WebGL research experience exploring the importance of our oceans, coral reef ecosystems, and AI-powered underwater vision.

The experience moves from a planet-scale view of Earth into the ocean, descends through underwater visual degradation, arrives at a coral reef, and then explains the research direction behind **CCA-Net** through interactive visualisation.

## Research anchor

**A Colour-Constancy and Boundary-Aware Multi-Task Network for Fine-Grained Underwater Coral Reef Semantic Segmentation**

**AGU26 presenter:** Md Zillur Rahman Saimon · University of Portsmouth, UK (research affiliation). [View the AGU26 iPoster](https://agu26.ipostersessions.com/default.aspx?s=D1-18-23-5C-57-10-A3-34-1C-45-A2-1E-3E-36-A0-45&guestview=true) (OS21E-VR9685).

Original AGU26 abstract byline: Md Zillur Rahman Saimon, Pravallika Kondapalli, Sourav Das Polok, Muhammad Aumlanul Abrar.

The supplied abstract describes CCA-Net as combining:

- Underwater Colour Normalization (UCN)
- SegFormer MiT-B2 backbone
- Boundary-Aware Refinement (BAR) decoder
- Hierarchical coarse segmentation supervision
- Composite Cross-Entropy, Dice, Boundary BCE and Coarse Segmentation losses

The AGU26 abstract reports **58.0% mIoU** and **82.80% pixel accuracy** on Coralscapes. The test split and matched baseline scores are not specified in the abstract.

| Published external benchmark | Pixel accuracy | mIoU |
| --- | ---: | ---: |
| SegFormer MiT-B2 | 80.90% | 54.68% |
| UNet++ (ResNet50) | 75.59% | 42.91% |
| DeepLabV3+ (ResNet50) | 78.17% | 45.72% |

Source: [Sauder et al. (2025), Table 2](https://openaccess.thecvf.com/content/ICCV2025W/CVAUI%20%26%20AAMVEM/papers/Sauder_The_Coralscapes_Dataset_Semantic_Scene_Understanding_in_Coral_Reefs_ICCVW_2025_paper.pdf#page=5). Their test set holds out 392 images from five reef sites. These numbers are context, not a matched comparison with CCA-Net.

**Proposed tests:** isolate the boundary module with a matched ablation and boundary F1, report rare-class IoU and sample counts, and measure transfer on a reef survey outside training.

The site treats these research elements carefully: interactive graphics are explanatory visualisations, not claims of live model inference.

## Experience

- Real-time Three.js/WebGL scene
- Cinematic rotating Earth and orbital introduction
- Ocean-surface transition and simulated underwater descent
- Procedural coral reef environment
- Underwater particles and depth atmosphere
- Interactive colour-normalisation comparison
- Stylised semantic segmentation overlay
- CCA-Net research pipeline visualisation
- Responsive design and reduced-motion support
- Optional ambient audio; no autoplay

## Run locally

This first release is intentionally build-free. Serve the repository with any static HTTP server and open `index.html`.

## GitHub Pages

The site is designed to deploy directly from the repository root on the `main` branch through GitHub Pages.

---

CCA Ocean is a visual research project about **observation and understanding**. It does not claim that computer vision directly stops bleaching, pollution or climate change; it explores how better underwater image interpretation can support reef monitoring and analysis.


## Advanced experience architecture

The current experience combines:

- GPU shader-driven ocean waves with view-dependent Fresnel colour
- animated caustics, volumetric light shafts, marine snow and directional currents
- adaptive Cinematic / Balanced / Efficient rendering quality
- state-aware surface-to-underwater fog, exposure, post-processing and opt-in audio
- HDR-style bloom post-processing through Three.js EffectComposer
- multi-form procedural reef biome with branching, massive and plate coral forms, rocks and irregular seabed relief
- schooling marine-life silhouettes for parallax and scale
- spatial CCA-Net research visualisation inside the 3D reef
- a five-stage explanatory Research Dive: underwater degradation → UCN → SegFormer MiT-B2 → BAR → semantic segmentation
- NASA Earth imagery with atmosphere, cloud shell, directional sunlight and planetary halo

### Scientific integrity

CCA Ocean is an explanatory research experience. The spatial scanner, feature grid, boundary markers and semantic overlays are visual explanations and are **not live neural-network inference**. Reported CCA-Net metrics and architecture claims are limited to the supplied research abstract. External dataset information is labelled separately.

### Performance

The renderer monitors frame rate in Auto mode and can reduce pixel ratio and expensive volumetric/particle layers. Visitors can also cycle rendering quality manually. Reduced-motion and mobile-specific presentation rules are included.


## Optional local 3D reef assets

The renderer now supports local Draco-compressed GLTF/GLB reef assets with procedural fallback. Place licensed/owned models at:

- `assets/models/coral-branching.glb`
- `assets/models/coral-massive.glb`
- `assets/models/coral-plate.glb`

Missing model files do not stop the experience; the procedural reef remains active. Do not add third-party models unless their licence permits redistribution in this public repository.
