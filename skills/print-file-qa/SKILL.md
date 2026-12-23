---
name: print-file-qa
description: Use before uploading a print file to a print-on-demand provider (DTG/DTF apparel, embroidery, or sublimation mugs) or when checking an existing print file. Checks print-area size and effective DPI against the provider's specs, transparent background, stray pixels, semi-transparent fringes or fills, color profile, contrast on the intended garment colors, and text legibility, and returns a pass/fail table. Read-only.
---

# Print-file QA

## Before you start
Collect: the file, product and placement, technique (DTG, DTF, embroidery, sublimation), the print area for that product and placement, the intended print size if it differs from the file's native size, and the garment colors the file will be sold on (light-shirt and dark-shirt files are checked only against their own garment colors).

## Provider specs to check against (cite in the report)
Use the specs published by the print provider the store uses. The values below are from one major provider's public guides and are typical; confirm them for your provider and product.
- **Resolution:** 150 DPI minimum, 300 DPI maximum recommended for DTG.
- **Format:** transparent PNG for DTG. PNG or JPEG for full-coverage sublimation.
- **Line weight:** lines 5 px or more.
- **Embroidery:** text 0.25 in or taller; lines 0.05 in or wider.
- **Color:** sRGB IEC61966-2.1, RGB not CMYK files.
- **Transparency:** semi-transparent elements can print grainy, washed-out, or discolored on colored or dark garments.
- **Bright colors:** neon or very bright colors print less vibrantly.
- **File limits:** for example, under 200 MB and 20,000 × 20,000 px.
- **Sizing:** size the file to the actual print dimensions, and check the product's file guidelines.

Reference examples (one provider): [Printful design guide](https://www.printful.com/printful-design-guide), [Printful help: preparing a print file](https://help.printful.com/hc/en-us/articles/50264019148177), [Printful blog: preparing a print file](https://www.printful.com/blog/everything-you-need-to-know-to-prepare-the-perfect-printfile).

**Print area per product and placement:** providers list this on each product's file guidelines, often inside the provider's dashboard. Use the area recorded in the design brief and cite it. Typical example: 12 × 16 in for a t-shirt front. Other placements (hats, left chest, hoodies that must clear a pocket) are usually smaller. If no area is recorded, say so and ask for the provider's figure; don't guess.

## Steps
1. **Inspect the file** with an image tool that reports size, DPI, alpha channel, and color profile (for example Python with Pillow and numpy, or ImageMagick `identify -verbose file.png`).
   - If the file will be scaled by the provider, use the size it will be printed at. Otherwise use the native size at the embedded DPI.
   - Look up garment color hexes from the provider's product catalog for the blank in question.
   - For embroidery, measure the smallest text cap height in inches.
2. **Check each item:**
   | Check | Pass rule |
   |---|---|
   | File format | PNG (JPEG only for full-coverage sublimation) |
   | Fits print area | print size ≤ print area (0.02 in tolerance) |
   | Effective DPI at print size | ≥150; WARN if <300 recommended |
   | Transparent background | alpha channel present, ≥3 of 4 corners transparent (art may touch the canvas edge) |
   | Semi-transparent pixels | PASS if alpha is only 0/255; WARN if only edge anti-aliasing; FAIL if semi-transparent fills or effects sit away from edges |
   | Stray pixels / specks | WARN if tiny isolated components exist; check by eye |
   | Color profile | embedded sRGB ICC profile expected |
   | CMYK-safe colors | WARN on neon/very bright main colors |
   | Contrast on each intended garment color | WCAG contrast ratio of each main ink vs garment hex. Internal thresholds: FAIL if ≥10% of ink is under 1.5:1; WARN if any ink is under 1.5:1 or ≥10% is 1.5–3:1 |
   | Text legibility | Embroidery: text ≥0.25 in tall. DTG: lines ≥5 px; internal guide: smallest text about 0.14 in (10 pt) cap height or more |
3. **Measure legibility; don't eyeball it.** With numpy, threshold the alpha channel and project onto rows (`(alpha > 127).sum(axis=1)`); each band of nonzero rows is a text line, and its height in pixels ÷ effective DPI is the cap height. Or read text sizes from the SVG master (if the viewBox unit is 1/300 in, divide units by 300).
4. **Verdict:** FAIL if any row is FAIL. Otherwise pass, listing WARN rows for the designer or owner. Don't upload, edit, or re-export files; report.

## Output
```
### <file> | <product> <placement> | <technique> | area <W>x<H> in (source: <brief/provider>) | garments checked: <list>
| Check | Result | Detail |
| ... | Pass / Warn / Fail | |
Overall: <FAIL - rows / no FAIL>
```

## Known limits
- Contrast thresholds are internal, not provider specs. Catalog garment hexes are approximations of garment-dyed colors.
- Semi-transparent edge anti-aliasing is common in raster exports; WARN means check the provider's mockup.
- Mug sublimation files are opaque with a white background by design; transparency checks are skipped for sublimation.
