# Planethunt

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23325261.svg)](https://doi.org/10.5281/zenodo.23325261)

**Citable evidence snapshot:** [Zenodo DOI 10.5281/zenodo.23325261](https://doi.org/10.5281/zenodo.23325261) · [submitted RNAAS manuscript](publication/2026-10-13/rnaas-author.pdf). Submitted as **AAS82222** on 13 October 2026 (India time); initial submission not accepted; revision planned. [Technical audit and corrections](analysis/editorial-audit-20261013/README.md). [Submission record](publication/2026-10-13/submission-record.json). The candidate remains unconfirmed.

**Cite as:** Mehta, K. 2026, *Planethunt: archival evidence for the KIC 5689121 transit candidate*, version evidence-20261013-r2, Zenodo, [doi:10.5281/zenodo.23325261](https://doi.org/10.5281/zenodo.23325261).

A public, inspectable record of two archival transit searches. **No confirmed planet is claimed.**

## Identifiers and coverage (updated 8 December 2026)

- **DOIs:** the all-versions (concept) DOI is [10.5281/zenodo.23325260](https://doi.org/10.5281/zenodo.23325260) and always resolves to the latest release. The current snapshot, version `evidence-20261013-r2`, is [10.5281/zenodo.23325261](https://doi.org/10.5281/zenodo.23325261).
- **OpenAI reference:** OpenAI's post [Searching for distant planets with Astra](https://openai.com/index/searching-for-distant-planets-with-astra/) (24 November 2026) describes Kevin Bond's Codex search of Kepler data, which found the same 13.8-day signal at KIC 5689121. The post's current text also names Kuber Mehta as having found that signal in public Kepler data using ChatGPT Work and Codex. The Zenodo deposit for this repository is dated 12 October 2026.
- **Status:** unchanged. KIC 5689121 remains an unconfirmed planet candidate, and the journal revision is still planned.

- Read the digest in `index.html` (GitHub Pages serves the repository root).
- Read [`planethunt.md`](planethunt.md) first when using this repository with an LLM.
- Scientific synthesis: [`analysis/review.md`](analysis/review.md).
- Original evidence: [`evidence/tess/`](evidence/tess/) and [`evidence/codex/`](evidence/codex/).
- Completeness and file-level checksums: [`inventory.json`](inventory.json) and `SHA256SUMS`.

## Current state: 12 October 2026

The [new archival follow-up pack](analysis/archive-followup-20261012/README.md) adds eight reduced Spitzer images, ten TESS sectors, live catalogue/imaging-archive checks, raw inputs and reproducible measurements. Spitzer resolves the known pair but misses the transit; the exploratory TESS extraction has no convincing recovery and cannot reject the candidate. Gaia/Keck/Gemini checks add no measured close-companion contrast curve. **The FPP and unconfirmed status are unchanged.** The [observing brief](analysis/archive-followup-20261012/FOLLOWUP_PLAN.md) identifies the next measurements and prospective collaborators. The [second archive pass](analysis/archive-exhaustion-20261012/README.md) resolves the browser/HST/JWST checks, adds TGLC, ZTF, PTF, NEOWISE and CFHT data, and identifies the star in the MELANGE-3 candidate-member catalogue. Its quantitative limits and remaining work are explicit.

## Validation baseline: 11 October 2026

KIC 5689121 / TIC 120686465 is a well-vetted **planet candidate**: it passes held-out, Kepler-169, raw-pixel centroid and dilution tests, with a TRICERATOPS false-positive probability of about 0.07 (validation needs below 0.015; the open loophole is a planet around an unresolved bound companion). TIC 309780779 is a real repeating signal that is probably an eclipsing binary (false-positive probability about 0.57). Nothing is confirmed or validated, and novelty is provisional. The public site (`index.html`) was rebuilt on 12 October as a monochrome evidence atlas. The validation result remains the 11 October baseline; the 12 October archival extension above does not validate the candidate.

## Earlier state: 10 October 2026

TIC 309780779 has a repeated TESS dip and target-consistent difference imaging, but no formal false-positive probability or demonstrated held-out test in the supplied evidence. KIC 5689121 / TIC 120686465 has a Kepler candidate reported with a reserved-quarter test and official-PRF localization, and the measurement files are now received. A fixed-ephemeris recheck reproduces the corrected aperture depth and held-out local SNR, but is not fresh blind validation.

TIC 305054512's corrected pixel analysis is off-target and is not carried as an on-target planet candidate.

The full Codex results, Kepler data and TESS data archives have now been received and integrity-checked. Scientific scripts, measurements, reports and modest tables are mirrored in `evidence/codex/`; bulky source data remain in checksummed release archives. Read [`analysis/full-archive-review.md`](analysis/full-archive-review.md) for the new audit and exact corrected SAP recheck. Historical declarations about "no publication" describe the state before this repository.

## Reproducibility

Historical TESS scripts retain their original scratch paths and are not a one-command rerun. Read the limitations in `planethunt.md`. Codex's requirements and scripts are now included. Merge all three release archives and follow their reproduction instructions; a full end-to-end rerun has not been performed here. Do not silently overwrite original results or claim successful reproduction.

Third-party code licenses are retained under `third_party/`; original data/product attribution is in `SOURCES.md`. No blanket license is applied to third-party artifacts.

## Complete source downloads
- [planet-search-kepler-data.zip](https://github.com/Kuberwastaken/planethunt/releases/download/evidence-20261010/planet-search-kepler-data.zip)
- [planet-search-results.zip](https://github.com/Kuberwastaken/planethunt/releases/download/evidence-20261010/planet-search-results.zip)
- [planet-search-tess-data.zip](https://github.com/Kuberwastaken/planethunt/releases/download/evidence-20261010/planet-search-tess-data.zip)

Download all three and merge their `planet-search/` folders. All are audited, source-preserving release assets. Exact hashes are in `analysis/full-archive-review.md`.

## Extension 2026-10-11
Codex's Kepler Bonus search was extended to 1,672 more stars with matched inverted controls: no second candidate, and the real run passed the first screen no more often than the null. See `analysis/kbonus-extension-20261011/README.md`.

## Validation pack 2026-10-11
[`analysis/validation-20261011/README.md`](analysis/validation-20261011/README.md): false-positive and holdout vetting of both candidates, an independent re-check, sky images and charts, with its own checksums.

## Public website

The repository root remains deployable as a static GitHub Pages site, including at
`/planethunt/`. No package installation, external JavaScript, analytics, or API keys are required.

```sh
python3 scripts/site/charts.py
python3 scripts/site/build_site.py
python3 -m unittest discover -s scripts/site -p 'test_*.py'
node --test scripts/site/test_scroll_interactions.cjs
python3 -m http.server 8765 --bind 127.0.0.1
```

Open `http://127.0.0.1:8765/`. The build runs offline from the saved evidence.

- `scripts/site/page.html`: public narrative and accessible HTML template.
- `scripts/site/site.css`, `site.js`: responsive styles and browser interactions.
  Scrolling advances the signal and survey comparisons; an explicit selection keeps
  that view. Reduced-motion preferences disable automatic switching and animation.
  The illustrative orbit animation uses one second per day, preserving the period ratio.
- `docs/charts/`: 20 reproducible SVG diagnostics, including a Lyra locator.
- `scripts/site/evidence_atlas.py`: five additional diagnostics, run automatically by the
  page build. Derived residuals, event histogram and quarter coverage have CSV sidecars
  in `docs/derived/`. No scientific fitting is rerun.
- `docs/fonts/`: self-hosted Barlow Condensed Light and IBM Plex Mono, with OFL licenses.
- `docs/planet/`: four generated 4:3 artist interpretations, responsive WebP encodings,
  social share image, and full prompt/assumption provenance. PNG originals are preserved.
- `scripts/site/planet_facts.py`: reproducible physical comparisons exported as JSON.
- `sitemap.xml`, canonical/Open Graph/X metadata and JSON-LD identify the public
  `https://kuber.studio/planethunt/` page. No keyword stuffing or confirmation claim.
- `scripts/site/favicon.js` and `optimize_planet.js` use `sharp` for icon rendering and
  delivery encodings; generated assets are committed and these are not required for a
  normal offline rebuild.
- `docs/site-data.json`: compact export of the actual folded bins, transit model,
  74 event measurements, and all 46,523 original detrended cadences.
- Survey switching uses local, unaltered cutouts with separate SVG markers, scale bars,
  and orientation. The presentation defaults to monochrome, with an original-colour toggle. Credits and fetch parameters are in `docs/sky/SOURCES.json`.
- The page preserves the original evidence sections in dated expandable appendices.
  The file explorer reads `inventory.json` and `analysis/bulk-files.json` on demand.

Charts and content remain available without JavaScript. Interactive data are loaded as
needed; failure messages retain links to the source CSVs. Native dialogs support keyboard
focus and Escape. Motion is disabled for reduced-motion preferences.

`sky.py` is the earlier annotation pipeline and is not required for this build.
Do not rerun scientific analyses just to rebuild the website.

After changing tracked presentation files, run `python3 scripts/site/refresh_manifests.py`
to update the root inventory/checksums. Original evidence-pack checksums remain unchanged.

The planet gallery starts monochrome and reveals colour on hover, focus or scroll. A manual
colour control and enlarged-image dialog work with keyboard input; reduced-motion preferences
disable the transition. The data, atmosphere colours and schematic interior are clearly separated.

SEO metadata uses the existing live canonical URL (checked on 12 October 2026). The domain's
existing robots.txt permits crawling. This repository provides its own sitemap; after deployment,
it can be submitted at `https://kuber.studio/planethunt/sitemap.xml`. Search indexing, ranking and
social-cache refreshes depend on the consuming service and are not guaranteed by local validation.
