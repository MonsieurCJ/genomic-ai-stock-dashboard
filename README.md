# Genomics & AI Drug Discovery Stock Dashboard (MIT / QMB Keynote)

An interactive, self-contained **24-Stock Fundamental & Technical Analysis Terminal** mapping publicly traded beneficiaries across the 6 biological and AI workflow stages of **Prof. Manolis Kellis's** (MIT / Broad Institute) keynote: *[AI for Genomic Medicine and Drug Discovery — Queenstown Molecular Biology (QMB)](https://www.youtube.com/watch?v=N_ZyPuAHWmo&t=1784s)*.

## Live Features

- **Permanent Side-by-Side Split Layout (`flex-row`)**:
  - **Left Sidebar (`360px`)**: Real-time search, multi-metric sort (*Analyst Upside %*, *24h Gainers %*, *Market Cap*, *RSI-14*, *Workflow Sector*), `★ Starred` Watchlist filter, 6 workflow sector filter pills, and 24 stock cards with live SVG mini sparklines.
  - **Right Information Window (`flex-1`)**: 4 switchable workspace views (`📊 Stock Dossier`, `🔥 Latest Trends & Heatmap`, `🔬 24-Stock Screener`, and `🧬 Keynote Workflow`).
- **Interactive SVG Technical Trend & Moving Average Charts**:
  - Dynamic 12-month price trajectory curve plotted against **50-Day SMA** and **200-Day SMA** reference lines with support/resistance bands and actionable trade setups.
- **In-Browser Data Persistence & Portability**:
  - Edit stock prices and technical metrics directly in the browser (`localStorage` backed), write custom per-stock investment notes, and export/import the database as **JSON** or **CSV**.
- **Editable Figma Design System Link**:
  - Direct link to the companion [Figma Design File](https://www.figma.com/design/D3ghJfe2v1s3RzEmVUkiYs) containing editable auto-layout frames, design token variables, and reusable components.

---

## 24-Stock Universe by Keynote Workflow Pillar

| Pillar | Tickers | Keynote Biological & Technological Role |
| :--- | :--- | :--- |
| **1. Choline & Medical Nutrition** *(29:44)* | `BCPC`, `DANOY` | Human choline salts (`VitaCholine®`) & medical synaptogenesis nutrition (`Souvenaid®`) supporting astrocyte/oligodendrocyte lipid resilience. |
| **2. Glial & Lipid CNS Biotech** *(10:15–14:25)* | `DNLI`, `ALEC`, `ALNY`, `VKTX` | BBB transport vehicles, TREM2 microglial modulation, CNS RNAi silencing, and selective TRβ hepatic mitochondrial lipid burning. |
| **3. High-Throughput Omics "Reading"** *(05:40–08:30)* | `TXG`, `ILMN`, `TECH` | Single-cell RNA-seq, spatial transcriptomics, high-throughput sequencing, and patient-derived 3D organoids. |
| **4. DNA "Writing" & Target Screening** *(18:10–22:45)* | `TWST`, `DHR`, `GNMSF`, `RVTY` | Silicon-synthesized oligo pools, gene synthesis, CRISPR perturbation libraries, and automated high-content screening. |
| **5. AI Drug Design & Biosimulation** *(38:15–66:16)* | `ABSI`, `RXRX`, `SDGR`, `NVDA`, `GOOGL`, `RLAY`, `CERT` | De novo generative antibodies, phenomics, physics-based molecular dynamics, AlphaFold 3 / BioNeMo compute, and QSP cardiac safety biosimulation. |
| **6. Commercial Large Pharma** | `LLY`, `ESALY`, `BIIB`, `NVO` | Global clinical & commercial leaders in anti-amyloid Alzheimer's therapies (`Leqembi`, `Kisunla`) and metabolic incretin/non-incretin franchises. |

---

## Quick Start & GitHub Pages Deployment

1. **Run Locally**: Open `index.html` directly in any modern web browser (zero build steps or server dependencies required).
2. **GitHub Pages**:
   - Push this repository to GitHub.
   - Go to **Settings → Pages** and select **Deploy from a branch (`main` / `/ (root)`)**.
   - Your dashboard will be live at `https://<your-username>.github.io/<repo-name>/`.

---

## Disclaimers

- **Financial Disclaimer**: Published strictly for educational, informational, and academic research purposes under the U.S. *Publisher's Exclusion*. Nothing herein constitutes investment, financial, legal, or tax advice.
- **Medical / FDA Disclaimer**: Statements regarding nutritional supplements (e.g., choline) reflect academic research discussions and have not been evaluated by the FDA to diagnose, treat, cure, or prevent any disease.
