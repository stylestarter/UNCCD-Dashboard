<div align="center">

<img src="assets/logo.svg" alt="GeoGuard logo" width="180"/>

# GeoGuard

### Predictive Land-Degradation Intelligence for the Sahel

**Restore the Sahel. Restore the Earth.**

*A full-stack decision-support platform built in 36 hours at **START Hack 2025** (St. Gallen, Switzerland) for the*
***United Nations Convention to Combat Desertification (UNCCD), G20 Global Land Initiative***

<br/>

![START Hack 2025](https://img.shields.io/badge/START%20Hack-2025-1b5e20?style=for-the-badge)
![Case Partner](https://img.shields.io/badge/Case%20Partner-UNCCD%20G20%20GLI-2e7d32?style=for-the-badge)
![Region](https://img.shields.io/badge/Region-Sahel%20%C2%B7%20Assaba-a1887f?style=for-the-badge)
![Build Time](https://img.shields.io/badge/Built%20in-36%20hours-388e3c?style=for-the-badge)

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![GeoTIFF](https://img.shields.io/badge/Raster-GeoTIFF-2e7d32?style=flat-square)
![Shapefile](https://img.shields.io/badge/Vector-Shapefile-795548?style=flat-square)
![ML](https://img.shields.io/badge/AI%2FML-Predictive%20Analytics-1b5e20?style=flat-square)

<br/>

<img src="assets/landing.png" alt="GeoGuard landing page" width="900"/>

<br/>

**[Overview](#overview)** ·
**[The Problem](#the-problem)** ·
**[Product Tour](#product-tour)** ·
**[Architecture](#system-architecture)** ·
**[Data](#data-sources)** ·
**[Methodology](#analytical-framework)** ·
**[Setup](#getting-started)** ·
**[Team](#team-and-acknowledgements)**

</div>

---

## Overview

**GeoGuard** is a geospatial decision-support system that turns more than a decade of satellite and census-derived raster data into **district-level, forward-looking intelligence on land degradation** in the Sahel, starting with the districts of the **Assaba region of Mauritania**.

District officials, regulators, and private stakeholders and investors can:

1. **Register against a District of Interest** and build a **Protected-Route profile** for it.
2. See **current district statistics**: population, degradation status, and the recommended intervention.
3. Get **AI-driven predictions** of how land degradation in the district is likely to develop.
4. Explore the **socioeconomic impacts** and a **ranked set of solutions** to reduce or reverse the projected degradation.

> [!IMPORTANT]
> Every component (data pipeline, analytics engine, API layer and frontend) was **engineered from scratch in 36 hours, with no templates or boilerplate**, in direct consultation with the UNCCD G20 Global Land Initiative leadership.

<div align="center">

| **7** | **10+** | **4** | **36 h** |
|:---:|:---:|:---:|:---:|
| dense geospatial datasets | years of longitudinal statistics | core predictive indicators | from concept to working product |

</div>

---

## Context and Recognition

- **Invited to START Hack 2025** at the START Summit in St. Gallen, Switzerland, **sponsored by our university**.
- **The only all-female team** selected and competing at the event.
- **Developed with the case partners directly**: the leadership of the **UNCCD G20 Global Land Initiative**.
- **36-hour timed build**: co-design with the case partners, ideation and invention, then full-stack implementation, ending in a product accessible through a web domain.

---

## The Problem

The Sahel is one of the most climate-exposed regions on Earth. It is a semi-arid belt where **rainfall variability, population growth, and land-use pressure** combine to drive **land degradation and desertification**. Decision-makers face three structural gaps:

| Gap | Consequence | GeoGuard's response |
|:---|:---|:---|
| **Data is fragmented**: raster archives sit in heavy, specialist formats (GeoTIFF, shapefiles) | Officials cannot get usable insight from the evidence that exists | A unified ingestion and processing pipeline across 7 datasets |
| **Analysis looks backwards** | Interventions arrive after degradation has set in | **Predictive** modelling of each district's future degradation state |
| **Insight is not actionable** | Statistics alone do not say *what to do* | District-specific **recommended solutions** |

This directly supports the UN **Land Degradation Neutrality (LDN)** agenda and **SDG Target 15.3**: *"By 2030, combat desertification, restore degraded land and soil… and strive to achieve a land degradation-neutral world."*

---

## Product Tour

<div align="center">
<img src="assets/demo.gif" alt="GeoGuard walkthrough" width="900"/>
<br/><sub>Walkthrough: landing page, registration, and live switching between district dashboards.</sub>
</div>

<br/>

### 1. Onboarding and district registration

Users create an account tied to their **District of Interest**, chosen from the districts of the Assaba region (Aghorat, Barkeiwel, Blajmil, Bou Lahrath, Boumdeid, Kiffa, Kankossa and more).

<table>
<tr>
<td width="50%"><img src="assets/registration.png" alt="Registration screen"/></td>
<td width="50%"><img src="assets/district-selection.png" alt="District selection"/></td>
</tr>
<tr>
<td align="center"><sub>Registration</sub></td>
<td align="center"><sub>District of Interest selection</sub></td>
</tr>
</table>

### 2. District intelligence dashboard

Each district gets its own dashboard with **current statistics**, a **degradation status**, a **recommended solution**, and a **Future AI Predictions** panel. Officials can switch districts from the sidebar to compare them instantly.

<div align="center">
<img src="assets/dashboard-aghorat.png" alt="Aghorat district dashboard" width="900"/>
</div>

<table>
<tr>
<td width="50%"><img src="assets/dashboard-barkeiwel.png" alt="Barkeiwel district dashboard"/></td>
<td width="50%"><img src="assets/dashboard-blajmil.png" alt="Blajmil district dashboard"/></td>
</tr>
<tr>
<td align="center"><sub>Barkeiwel: severe degradation, soil regeneration and erosion control</sub></td>
<td align="center"><sub>Blajmil: stable, sustainable agriculture practices</sub></td>
</tr>
</table>

| District | Population | Degradation status | Recommended solution | AI prediction (example output) |
|:---|---:|:---:|:---|:---|
| Aghorat | 20,000 | Moderate | Reforestation and water conservation | 10% increase in land degradation by 2030 without preventive measures |
| Barkeiwel | 35,000 | Severe | Soil regeneration and erosion control | Up to 30% improvement in vegetation cover with afforestation programmes |
| Blajmil | 15,000 | Stable | Sustainable agriculture practices | Water scarcity may affect farming unless innovative irrigation is adopted |

### Application routes

| Route | View |
|:---|:---|
| `/` | Landing page |
| `/register` | Account creation with District of Interest |
| `/login` | Sign-in |
| `/dashboard` | District intelligence dashboard |
| `/prediction` | Predictive analytics view |

---

## System Architecture

```mermaid
flowchart LR
    subgraph DATA["Geospatial Data Layer"]
        A1[(GPP<br/>GeoTIFF)]
        A2[(Precipitation<br/>GeoTIFF)]
        A3[(Gridded Population<br/>GeoTIFF)]
        A4[(Land Cover<br/>Classification)]
        A5[(Streamwater<br/>Shapefile)]
        A6[(Roads<br/>Shapefile)]
        A7[(Administrative<br/>Boundaries)]
    end

    subgraph PIPE["Processing and Analytics Engine"]
        B1[Raster ingestion<br/>and reprojection]
        B2[Zonal statistics<br/>per district]
        B3[Algorithmic EDA<br/>and trend detection]
        B4[Degradation<br/>Risk Index]
        B5[Predictive<br/>Model]
        B6[Solution<br/>Generator]
    end

    subgraph API["Backend API"]
        C1[REST endpoints]
    end

    subgraph UI["React Frontend"]
        D1[Register / Login]
        D2[District dashboard]
        D3[Socioeconomic impacts]
        D4[Predictions]
    end

    DATA --> B1 --> B2 --> B3 --> B4 --> B5 --> B6
    B5 --> C1
    B6 --> C1
    C1 <--> D1
    C1 --> D2 & D3 & D4
```

---

## Data Sources

Seven high-density geospatial datasets were analysed, processed, and visualised **recursively** across the study period:

| # | Dataset | Type | Format | Role in the model |
|:-:|:---|:---|:---:|:---|
| 1 | **Gross Primary Productivity (GPP)** | Continuous raster | GeoTIFF | Vegetation productivity, the main degradation signal |
| 2 | **Precipitation** | Continuous raster | GeoTIFF | Climatic driver and normalisation baseline |
| 3 | **Gridded Population** | Continuous raster | GeoTIFF | Anthropogenic pressure |
| 4 | **Land Cover Classification** | Categorical raster | GeoTIFF | Land-use transitions (e.g. vegetation to barren) |
| 5 | **Streamwater** | Vector (lines) | Shapefile | Water access and hydrological vulnerability |
| 6 | **Roads** | Vector (lines) | Shapefile | Accessibility and route protection |
| 7 | **Administrative and auxiliary layers** | Vector / raster | Shapefile / GeoTIFF | District boundaries and context |

> [!NOTE]
> The raw datasets are **not included in this repository** because of their size (multi-band, multi-year GeoTIFF rasters and shapefiles). See [Getting Started](#getting-started) for how to place them locally.

---

## Analytical Framework

The analytics engine converts pixel-level time series into district-level indicators, combines them into a composite risk score, and projects that score forward in time.

### 1. Zonal aggregation to districts

For each district $D$ with pixel set $\Omega_D$, and each variable $X$ at time $t$, we compute an area-weighted zonal mean:

```math
\bar{X}_{D,t} \;=\; \frac{\sum_{p \in \Omega_D} w_p \, X_{p,t}}{\sum_{p \in \Omega_D} w_p}
```

where $w_p$ is the valid-area weight of pixel $p$. No-data and masked pixels get $w_p = 0$.

### 2. Rain-use efficiency (climate-adjusted productivity)

In drylands, a fall in vegetation productivity can come from **low rainfall** as well as from **true degradation**. To separate the two, we normalise productivity by precipitation:

```math
\mathrm{RUE}_{D,t} \;=\; \frac{\overline{\mathrm{GPP}}_{D,t}}{\bar{P}_{D,t}}
```

A persistent fall in $\mathrm{RUE}$ while rainfall stays stable suggests **human-driven degradation** rather than climatic variability.

### 3. Standardised anomalies

Each indicator is expressed as a deviation from the district's own historical baseline:

```math
z_{D,t}^{(X)} \;=\; \frac{\bar{X}_{D,t} - \mu_{D}^{(X)}}{\sigma_{D}^{(X)}}
```

where $\mu_D^{(X)}$ and $\sigma_D^{(X)}$ are the mean and standard deviation over the reference period.

### 4. Trend detection

Long-term direction is estimated with the robust **Theil–Sen slope estimator**, which tolerates the outliers common in remote-sensing time series:

```math
\hat{\beta}_D \;=\; \operatorname*{median}_{i<j} \left( \frac{\bar{X}_{D,t_j} - \bar{X}_{D,t_i}}{t_j - t_i} \right)
```

Significance is tested with the **Mann–Kendall statistic**:

```math
S \;=\; \sum_{i=1}^{n-1} \sum_{j=i+1}^{n} \operatorname{sgn}\!\left(\bar{X}_{D,t_j} - \bar{X}_{D,t_i}\right)
```

### 5. Land-cover transition dynamics

Categorical land-cover change between periods $t_0$ and $t_1$ is summarised as a transition matrix $\mathbf{T}$, where

```math
T_{ij} \;=\; \frac{\big|\{\,p \in \Omega_D : c_{p,t_0} = i,\; c_{p,t_1} = j\,\}\big|}{\big|\{\,p \in \Omega_D : c_{p,t_0} = i\,\}\big|}
```

gives the share of pixels moving from class $i$ to class $j$. Transitions toward *barren* or *sparse vegetation* classes count as **degradation flows**.

### 6. Composite Degradation Risk Index (DRI)

Normalised indicators are combined into a single interpretable score:

```math
\mathrm{DRI}_{D,t} \;=\; \sigma\!\left( \alpha_1 \, \tilde{z}^{(\mathrm{RUE})}_{D,t} \;+\; \alpha_2 \, \tilde{z}^{(\mathrm{Pop})}_{D,t} \;+\; \alpha_3 \, \Delta_{D,t}^{(\mathrm{LC})} \;+\; \alpha_4 \, \tilde{z}^{(P)}_{D,t} \right),
\qquad
\sigma(u) = \frac{1}{1+e^{-u}}
```

where $\tilde{z}$ are sign-aligned anomalies (higher means higher risk), $\Delta^{(\mathrm{LC})}$ is the net degradation-flow share from the transition matrix, and $\sum_k \alpha_k = 1$. This gives $\mathrm{DRI} \in (0,1)$, which the dashboard maps to the **Degradation Status** shown for each district:

| DRI range | Degradation status | Interpretation |
|:---:|:---:|:---|
| $[0.00,\ 0.33)$ | **Stable** | No significant degradation signal |
| $[0.33,\ 0.66)$ | **Moderate** | Sustained early-warning indicators |
| $[0.66,\ 1.00]$ | **Severe** | Urgent intervention recommended |

### 7. Predictive forecasting

Future district states are projected from the engineered feature vector $\mathbf{x}_{D,t}$:

```math
\widehat{\mathrm{DRI}}_{D,\,t+h} \;=\; f_{\theta}\!\left(\mathbf{x}_{D,t},\, \mathbf{x}_{D,t-1},\, \dots,\, \mathbf{x}_{D,t-k}\right)
```

where $h$ is the forecast horizon, $k$ the look-back window, and $f_\theta$ a model fitted on the historical panel to minimise

```math
\mathcal{L}(\theta) \;=\; \frac{1}{N}\sum_{D,t}\Big(\mathrm{DRI}_{D,t+h} - \widehat{\mathrm{DRI}}_{D,t+h}\Big)^2 .
```

### 8. Intervention prioritisation

Candidate interventions $a \in \mathcal{A}$ (reforestation and water conservation, soil regeneration and erosion control, sustainable agriculture, irrigation, route protection) are ranked by expected risk reduction per unit cost:

```math
a^{*}_D \;=\; \arg\max_{a \in \mathcal{A}} \; \frac{\widehat{\mathrm{DRI}}_{D,t+h} \;-\; \widehat{\mathrm{DRI}}_{D,t+h}^{\,(a)}}{c_a}
```

<!--
  NOTE TO SELF: adjust the weights α_k, the tier thresholds, the model f_θ
  (e.g. linear regression, random forest, gradient boosting, LSTM) and the
  intervention set 𝒜 so they match exactly what was implemented in the backend.
-->

---

## Repository Structure

```text
geoguard/
├── frontend/                  # React application
│   ├── public/                # Static assets: images, logo, backgrounds
│   ├── src/
│   │   ├── components/        # Reusable UI components
│   │   ├── *.js               # Views: landing, register, login, dashboard, prediction
│   │   └── *.css              # Styling and layout
│   └── package.json
│
├── backend/
│   ├── api/                   # API integration and route handlers
│   ├── processing/            # Raster/vector ingestion, zonal stats, EDA
│   ├── models/                # Risk index and predictive model
│   └── ...
│
├── assets/                    # README screenshots and demo GIF
│
├── data/                      # Not tracked: place datasets here locally
│   ├── gpp/
│   ├── precipitation/
│   ├── population/
│   ├── landcover/
│   ├── streamwater/
│   └── roads/
│
└── README.md
```

**Included**

| Component | Contents |
|:---|:---|
| **Frontend** | `src/` (JavaScript and CSS source and more) and `public/` (images and static assets) |
| **Backend** | Server logic and data processing |
| **API integration** | Endpoints connecting the analytics engine to the dashboard |

**Not included**

| Component | Reason |
|:---|:---|
| `node_modules/` | Hundreds of dependency files, recreated with `npm install` |
| **7 geospatial datasets** | Extremely dense GeoTIFF rasters and shapefiles, far beyond repository size limits |

---

## Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (LTS) and npm
- The geospatial datasets placed under `data/` (see structure above)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/geoguard.git
cd geoguard

# 2. Install frontend dependencies
cd frontend
npm install

# 3. Install backend dependencies
cd ../backend
npm install
```

### Run locally

```bash
# Terminal 1: backend
cd backend
npm start

# Terminal 2: frontend
cd frontend
npm start
```

Then open **`http://localhost:3000`** in your browser.

> [!TIP]
> If a dataset is missing, the related panels will not render. Check that every folder in `data/` holds the expected GeoTIFF or shapefile bundle (`.shp`, `.shx`, `.dbf`, `.prj`).

---

## Impact and Future Work

- **Policy alignment:** a quantitative tool supporting **Land Degradation Neutrality** commitments and **SDG 15.3** reporting.
- **Scalability:** the pipeline is region-agnostic and can extend from Assaba to the wider Sahel and other drylands (Horn of Africa, Central Asia, the Mediterranean).
- **Next steps:**
  - [ ] Add soil organic carbon, the third SDG 15.3.1 sub-indicator
  - [ ] Uncertainty quantification on forecasts (prediction intervals)
  - [ ] Interactive map layer for Protected-Route visualisation
  - [ ] Automated ingestion of new satellite releases
  - [ ] Multilingual interface (French and Arabic) for Sahelian stakeholders

---

## Team and Acknowledgements

Built by the **only all-female team** at START Hack 2025, with the support of our university.

<!-- Add team members, e.g.:
| Name | Role | GitHub | LinkedIn |
|:---|:---|:---:|:---:|
| Chloe Monique Quevedo | Data science and analytics | @... | ... |
-->

**With gratitude to:**

- **[Devashree Niraula](https://www.linkedin.com/in/devashree-niraula-1916a91b4/)**, our guide and G20 GLI case partner.
- **[Dr. Mohamed Abd salam El Vilaly](https://www.linkedin.com/in/dr-mohamed-abd-salam-el-vilaly-324a4b23/)**, Programme Officer, Information Management, G20 Global Land Initiative, for his personal support and informatic research guidance.
- **[START Global](https://www.linkedin.com/company/startglobal/)**, for hosting START Hack and the START Summit in St. Gallen.
- The **[United Nations](https://www.linkedin.com/company/united-nations/)** and the **[UNCCD G20 Global Land Initiative](https://www.linkedin.com/company/g20-global-land-initiative/)**, for the challenge and the trust.

> *Your team's recognition of a woman's perspective, and of the ability to analyse beyond given patterns, meant a great deal to us. We will carry that motivation forward as we work to open the way for women and young innovators in STEM.*

---

<div align="center">

<img src="assets/logo.svg" alt="GeoGuard" width="48"/>

**GeoGuard · Restore the Sahel. Restore the Earth.**

<sub>Data science and AI, applied for the common good.</sub>

</div>
