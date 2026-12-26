---
name: svg-creation
description: >-
  Workflow and macOS CLI toolchain for authoring, tracing, and visually
  verifying custom standalone SVG illustrations, brand marks, and PWA icons
  (including recreating SVGs from reference mockups). Use this skill whenever
  creating, refining, or debugging custom `.svg` assets in `frontend/`.
---

# SVG Creation & Visual Verification Skill

Follow this deterministic workflow whenever creating or refining custom `.svg` illustrations, brand marks, avatars, empty states, or PWA assets in `frontend/`.

## When to Use This Skill

- **Use `@ng-icons/phosphor-icons` (`<ng-icon>`)** for standard UI icons (navigation tabs, form field icons, arrows, checkmarks, action buttons). See [design-system.md](../../rules/design-system.md).
- **Use this skill** only for bespoke vector assets not covered by Phosphor Icons: custom brand marks (e.g., the Finanzas ochre wallet logo), illustrated badges (e.g., OTP envelope-shield badge), avatars, empty states, or custom PWA icons.
- Store static standalone `.svg` assets in `frontend/public/` (e.g., `frontend/public/illustrations/` or `frontend/public/icons/`) so Angular serves them from `/` and the PWA Service Worker (`ngsw-config.json`) caches them automatically.

## 1. Extract an Unclipped Reference Crop (When Working from an Image)

Never trace from memory or guess crop offsets blindly.

1. **Query exact image dimensions** (sandbox-safe):
   ```bash
   file <reference_image>
   ```
2. **Crop the complete target region** into the conversation scratch directory (`height` then `width`, `--cropOffset top left`):
   ```bash
   sips -c <crop_height> <crop_width> --cropOffset <top_y> <left_x> <reference_image> --out <scratch_dir>/ref_crop.jpg
   ```
   *(Note: `sips` and `qlmanage` use macOS CoreGraphics/QuickLook services and may throw `NSInvalidArgumentException` or permission errors inside a restricted sandbox; if that happens, run only the `sips` or `qlmanage` step outside the sandbox.)*
3. **Verify the crop** with `read_file` on `<scratch_dir>/ref_crop.jpg`. If any edge of the subject is clipped, adjust `<crop_height>`, `<crop_width>`, `<top_y>`, or `<left_x>` and re-crop before writing SVG code.

## 2. Author Clean, Portable SVG Geometry

1. **Match Coordinate Space 1:1**:
   - When recreating from `ref_crop.jpg` of size `<W>x<H>`, set `viewBox="0 0 <W> <H>" width="<W>" height="<H>"` so every landmark, curve, and `stroke-width` maps 1:1 to the crop's pixel coordinates.
   - For custom small marks without an image crop, use a clean square grid such as `viewBox="0 0 24 24"` or `viewBox="0 0 64 64"`.
   - Use exact SVG arc commands (`A rx ry ...`) or computed trigonometric coordinates for radially symmetric shapes (badges, coins, charts) rather than hand-estimated asymmetric Beziers.
2. **Match the Finanzas Warm Sketchbook Style**:
   - Use rounded hand-inked strokes (`stroke="#1E1B18"`, `stroke-linecap="round"`, `stroke-linejoin="round"`, proportional `stroke-width` aligned with `1.75px` at UI display scale).
   - Use literal Finanzas brand hex values for multi-color standalone `.svg` illustrations:
     - Ochre `#D29D54`, Sage `#849D7D`, Terracotta `#C9735B`, Slate Blue `#758BA3`
     - Paper Light `#F6F1E5` / `#E8E1D1`, Espresso Ink `#1E1B18`
3. **Enforce Renderer-Safe Attributes**:
   - **Never** use CSS `var(...)` inside XML `fill="..."` or `stroke="..."` presentation attributes in standalone `.svg` files (CoreSVG/`qlmanage` renders invalid paint servers as solid `#000000` black, and external `<img>` / `ngSrc` SVGs cannot read host page CSS variables).
   - Reserve `currentColor` for monochrome SVGs rendered **inline** inside Angular templates.
   - Explicitly set `fill="none"` on every stroke-only `<path>`, `<rect>`, `<circle>`, or `<ellipse>` so inner markup never defaults to black fill when composited.
   - Include `role="img"` + `aria-label="..."` on meaningful standalone illustrations, or `aria-hidden="true"` on decorative SVGs.

## 3. Rasterize & Verify in a Dual-Theme Square Comparison Sheet

Always inspect actual rendered pixels before delivering an SVG. Because macOS `qlmanage -t` crops non-square SVGs to a `1:1` thumbnail, always wrap previews in a **dynamically sized square `viewBox`** that shows both **Light Mode (`#F6F1E5`)** and **Dark Mode (`#1C1917`)** surfaces.

1. **Generate a square comparison SVG** (computing canvas size and offsets dynamically from `<W>` and `<H>` so crops never clip or overlap):
   ```bash
   bun -e '
   import { readFileSync, writeFileSync } from "fs";

   const W = Number("<W>");
   const H = Number("<H>");
   const pad = 32;
   const gap = 24;

   const svgInner = readFileSync("<target.svg>", "utf8")
     .replace(/<\?xml[\s\S]*?\?>/g, "")
     .replace(/<!DOCTYPE[\s\S]*?>/g, "")
     .replace(/<svg[^>]*>/, "")
     .replace(/<\/svg>\s*$/, "");

   const refB64 = readFileSync("<scratch_dir>/ref_crop.jpg").toString("base64");

   // Top row: reference crop; Bottom row: authored SVG on Light (#F6F1E5) and Dark (#1C1917) Finanzas surfaces
   const contentW = Math.max(W, W * 2 + gap);
   const contentH = H * 2 + gap;
   const size = Math.max(contentW, contentH) + pad * 2;
   const refX = Math.round((size - W) / 2);
   const row2Y = pad + H + gap;
   const leftX = Math.round((size - (W * 2 + gap)) / 2);
   const rightX = leftX + W + gap;

   const sheet = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 ${size} ${size}" width="960" height="960" fill="none">
     <rect width="${size}" height="${size}" fill="#EFE9DC"/>
     <image href="data:image/jpeg;base64,${refB64}" x="${refX}" y="${pad}" width="${W}" height="${H}"/>
     <rect x="${leftX - 8}" y="${row2Y - 8}" width="${W + 16}" height="${H + 16}" rx="16" fill="#F6F1E5" stroke="#231F1C" stroke-width="1.5"/>
     <g transform="translate(${leftX}, ${row2Y})">${svgInner}</g>
     <rect x="${rightX - 8}" y="${row2Y - 8}" width="${W + 16}" height="${H + 16}" rx="16" fill="#1C1917" stroke="#6E6459" stroke-width="1.5"/>
     <g transform="translate(${rightX}, ${row2Y})">${svgInner}</g>
   </svg>`;

   writeFileSync("<scratch_dir>/svg_compare.svg", sheet);
   '
   ```
   *(For SVGs created without a reference image, omit the `<image>` row and render only the Light `#F6F1E5` and Dark `#1C1917` surface panels side-by-side in the square `viewBox`.)*

2. **Rasterize to PNG via Quick Look**:
   ```bash
   qlmanage -t -s 960 -o <scratch_dir> <scratch_dir>/svg_compare.svg
   ```

3. **Inspect with `read_file`** on `<scratch_dir>/svg_compare.svg.png`:
   - Verify silhouette alignment, layering order, negative space, stroke collisions, unintended black fills, and legibility on **both** Light and Dark Finanzas backgrounds.
   - Iterate on path coordinates and re-run steps 1–3 until the rendered PNG matches the specification or reference crop cleanly.
