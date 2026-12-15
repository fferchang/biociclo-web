# App mock-ups and landing page (14 Dec 2026)

Static HTML/CSS, Spanish. Data in the app mock-ups is invented and labelled as such. Decisions: `docs/decision-log.md`
49–51; options O38, O42–O45 in `docs/design-options-log.md`; research: `../research.md`; product brief: `../PRODUCT.md`.

| File | What it is |
|---|---|
| `index.html` | Landing page for judges and auditors: the v20 machine and project info first; tabs for the v20 3D model, the engineering simulations and the app |
| `login.html` | Household login (username + password). `?error` shows the error state |
| `hogar.html` | Household home. `?fase=b` (default) with kg, points, building goal; `?fase=a` shows only "Entrega registrada" |
| `operador.html` | Team console on desktop: review queue with photo slot, AI verdict, two decisions; device strip |
| `operador-movil.html` | Volunteer view on a phone: today's visits, device alert, household registration |
| `assets/maquina-v20.png` | Still of the v20 3D model (cropped screenshot of `hardware/robot/mechanical/3d/device-model.html`) for the landing's first screen |
| `simulacion.html` | Spanish guided simulator: drives the v20 model (`hardware/robot/mechanical/3d/device-model.html`) step by step; embedded in the landing's 3D tab |
| `assets/logo.svg`, `logo-symbol.svg`, `logo-on-dark.svg` | BioCiclo logo redrawn from the team's image (option O48); the symbol is also the tab icon |
| `estilos/` | The four style samples (A–D) compared on 14 Dec 2026; C was chosen |
| `base.css` | Shared tokens and components (style C: signage colours with the logo's greens, Atkinson Hyperlegible, Poppins wordmark, signs, status marks) |

**Preview.** The landing page reads images from `hardware/robot/analysis/` and embeds
`hardware/robot/mechanical/3d/device-model.html`, so serve the **repo root**:

```powershell
python -m http.server 8770
```

then open http://localhost:8770/software/app/mockups/ (or use the "app-mockups" entry in `.claude/launch.json`).
Fonts (Alegreya, Alegreya Sans) and three.js load from the internet.

## Published copy

Live at **https://fferchang.github.io/biociclo-web/** (GitHub Pages, public repo `fferchang/biociclo-web`, decision 52).
It holds only the site: this folder plus the files it uses from `hardware/` (the v20 model
`hardware/robot/mechanical/3d/device-model.html`, the simulation images in `hardware/robot/analysis/sim/`
and `hardware/robot/analysis/stackup/seam_gap_v11_hist.png`), at the same paths, with a root `index.html`
that redirects here. To update it, copy the changed files into a clone of `biociclo-web` at the same paths
and push to `main`; Pages redeploys in about a minute. Never copy anything else from this repo there.
