# 🌍 Carbon Footprint Tracker — Interactive Environmental Impact Calculator

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://carbon-footprint-tracker-tkfv5pthky3rk2gd8m9mm8.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Languages:** English | [Português](README.pt-BR.md) | [Español](README.es.md) — the app itself speaks 10 languages (see below).

**Applied data science — personal environmental impact modelling**
Updated Nov 2026
**Author:** Amauri Almeida de Souza Junior

---

## ❓ Project Question

> "Can a short, 5-question lifestyle quiz produce a meaningful, personalised estimate of someone's environmental footprint, and communicate it more intuitively than a spreadsheet of numbers?"

**Answer:** The tool scores five everyday categories (mobility, diet, fashion, technology, energy) and converts the score into an impact profile (CO₂, trees, water, ice, warming) shown on a reactive 3D globe. It is an **educational, relative** estimate, not a measured carbon footprint (see limitations).

---

## 📊 How It Works

| Component | Detail |
|---|---|
| Quiz categories | 5 (mobility 1–6 points; the other four 1–5) |
| Score range | 5–26 points |
| Impact profiles | 5 tiers: 5–8 · 9–12 · 13–17 · 18–22 · 23–26 (from "Earth Guardian" 🟢 to "Planetary Crisis" 🟣) |
| Derived metrics | CO₂/year, trees to offset, ice melted, water, warming contribution |
| Output | Dashboard in 10 languages + downloadable PDF report + share links (X, LinkedIn, WhatsApp) |

---

## 🔵 Key Features

- **Personalised score** from five habits: commute, diet, clothing purchases, device upgrades and household energy.
- **Reactive 3D globe** whose colour and per-category hotspots change with the answers.
- **Multi-metric breakdown** and a **category chart**.
- **Scenario comparison** of your estimate with a global average (4.8 t), a "sustainable" scenario (2.0 t) and a high-consumption scenario (8.5 t).
- **Rule-based recommendations** triggered when a category passes a threshold.
- **PDF report** and sharing buttons.
- **10 native languages** (pt, en, it, es, fr, de, zh, ar RTL, el, af).

---

## 🔬 Methodology

```
total_score = sum of the 5 answers (5–26)
CO₂ (t/year) = total_score × 0.8        → 4.0 to 20.8 t
Trees        = CO₂ × 45
Ice melted   = CO₂ × 3
Water (L)    = CO₂ × 2,000
Warming (°C) = total_score × 0.01
```
These are linear, illustrative coefficients for comparing users, not a life-cycle assessment.

---

## 🌐 10 native languages

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

Language selector in the app; the choice is kept in the URL (`?lang=xx`). Arabic is rendered right-to-left. All texts live in `translations.py`.

---

## ⚠️ Known Limitations / Transparency

- **Not a validated carbon calculator.** CO₂ = score × 0.8 is an arbitrary linear scale; the "trees", "ice", "water" and "warming" figures are fixed multiples of it with no stated source, so they are not independent estimates.
- **Floor on the result:** the lowest possible score (5) gives 4.0 t, so a user can never reach the 2.0 t "sustainable" scenario shown for comparison.
- **Benchmarks are hard-coded** (4.8 / 2.0 / 8.5 t) and not cited in the code.
- **Quiz coarse by design:** five answers cannot capture travel by air, housing, local grid mix or consumption in detail.
- **PDF and non-Latin scripts:** the PDF encoder is Latin-1, so Chinese, Arabic and Greek text (and some accented characters) may appear as "?" in the PDF.
- **The 3D globe** loads Globe.gl and textures from a public CDN (unpkg); it needs internet access.
- **No data are stored or sent;** answers live only in the browser session.
- An earlier README listed only PT/EN/ES; the app now has 10 languages.

---

## 🛠️ Tech Stack

Python 3.11 · Streamlit · Globe.gl / Three.js (WebGL, loaded from unpkg CDN) · Plotly · Pandas / NumPy · fpdf2 · custom dark CSS design system

---

## 📁 Repository Structure

```
carbon-footprint-tracker/
├── app.py               # Quiz, scoring, dashboard, PDF export (10 languages)
├── translations.py      # All texts in 10 languages
├── globe_component.py   # Reactive 3D globe (Globe.gl / Three.js)
├── requirements.txt
└── README.md · README.pt-BR.md · README.es.md
```

---

## 🚀 Run Locally

```bash
git clone https://github.com/amaurialmeida/carbon-footprint-tracker.git
cd carbon-footprint-tracker
pip install -r requirements.txt
streamlit run app.py
```

🔗 **Live app:** [carbon-footprint-tracker-tkfv5pthky3rk2gd8m9mm8.streamlit.app](https://carbon-footprint-tracker-tkfv5pthky3rk2gd8m9mm8.streamlit.app/)

---

## 📚 References

- Illustrative coefficients set by the author · Globe.gl / three-globe (unpkg) · general public benchmarks for per-capita CO₂ (not cited in code).

## 🔗 Academic / Professional Links

| Platform | Link |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Environmental Portfolio

Part of the author's environmental research portfolio: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2025–2026 · Amauri Almeida de Souza Junior · Portfolio Project
