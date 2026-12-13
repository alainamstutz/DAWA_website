# DAWA Trial Website

Source code for the **DAWA** (Digital Antibiotic stewardship and Training for Wahudumu wa Afya) trial website.

- **Sponsor:** Centre for Primary Care and Public Health (Unisanté), University of Lausanne, Switzerland
- **Partners:** Ifakara Health Institute (IHI), Tanzania; Zanzibar Ministry of Health; Zanzibar Health Research Institute (ZAHRI)
- **Funding:** Swiss National Science Foundation (SNSF) — PZ00P3\_216330; Cadot Prize, University of Lausanne
- **Registry:** [ClinicalTrials.gov NCT07940907](https://clinicaltrials.gov/study/NCT07940907)
- **Protocol:** Master protocol v1.2 (17 April 2026)

---

## Repository Structure

```
DAWA_website/
│
├── en/                        # English version (Quarto project)
│   ├── _quarto.yml            # Site configuration: navbar, theme, output path
│   ├── index.qmd              # Home page
│   ├── Background.qmd         # AMR background and rationale
│   ├── Design.qmd             # Study design (DAWA I–III)
│   ├── Intervention.qmd       # ZanEMR-AS and Antibiotic Stewardship Club
│   ├── Protocol.qmd           # Protocol versions and ethics history
│   ├── Publications.qmd       # Publications list
│   ├── Principal.qmd          # Team page
│   ├── Funding.qmd            # Partners and funding
│   ├── news.qmd               # News and updates
│   └── images/                # Images used by English pages
│
├── sw/                        # Swahili version (Kiswahili) — mirrors en/
│   ├── _quarto.yml            # Same structure as en/_quarto.yml, Swahili labels
│   ├── index.qmd
│   ├── Background.qmd
│   ├── Design.qmd
│   ├── Intervention.qmd
│   ├── Protocol.qmd
│   ├── Publications.qmd
│   ├── Principal.qmd
│   ├── Funding.qmd
│   ├── news.qmd
│   └── images/
│
├── docs/                      # Compiled output — served by GitHub Pages
│   ├── index.html             # Root redirect to en/index.html
│   ├── en/                    # Rendered English site
│   └── sw/                    # Rendered Swahili site
│
├── styles.css                 # Shared SCSS/CSS theme (Quarto custom styles)
├── DAWA_website.Rproj         # RStudio project file
└── README.md
```

**Key principle:** `en/` and `sw/` are two independent Quarto website projects. Every page that exists in `en/` must have a matching page in `sw/`, and vice versa — the language switcher in the navbar links between corresponding pages by file name.

---

## Rendering

I created an Action on GitHub, which automatically renders (both languages) whenever a change is uploaded.

So, you don't need to render locally in RStudio.

However, local rendering/preview obviously helps to see how the final output looks like.

For that you need you need [Quarto](https://quarto.org/docs/get-started/) installed. And render/preview each language version separately from the repo root.

To preview a single language locally (with live reload):

```bash
quarto preview en/
# or
quarto preview sw/
```

### Adding a new page

1. Create `en/NewPage.qmd` with your content.
2. Create the matching `sw/NewPage.qmd` with the Swahili translation.
3. Add an entry for `NewPage.qmd` to the `navbar` section in both `en/_quarto.yml` and `sw/_quarto.yml`.
4. Re-render both projects.

---

## PS

1. **ClinicalTrials.gov:** The trial is registered as [NCT07940907](https://clinicaltrials.gov/study/NCT07940907). The link appears on the home page (study overview table), on the Protocol page, and in the navbar (`Registry` / `Usajili`) of both `_quarto.yml` files. If the registry entry changes (e.g. status or dates), update `index.qmd`, `Protocol.qmd` and `Design.qmd` in both languages. Dates on the site follow the registry estimates.

2. **Team photos:** Team members in `Principal.qmd` are shown as cards with initials. To add a photo, put the image in `en/images/team/` and `sw/images/team/` and replace the initials inside `<div class="team-photo">…</div>` with `<img src="images/team/name.jpg" alt="Name">`.

---

## Acknowledgements

This repository is adapted from the website of the **RETUNE trial** — *"Offer of a menu of different nicotine substitute products to REduce Tobacco Use iN pEople living with HIV"* — a pragmatic randomized trial within the Swiss HIV Cohort Study.

The RETUNE website was designed and built by **[Christof Schönenberger](https://github.com/christofmanuel)** (University Hospital Basel), whose clean Quarto structure, multilingual setup, and thoughtful design provided the direct foundation for this site. Kudos to Christof for making his work openly available and for the inspiration!