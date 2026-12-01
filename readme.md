# Global Viral & High-CPC Blog Topic Predictor

![Python](https://img.shields.io/badge/Python-3.12-blue?style=flat-square&logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Random%20Forest-orange?style=flat-square&logo=scikit-learn)
![Model Stability](https://img.shields.io/badge/CV%20Stability-88.1%25-brightgreen?style=flat-square)
![Colab](https://img.shields.io/badge/Jupyter%20%2F%20Colab-Notebook-F9AB00?style=flat-square&logo=googlecolab)

An end-to-end Machine Learning and real-time content intelligence pipeline engineered to discover **High-CPC AdSense** and **Google Discover-ready** blog topics across Tier-1 markets (**USA, UK/London**) and high-volume regions (**Bangladesh**).

---

## Overview
Identifying profitable blogging topics requires balancing real-time search velocity with advertiser CPC demand and low keyword competition. This notebook automates the entire research workflow by ingesting live multi-geo trend spikes, filtering out non-monetizable sports/betting noise, scoring commercial intent via a **Cross-Validated Random Forest Classifier (`88.1%` stability)**, and exporting ready-to-publish SEO content blueprints.

## Core Architecture & Features
- **Multi-Geo Live Data Ingestion:** Pulls real-time search trends from Google Trends RSS (`US`, `GB`, `BD`), YouTube/Google Search Autocomplete (`client=youtube`), and Global Breaking Tech News feeds without rate-limit blocks.
- **Automated Noise & Regex Filtering:** Eliminates irrelevant sports fixtures (`vs`), betting terms, and single-word ambiguous queries to isolate high-retention blog concepts.
- **AdSense CPC & Competition Feature Engineering:**
  - Classifies commercial intent into CPC tiers (`Ultra High $3–$10+`, `High $1–$4`, `Standard $0.30–$1`).
  - Awards long-tail low-competition bonuses for 3–6 word queries optimized for fast indexing on Blogger/CMS platforms.
  - Applies Tier-1 geo multipliers (`USA`, `UK/London`, `Global`).
- **Automated Content Blueprint Generator:** Outputs High-CTR headlines, 3-part H2 SEO outlines, and exports daily actionable reports (`daily_blog_blueprint_YYYY-MM-DD.csv`).

## Sample Output Blueprint (`2026-12-01`)

| Score | Region | CPC Tier | Focus Keyword | Suggested High-CTR Title |
| :--- | :--- | :--- | :--- | :--- |
| **88.6** | Global (US/UK) | Ultra High ($3-$10+) | `how to make money online` | How To Make Money Online: Step-by-Step Guide That Actually Works in 2026 |
| **88.6** | Global (US/UK) | Ultra High ($3-$10+) | `new ai tools` | New Ai Tools: How It Can Save You Hours Every Week (Full Breakdown) |
| **83.9** | Global (US/UK) | Ultra High ($3-$10+) | `new ai tools 2026` | New Ai Tools 2026: How It Can Save You Hours Every Week (Full Breakdown) |
| **83.9** | Global (US/UK) | Ultra High ($3-$10+) | `cybersecurity tips for beginners` | Cybersecurity Tips For Beginners: Step-by-Step Guide That Actually Works in 2026 |
| **78.6** | Global (US/UK) | High ($1-$4) | `best tech gadgets 2026` | Best Tech Gadgets 2026: Key Insights, Latest Updates & What Comes Next |

## Repository Structure
```text
discover-global-viral-blog-predictor/
├── Discover_Global_Viral_Blog_Predictor.ipynb  # Interactive data ingestion, feature engineering & ML notebook
├── discover_viral_blog_predictor.pkl           # Pre-trained Random Forest model artifact (150 estimators)
├── daily_blog_blueprint_2026-12-01.csv         # Sample daily SEO & AdSense content blueprint export
└── readme.md                                   # Project documentation
```

## Quick Start
1. **Open in Google Colab or Jupyter Notebook:**
   Upload or open `Discover_Global_Viral_Blog_Predictor.ipynb` in Google Colab and click **Runtime > Run all** to fetch live trends and export the daily CSV content blueprint.
2. **Clone Locally:**
   ```bash
   git clone [https://github.com/Mukitu/discover-global-viral-blog-predictor.git](https://github.com/Mukitu/discover-global-viral-blog-predictor.git)
   cd discover-global-viral-blog-predictor
   ```
3. **Load the Pre-Trained Model for Inference:**
   ```python
   import joblib
   model = joblib.load("discover_viral_blog_predictor.pkl")
   ```

## Tech Stack
- **Environment & Language:** Python 3.12, Jupyter Notebook / Google Colab
- **Machine Learning & Data:** Scikit-Learn, Pandas, NumPy, Joblib
- **Data Extraction:** REST APIs, XML/RSS Parsing, JSONP Extraction

---

## Author
**Mukitu Islam Nishat**  
Founder & Director, [MukiSoft Technology](https://mukisoft.tech) | AI Engineer & Full-Stack Developer  
GitHub: [@Mukitu](https://github.com/Mukitu)