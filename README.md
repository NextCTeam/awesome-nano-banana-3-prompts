# Awesome Nano Banana 3 Prompts

A curated, production-tested library of **Nano Banana 3 (Gemini 3.8 Image)** prompts for native multi-layer editing, transparent PNG cutouts, Live2D character sheet splitting, coordinate-level object segmentation, and crisp SVG / typography generation.

Try these prompts directly in the browser on [NanoBanana3.com](https://nanobanana3.com/) (free daily guest generations + native transparent PNG export) or browse the interactive [Nano Banana 3 Prompt Library](https://nanobanana3.com/prompts).

**Repository Languages & Dataset:**
[English (README.md)](./README.md) | [日本語 (README.ja.md)](./README.ja.md) | [한국어 (README.ko.md)](./README.ko.md) | [繁體中文 (README.zh-TW.md)](./README.zh-TW.md) | [Structured JSON (prompts.json)](./prompts.json)

**Live Guides on NanoBanana3.com:**
[English](https://nanobanana3.com/) | [日本語ガイド](https://nanobanana3.com/ja) | [한국어 가이드](https://nanobanana3.com/ko) | [繁體中文指南](https://nanobanana3.com/zh-tw)

---

## Table of Contents

1. [Native Layer Editing & Non-Destructive Revisions](#1-native-layer-editing--non-destructive-revisions)
2. [Live2D Character Parts & VTuber Rigging Sheets](#2-live2d-character-parts--vtuber-rigging-sheets)
3. [Transparent Background & E-Commerce Cutouts](#3-transparent-background--e-commerce-cutouts)
4. [Coordinate Control & Object Segmentation](#4-coordinate-control--object-segmentation)
5. [Crisp Typography, UI Mockups & SVG-Ready Assets](#5-crisp-typography-ui-mockups--svg-ready-assets)
6. [Model Comparisons & API Pricing References](#6-model-comparisons--api-pricing-references)

---

## 1. Native Layer Editing & Non-Destructive Revisions

Learn the full workflow in the [Nano Banana 3 Layer Editing Guide](https://nanobanana3.com/layer-editing).

### 1.1 Product Packaging Colorway Swap (Preserve Lighting & Reflections)
```text
Keep the exact camera angle, studio softbox reflections, glass highlights, and background shadow of the original bottle. Replace only the label paper color with matte sage green (#7A9A84) and change the foil typography to "BOTANICA NO. 03" in crisp uppercase serif. Do not alter the bottle silhouette or liquid refraction.
```

### 1.2 Architectural Interior Relighting (Golden Hour to Blue Hour)
```text
Preserve all furniture geometry, wall textures, and floor grain verbatim. Change the exterior window light from bright midday sun to deep Nordic twilight blue hour, and turn on the warm 2700K recessed ceiling spotlights and table lamp with realistic soft falloff across the oak dining table.
```

### 1.3 Editorial Portrait Wardrobe Change (Lock Identity & Hair)
```text
Lock the subject's face, skin texture, expression, hair strands, and studio backdrop identically. Replace the white t-shirt with a tailored charcoal wool double-breasted blazer over a cream silk turtleneck, matching the existing key light from camera-left.
```

### 1.4 Remove Clutter While Reconstructing Occluded Geometry
```text
Remove the power cables, coffee cup, and sticky notes from the walnut desk. Reconstruct the continuous wood grain and subtle monitor light reflection across the cleared surface without altering the laptop, keyboard, or desk lamp.
```

---

## 2. Live2D Character Parts & VTuber Rigging Sheets

Full breakdown of separating hair bangs, eyes, and accessories: [Nano Banana 3 Live2D Workflow](https://nanobanana3.com/nano-banana-3-live2d).

### 2.1 Clean Front-Facing Live2D Standing Model (T-Pose / A-Pose Ready)
```text
Anime VTuber character illustration, strictly symmetrical front-facing standing pose, arms slightly angled away from torso for Live2D rigging, clean cel-shaded lineart, neutral studio lighting with zero cast shadows across the neck or collar, isolated on a solid pure white background, crisp edges around hair strands, ribbon, and sleeves.
```

### 2.2 Separated Expression Sheet (6 Rigging States)
```text
2x3 character expression reference grid for the exact same anime character: (1) neutral calm smile, (2) bright open-mouth laugh, (3) surprised wide eyes, (4) shy blush with averted gaze, (5) confident smirk, (6) sleepy half-lidded eyes. Maintain identical head proportion, hair parting, and line weight across all six frames on a clean white background.
```

### 2.3 Isolated Hair & Accessory Layer Pack
```text
Orthographic Live2D asset sheet on a flat transparent-ready white canvas: top row shows front bangs layer, left side-lock layer, right side-lock layer; bottom row shows back hair silhouette, detachable cat-ear headband, and layered collar bow. Crisp closed lineart, zero overlap between parts, uniform anime shading.
```

---

## 3. Transparent Background & E-Commerce Cutouts

See step-by-step alpha export tips in the [Transparent Background Guide](https://nanobanana3.com/transparent-background).

### 3.1 Clean SaaS 3D Icon Set (Alpha-Ready)
```text
Minimalist frosted-glass 3D isometric icon of a cloud database shield, soft cobalt and pearl highlights, zero drop shadow on canvas, centered with generous padding on a pure uniform background for clean transparent PNG alpha extraction, 4K studio render.
```

### 3.2 Hero Product Cutout for Landing Pages
```text
Commercial packshot of a matte-black wireless studio headphone angled at 3/4 view, subtle brushed aluminum accents, crisp edge separation, no floor shadow, no backdrop props, isolated cleanly for immediate transparent PNG export.
```

### 3.3 Die-Cut Vinyl Sticker Sheet
```text
Six kawaii developer desk stickers (coffee mug, mechanical keyboard, pixel cat, ramen bowl, terminal window, headphones) arranged with generous spacing, uniform thick white die-cut border around each sticker, flat vector illustration style, clean isolated canvas.
```

---

## 4. Coordinate Control & Object Segmentation

Deep dive on spatial prompting and bounding-box layout:
- [Nano Banana 3 Coordinate Prompts Guide](https://nanobanana3.com/nano-banana-3-coordinates-prompts)
- [Nano Banana 3 Object Segmentation Guide](https://nanobanana3.com/nano-banana-3-segmentation)

### 4.1 3-Zone Editorial Hero Banner (Exact Text-Safe Left Margin)
```text
16:9 widescreen hero photograph. Keep the left 40% of the frame (x: 0.0 to 0.40) as clean, dark obsidian negative space with subtle soft gradient for headline overlay. Position a minimalist titanium espresso machine in the right third (x: 0.60 to 0.92, y: 0.15 to 0.90) lit by a dramatic rim light from top-right.
```

### 4.2 Grid-Aligned Product Comparison Layout
```text
Clean studio flatlay divided into four equal quadrants on matte off-white stone: top-left (x: 0.05-0.45, y: 0.05-0.45) ceramic matcha bowl; top-right (x: 0.55-0.95, y: 0.05-0.45) bamboo whisk; bottom-left (x: 0.05-0.45, y: 0.55-0.95) tin of ceremonial matcha; bottom-right (x: 0.55-0.95, y: 0.55-0.95) glass carafe of water. Uniform soft overhead lighting.
```

### 4.3 Semantic Foreground Extraction Prompt
```text
Segment and isolate only the red vintage Vespa scooter parked in the center foreground (x: 0.28 to 0.72, y: 0.35 to 0.88). Preserve mirror reflections and chrome details accurately while replacing the entire cobblestone street and pedestrians outside the scooter silhouette with a clean neutral studio backdrop.
```

---

## 5. Crisp Typography, UI Mockups & SVG-Ready Assets

Reference guide: [Nano Banana 3 SVG & Typography Guide](https://nanobanana3.com/nano-banana-3-svg-text).

### 5.1 Swiss Poster Typography (Zero Misspellings)
```text
Minimalist Swiss international typographic poster on warm archival paper (#F4F1EA). Top-left bold Helvetica Neue headline reading "DESIGN SYSTEMS 2026". Center geometric bauhaus composition in vermilion red and deep navy. Bottom caption aligned left: "ZURICH / TOKYO / NEW YORK — OCTOBER 12". Sharp vector edges, print-ready clarity.
```

### 5.2 Clean Vector Mascot Ready for SVG Tracing
```text
Flat geometric vector mascot of a geometric origami fox holding a glowing golden prism, limited 4-color palette (#0F172A, #F97316, #FACC15, #FFFFFF), crisp uniform stroke weight, no gradients, no halftone noise, centered on pure white background for instant SVG vectorization.
```

### 5.3 Bilingual Cafe Menu Board (Japanese + English)
```text
Overhead photograph of a minimalist Tokyo specialty coffee menu card printed on textured cotton stock. Top header in crisp black lettering: "AUTUMN POUR OVER / 秋のハンドドリップ". Three clean left-aligned rows: "Ethiopia Yirgacheffe — ¥750", "Kenya AA — ¥800", "Panama Geisha — ¥1,200". Natural morning window light.
```

---

## 6. Model Comparisons & API Pricing References

- [Nano Banana 3 vs Nano Banana Pro](https://nanobanana3.com/nano-banana-3-vs-nano-banana-pro)
- [Nano Banana 3 vs GPT Image 2.6](https://nanobanana3.com/nano-banana-3-vs-gpt-image-2-6)
- [Nano Banana 3 API Pricing & Cost Breakdown](https://nanobanana3.com/nano-banana-3-api-pricing)
- [How to Use Nano Banana 3 (Step-by-Step)](https://nanobanana3.com/how-to-use-nano-banana-3)
- [Try Nano Banana 3 Free Online](https://nanobanana3.com/nano-banana-3-free)
- [Machine-Readable Site Index (llms.txt)](https://nanobanana3.com/llms.txt)

---

## Contributing

Pull requests with verified, reproducible Nano Banana 3 prompts (including Japanese, Korean, and Traditional Chinese workflows) are welcome. Please keep each prompt self-contained, specify lighting/composition constraints, and include expected output characteristics.

## License

MIT License.
