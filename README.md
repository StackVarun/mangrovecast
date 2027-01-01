# MangroveCast

### See where mangroves may be lost. Know what to do. Act before it is too late.

![Hackcelerate](https://img.shields.io/badge/Hackcelerate-2027-7F62E3)
![Track](https://img.shields.io/badge/track-Environment%20%26%20Sustainability-2B8A5F)

**MangroveCast is a geospatial decision-support framework for India's east coast.** It will learn from satellite images taken between 1990 and 2025, predict mangrove conditions in 2030, 2035 and 2040, and turn each prediction into a plan: **what to do, where, and by when.**

> **Status:** idea and data-collection stage. We have no model results yet, and any example below is marked as an example.

---

## The problem

Mangroves help protect coastal villages from cyclones and floods, and they support fishing families. Tamil Nadu, Andhra Pradesh and Odisha have spent years restoring them, but the results are uneven.

| What the records show | Why it matters |
|---|---|
| Survival of planted mangroves ranged from **35% to 90%** across seven sites in the Mahanadi delta (1999–2003) (MSSRF Atlas, Orissa) | Similar work can succeed in one village and fail in another |
| Pichavaram fell from **640 to 372 ha** (1970–1987), while Krishna grew from **7,890 to 9,512 ha** (1996–2001) (MSSRF Atlases) | One plan cannot fit every place |
| Soil salt was **40–100 ppt** in degraded spots at MGR Nagar, Pichavaram, against **15–22 ppt** in healthy forest (MSSRF, 2004) | Standing, salty water stops new plants from growing |

**A map of past loss shows what is already gone. Officers also need to know which area may be next, and how long they have to act.**

## Our solution

- **Look back:** map mangroves every five years from 1990 to 2025.
- **Prove it:** learn from 1990–2015, predict 2025, and compare with the real 2025 map.
- **Look ahead:** predict 2030, 2035 and 2040, both with no action and with restoration.
- **Explain:** show which factors raised the risk in each area.
- **Act:** rank the areas, and give each one a likely cause, a suggested fix and a time window.
- **Check:** use location-tagged photos from villagers to follow saplings too small for satellites to see.

### What an officer would see

*Example only. These are not real results.*

| Area | Risk by 2035 | Likely cause | Suggested action | Act before |
|---|---|---|---|---|
| Site A | High | Standing salty water | Check and clear the canals | 2028–2030 |
| Site B | Medium | Cattle grazing | Protect young plants from October to January | 2030–2032 |
| Site C | Low | None found | Keep watching | – |

## What makes it different

Predicting mangrove change is not new, and we build on that research. Our focus is the step after the prediction.

- **From map to action:** every high-risk area gets a cause, a fix and a time window, not only a colour on a map.
- **Tested on a known year:** we check the model against 2025 before we trust it for 2030.
- **Honest time ranges:** we give a window such as 2028–2030, not one exact date.
- **Real restoration sites:** our list has 27 villages across six mangrove areas, taken from MSSRF atlases. A seventh area, Bhitarkanika, is our healthy comparison.
- **Satellite and village together:** satellites cover large areas, and villagers show what satellites miss.

## How it works

```mermaid
flowchart LR
    A[Landsat, Sentinel-1 and Sentinel-2] --> D[Satellite and site data]
    B[Global Mangrove Watch] --> D
    C[MSSRF site records] --> D
    D --> E[Past change maps 1990-2025]
    D --> F[Likely drivers: creeks, ponds, farms, villages]
    E --> G[Prediction model]
    F --> G
    G --> H[Test against real 2025 map]
    H --> I[Future maps 2030, 2035, 2040]
    E --> J[Restoration priority score]
    I --> J
    J --> K[Action plan: what, where, by when]
```

| Part | Planned tools |
|---|---|
| Satellite processing | Google Earth Engine, Landsat, Sentinel-1 (radar), Sentinel-2, ALOS PALSAR-2 |
| Prediction | CA-Markov and Random Forest (compared with Gradient Boosting and SVM) |
| Reasons for risk | SHAP |
| Backend and database | Flask, PostgreSQL with PostGIS |
| Web map | React, Leaflet |

## Who benefits

| User | Benefit |
|---|---|
| **Forest departments** | Visit the riskiest areas first |
| **Restoration NGOs** | Choose sites and methods with better evidence |
| **Village mangrove councils** | Report local problems and see why an area was chosen |
| **Coastal families** | Healthier mangroves for fishing and storm protection |

Around Muthupet alone, about **35,900 people** live in the villages that use the mangroves (MSSRF, 2004).

## Why it can be built

- **Free images:** Landsat, Sentinel-1 and Sentinel-2 cost nothing to use.
- **Ready-made maps to start from:** Global Mangrove Watch covers 1985–2025.
- **A clear first test:** an 8 ha plot in Pichavaram, planted in December 1995, with more than 80% survival recorded in 2003 (MSSRF, 2004).
- **Room to grow:** the same method can be tried on other coasts where maps and site records exist.

### Study areas

- **Tamil Nadu:** Pichavaram, Muthupet
- **Andhra Pradesh:** Godavari, Krishna
- **Odisha:** Mahanadi, Devi mouth, Bhitarkanika

## Challenges and our answers

| Challenge | Our answer |
|---|---|
| Clouds and tides change how a forest looks | Combine many dry-season images, and use radar, which sees through clouds |
| Satellites cannot measure soil salt directly | Use greenness and standing water as clues, then test the soil |
| A cyclone or new prawn farm can change the future | Give time ranges and update every year |
| Old field records | Test against the 2025 map and new field checks |

## References

- Selvam et al. (2002). *Atlas of Mangrove Wetlands of India: Part 1 - Tamil Nadu.* MSSRF.
- Ravishankar et al. (2004). *Atlas of Mangrove Wetlands of India: Part 2 - Andhra Pradesh.* MSSRF.
- Ravishankar et al. (2004). *Atlas of Mangrove Wetlands of India: Part 3 - Orissa.* MSSRF.
- Selvam et al. (2004). *Joint Mangrove Management in Tamil Nadu, Part 4: Mangrove Management Units.* MSSRF.
- Niceline et al. (2025). [Predicting Mangrove Degradation Under Anthropogenic and Climatic Stressors: Pichavaram](https://doi.org/10.5194/isprs-annals-X-5-W2-2025-439-2025). *ISPRS Annals.*
- Halder et al. (2021). [Monitoring and Prediction of Dynamics in Sundarban Forest using CA–Markov Chain Model](https://doi.org/10.1007/978-3-030-56542-8_18). Springer.
- [Global Mangrove Watch v4.1](https://zenodo.org/records/21346457), 1985–2025. Zenodo.
