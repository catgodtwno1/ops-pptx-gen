---
name: ops-pptx-gen
description: "HTML to PowerPoint presentation generation. Use when the user asks to: create a PPT/PPTX presentation, generate slides or a deck, make a briefing or slideshow, convert content to PowerPoint, build HTML slides, or produce 幻灯片/简报/演示文稿. Produces polished .pptx files via HTML→PptxGenJS workflow."
---

# PPTX Generation via HTML→PowerPoint Workflow

## Overview

Convert HTML slides to `.pptx` using Playwright (screenshot capture) + PptxGenJS (PPTX assembly). All dependencies live in `claude-office-skills/node_modules` — no separate install needed.

**Node modules path**: `~/.openclaw/workspace/claude-office-skills/node_modules`

## Workflow

1. **Design slides** — Write one HTML file per slide in a working directory (e.g. `/tmp/slides/`)
2. **Write build.js** — Call `html2pptx.js` for each slide, assemble with PptxGenJS, save `.pptx`
3. **Build**:
   ```bash
   cd /tmp/slides && NODE_PATH=/Users/scott/.openclaw/workspace/claude-office-skills/node_modules node build.js
   ```
4. **Validate visually** — Generate thumbnails, inspect for layout issues:
   ```bash
   NODE_PATH=/Users/scott/.openclaw/workspace/claude-office-skills/node_modules python3 ~/.openclaw/workspace/skills/pptx-gen/scripts/thumbnail.py output.pptx /tmp/slides/thumbnails --cols 4
   ```
5. **Iterate** — Fix HTML issues found in thumbnails, rebuild until clean

## HTML Slide Rules

### Layout (REQUIRED)
```html
<body style="width: 720pt; height: 405pt; display: flex; ...">
```
- **16:9** = `720pt × 405pt` (default)
- `display: flex` on body prevents margin collapse breaking overflow validation

### ✅ Text — MUST use these tags
| Tag | Usage |
|-----|-------|
| `<p>` | Body text |
| `<h1>`–`<h6>` | Headings |
| `<ul>`, `<ol>` | Lists (NO manual bullets •, -, *) |
| `<b>`, `<i>`, `<u>` | Inline bold/italic/underline |
| `<span style="...">` | Inline color/weight (no margin/padding) |

### ❌ Critical Prohibitions
- **No bare text in `<div>` or `<span>`** — silently dropped from PPTX
- **No `<br>` tags** — use separate `<p>` elements
- **No CSS gradients** (`linear-gradient`, `radial-gradient`) — pre-render as PNG
- **No non-web-safe fonts** — use Arial, Helvetica, Georgia, Verdana, Tahoma, Trebuchet MS, Courier New only
- **No manual bullet symbols** — use `<ul>`/`<ol>`

### Shape Styling (divs only)
- `background-color`, `border`, `border-radius`, `box-shadow` — apply to `<div>` only
- Text elements (`<p>`, `<h1>`–`<h6>`) don't support backgrounds/borders

### Icons & Gradients — Pre-render to PNG
```javascript
// Rasterize react-icons to PNG before HTML rendering
const { FaRocket } = require('react-icons/fa');
const sharp = require('sharp');
const React = require('react');
const ReactDOMServer = require('react-dom/server');

const svg = ReactDOMServer.renderToStaticMarkup(React.createElement(FaRocket, { size: 64, color: '#fff' }));
await sharp(Buffer.from(svg)).resize(64, 64).png().toFile('icon.png');
```

## build.js Template

```javascript
const path = require('path');
const html2pptx = require('html2pptx');   // from NODE_PATH
const PptxGenJS = require('pptxgenjs');   // from NODE_PATH

async function main() {
  const pptx = new PptxGenJS();
  pptx.layout = 'LAYOUT_WIDE';  // 16:9

  const slides = ['slide01.html', 'slide02.html', 'slide03.html'];

  for (const file of slides) {
    const slide = pptx.addSlide();
    const elements = await html2pptx(path.join(__dirname, file));
    for (const el of elements) {
      slide.addShape(el.type, el.options);  // or addText / addImage per element type
    }
  }

  await pptx.writeFile({ fileName: 'output.pptx' });
  console.log('Done: output.pptx');
}

main().catch(console.error);
```

> **See full html2pptx API**: [`references/html2pptx.md`](references/html2pptx.md)

## Image Overflow Check

When stacking two images, verify their combined height doesn't exceed the 405pt body:
```javascript
// Check before writing HTML
if (img1Height + img2Height > 405) { /* reduce sizes */ }
```

## Design Checklist

- [ ] Each slide has exactly one HTML file
- [ ] Body is `720pt × 405pt` with `display: flex`
- [ ] All text is in `<p>`, `<h1>`–`<h6>`, `<ul>`, or `<ol>`
- [ ] No CSS gradients → pre-rendered PNGs
- [ ] No `<br>` tags
- [ ] No non-web-safe fonts
- [ ] Thumbnails inspected for cutoff / overlap / contrast issues

## Scripts

| Script | Usage |
|--------|-------|
| `scripts/html2pptx.js` | Core Playwright→PptxGenJS converter (require via NODE_PATH) |
| `scripts/thumbnail.py` | Generate thumbnail grid from `.pptx` for visual QA |

## References

- **[`references/html2pptx.md`](references/html2pptx.md)** — Full API docs: all supported HTML elements, PptxGenJS integration, placeholder charts, icon rasterization, and advanced layout patterns. **Read this file completely before writing any slide code.**
