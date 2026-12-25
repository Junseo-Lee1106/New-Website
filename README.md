# AtlasUV: Geospatial Optimization of Mobile Ophthalmic Clinics in Tinghir, Morocco

A multi-phase geospatial analysis (MCDA) to identify optimal mobile clinic deployment sites in **Tinghir Province (Drâa-Tafilalet, Morocco)**, integrating UV exposure, healthcare accessibility, population density, terrain slope, and road network constraints.

---

## 📌 Project Overview
- **Goal:** Prioritize mobile clinic and outreach sites for UV-related ophthalmic care (e.g., cataracts, pterygium) in underserved mountainous areas.
- **Region:** Tinghir Province, Drâa-Tafilalet, Morocco
- **Key Outcome:** Transitioned from a naive elevation-based scoring model to a realistic **Hub-and-Spoke (Core Hub + Outreach)** deployment strategy accounting for road networks, terrain slope, and a minimum 6-person medical team's logistics.

---

## 🗂️ Methodology (Phase 1–4)
1. **Phase 1–2 (Baseline Priority Index):** Grid-based (`0.02°`) scoring using elevation-derived UV risk and distance to hospitals/ophthalmic specialists (Baseline 50/30/20 vs. Equal weight sensitivity check).
2. **Phase 3 (Hotspot Scoring):** Integrated high-resolution **WorldPop** population density to identify top 10 mobile clinic targets.
3. **Phase 4 (Refined UV & Field Accessibility):**
   - Replaced categorical elevation scores with continuous **Refined UV Index** using **NASA POWER API** (`ALLSKY_SFC_UV_INDEX`, albedo, cloud cover) + DEM elevation correction.
   - Contextualized socioeconomic vulnerability with **HCP EMO 2026 Q3** data (Drâa-Tafilalet: 30.2% labor participation, 14.7% strict unemployment).
   - Evaluated vehicle feasibility for 7 target sites (5 common core sites + 2 northern valley sites) using **OpenStreetMap (OSMNx)** road networks and **DEM-based slope analysis**.

---

## 📊 Key Findings & Deployment Strategy

| Site | Role | Elev. (m) | Pop. | Nearest Road (m) | Mean Slope (%) | Strategy |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Core_4** | **Main Hub** | 1,783 | 2,107 | 89.9 (`secondary`) | 9.0% | Base camp for 6-person team & small van |
| **Core_1, 2, 5** | Outreach | 1,808–1,907 | 2,398–3,996 | 104.2–974.7 | 9.0–15.0% | Rotating outreach (4WD / light vehicle) |
| **Core_3, Valley_B** | Priority Remote Outreach | 2,000–2,269 | 870–1,332 | 34.0–432.9 | 30.2–34.5% | Portable equipment + minimal team |
| **Valley_A** | **Dropped** | 2,054 | 3,900 | 51.6 | 16.9% | Excluded (existing hospital within 17 min by car) |

> **Why Hub-and-Spoke?** All 7 top-priority sites sit at 9.0–34.5% mean slope, making large mobile clinic buses impractical. Establishing **Core_4** as the hub and deploying lightweight outreach teams resolves both terrain and 6-person logistics constraints.

---

## 🖼️ Key Visualizations
*(이미지를 `images/` 폴더에 넣고 경로만 맞추면 됩니다)*
- `images/tinghir_p3_vs_p4_comparison.png` — Elevation-based UV vs. Refined UV & Top 10 Overlap
- `images/tinghir_phase4_sites_zoom_roads.png` — Close-up of Core 1–5 & Valley A, B with OSM Road Network

---

## 🛠️ Data & Tech Stack
- **Data:** WorldPop, OpenTopography (DEM), NASA POWER API, HCP EMO 2026 Q3, OpenStreetMap
- **Tech Stack:** Python (Google Colab), GeoPandas, OSMNx, Rasterio, NetworkX, Pandas, NumPy, Matplotlib

---

## ⚠️ Limitations
- **NASA POWER resolution (`0.5° × 0.625°`)** limits micro-scale topographic UV variation.
- **No direct ophthalmic prevalence data**; UV, elevation, density, and access are used as proxy indicators.
- Seasonal road disruptions (rain/winter) and local social factors (e.g., weekly *souk* market days) require on-site validation.

---

## 📝 Blog Post
- Read the full analysis walkthrough: `[https://blog.naver.com/notacommonthinker/224527326762]`
