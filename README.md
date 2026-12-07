<p align="center"><img src="assets/logo.svg" width="360" alt="AquaVera MagBeads"></p>

<p align="center"><b>Magnetically recoverable biobeads for greywater pretreatment.</b><br>
A high-school laboratory project from Otomotiv İhracatçıları Birliği MTAL, Bursa.</p>

<p align="center"><a href="https://ahmettboyar32-tech.github.io/aquavera-magbeads/"><b>→ Open the website</b></a></p>

<p align="center"><a href="https://ahmettboyar32-tech.github.io/aquavera-magbeads/"><img src="docs/screenshot.jpg" alt="AquaVera website hero" width="100%"></a></p>

## The project

AquaVera MagBeads are beads made from **chitosan**, **coconut-shell biochar** and **NdFe-based magnetic particles**. The idea: one material that sits in greywater, captures pollutants, leaves the water with a magnet instead of a filter, and goes back in after a rinse.

The project is at an **early laboratory stage**. Preliminary trials used model water we prepared (soil, detergent, 5 ppm copper sulfate):

| Model water | pH | TDS (ppm) |
|---|---|---|
| Soil | 7.99 → 7.88 | 127 → 119 (−6.3%) |
| Detergent | 8.89 → 7.97 | 256 → 243 (−5.1%) |

These are first runs. TDS tracks dissolved solids, not removal of a specific pollutant. Next: repeated controlled tests, measured magnetic recovery and reuse cycles, real greywater and material-release checks.

**Recognition:** 1st place, GENÇ Ar-Ge Idea Marathon “SU: Her Damla Bir Fikir”. Presented to UNICEF (Paolo Marchi and team) and to Chery’s CEO. Conrad Challenge 2026–27, TEKNOFEST 2026 Biotechnology Innovation, Maarif Climate Ideathon.

## The website

A single static page, no build step, no external requests. Opens offline from a USB stick.

```
index.html            the whole site (HTML, CSS, JS)
assets/
  fonts/              self-hosted IBM Plex Sans (variable) and IBM Plex Mono
  seq/                241-frame WebP sequence for the scroll-linked zoom (AI animation)
  docs/               downloadable PDFs
  img/                lab photos, team photo, video posters
  video/              lab footage + one AI-generated animation (labelled on the page)
  logo.svg, logo-mark.svg
docs/                 screenshots for this README
```

Run it: double-click `index.html`, or serve the folder:

```bash
python -m http.server 8000   # then open http://localhost:8000
```

English and Turkish (switch top right, or add ?lang=tr to the link). An interactive magnet demo shows the drop, catch, collect and reuse cycle.

Details: responsive down to 360 px, keyboard focus styles, alt text on every image, `prefers-reduced-motion` turns off the scroll zoom, entrance, reveal and schematic animations and gives the videos controls.

## Team

- **Ahmet Talha Boyar**, student
- **Hasan Aras Aslan**, student
- **Sibel Akgün**, advisor, chemistry teacher

Contact: [ahmettboyar32@gmail.com](mailto:ahmettboyar32@gmail.com)

## Honesty notes

- The hero animation (syringe and beaker) is **AI-generated** and labelled as such. All other photos and videos are from our own lab work.
- Published research on chitosan–biochar magnetic beads exists; we do not claim to be first. See the references on the page.
- The site was built with AI assistance (Claude).
