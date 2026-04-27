# 🌍 Life Cycle Assessment (LCA) of Direct Air Capture (DAC)

> A cradle-to-gate **Life Cycle Assessment** of a liquid solvent-based Direct Air Capture system using KOH solution, evaluated using **ReCiPe 2016 Endpoint (H)** and **EDP (2018)** impact methods.

---

## 📌 Overview

This literature survey and LCA study was conducted as part of the **Sustainability Assessment (LCA) for Biofuels** course at **Otto von Guericke Universität Magdeburg**, Faculty for System and Process Engineering.

| Parameter | Detail |
|-----------|--------|
| Group | MISADA |
| Lecturer | Dr. Liisa Rihko-Struckmann |
| Date | 20 April 2025 |
| Assessment type | Cradle-to-gate LCA |
| Software | OpenLCA / SimaPro (ReCiPe & EDP) |
| Functional unit | 1 tonne of atmospheric CO₂ captured and stored |

---

## 🎯 Goal and Scope

To assess the **life-cycle environmental impacts** of a liquid solvent-based DAC system that uses a strong base (KOH) to capture atmospheric CO₂ and permanently store it.

### System Boundary — 4 Unit Operations

```
Ambient Air
     ↓
[1] Air Contactor  →  K₂CO₃ solution
     ↓
[2] Pellet Reactor  →  CaCO₃ pellets + KOH recycled
     ↓
[3] Calciner  →  Pure CO₂ + CaO
     ↓
[4] Slaker  →  Ca(OH)₂ recycled to Pellet Reactor
     ↓
CO₂ Compression & Storage
```

---

## ⚗️ Key Process Data

| Parameter | Value |
|-----------|-------|
| System lifetime | 20 years |
| Carbon capture efficiency | 42% |
| Solvent | KOH (Potassium Hydroxide) |
| Calciner temperature | ~900°C |
| Assessment boundary | Cradle-to-gate |

---

## 🔬 Inventory Analysis — Unit Operations

### 4.1 Air Contactor
**Reaction:** CO₂ (air) + 2KOH (aq) → K₂CO₃ (aq) + H₂O

| Type | Stream | Quantity | Unit |
|------|--------|----------|------|
| Input | Ambient Air | 1505 | Tonne / tonne CO₂ |
| Input | KOH | 82 | kg / tonne CO₂ |
| Input | Pump Energy | 0.2 | GJ / tonne CO₂ |
| Input | Fan Energy | 0.315 | GJ / tonne CO₂ |
| Input | Water | 8118 | kg / tonne CO₂ |
| Output | K₂CO₃ Solution | 1.33 | Tonne / tonne CO₂ |
| Output | Evaporated Water | 0.1 | Tonne / tonne CO₂ |
| Output | Heat (waste) | minor | — |

---

### 4.2 Pellet Reactor
**Reaction:** K₂CO₃ (aq) + Ca(OH)₂ (s) → 2KOH (aq) + CaCO₃ (s)

| Type | Stream | Quantity | Unit |
|------|--------|----------|------|
| Input | K₂CO₃ Solution | 1.33 | Tonne / tonne CO₂ |
| Input | Ca(OH)₂ | 0.55 | Tonne / tonne CO₂ |
| Input | Electricity | 0.5 | GJ / tonne CO₂ |
| Input | Water | 0.2 | Tonne / tonne CO₂ |
| Output | Solid CaCO₃ Pellets | 1.0 | Tonne / tonne CO₂ |
| Output | KOH Solution (recycled) | 1.0 | Tonne / tonne CO₂ |
| Output | Evaporated Water | 0.1 | Tonne / tonne CO₂ |

---

### 4.3 Calciner
**Reaction:** CaCO₃ (s) → CaO (s) + CO₂ (g) at ~900°C

| Type | Stream | Quantity | Unit |
|------|--------|----------|------|
| Input | CaCO₃ Pellets | 1.0 | Tonne / tonne CO₂ |
| Input | Oxygen | 0.2 | Tonne / tonne CO₂ |
| Input | Cooling Water | 1.0 | Tonne / tonne CO₂ |
| Input | Thermal Energy | 6.0 | GJ / tonne CO₂ |
| Input | Electricity | 0.9 | GJ / tonne CO₂ |
| Output | CO₂ (pure) | 1.0 | Tonne / tonne CO₂ |
| Output | Solid CaO | 1.56 | Tonne / tonne CO₂ |
| Output | Waste Heat | 1.0 | GJ / tonne CO₂ |

---

### 4.4 Slaker
**Reaction:** CaO (s) + H₂O (l) → Ca(OH)₂ (s)

| Type | Stream | Quantity | Unit |
|------|--------|----------|------|
| Input | CaO | 0.6 | Tonne / tonne CO₂ |
| Input | Water | 0.2 | Tonne / tonne CO₂ |
| Input | Electricity | 0.081 | GJ / tonne CO₂ |
| Output | Ca(OH)₂ (recycled) | 0.75 | Tonne / tonne CO₂ |
| Output | Heat (exothermic) | 1.2 | MJ / tonne CO₂ |

---

## 📊 Life Cycle Impact Assessment Results

### Method 1 — ReCiPe 2016 Endpoint (H)

| Impact Category | Reference Unit | Result |
|----------------|---------------|--------|
| Fine particulate matter formation | DALY | 0.014645 |
| Fossil resource scarcity | USD2013 | 0 |
| Freshwater ecotoxicity | species.yr | 3.878E-10 |
| Freshwater eutrophication | species.yr | 4.216E-08 |
| Global warming, Freshwater ecosystems | species.yr | 1.268E-09 |
| **Global warming, Human health** | **DALY** | **0.015385** |
| Global warming, Terrestrial ecosystems | species.yr | 4.642E-05 |
| Human carcinogenic toxicity | DALY | 1.613E-05 |
| Human non-carcinogenic toxicity | DALY | 0.000257 |
| Ionizing radiation | DALY | 5.301E-06 |
| Land use | species.yr | 2.729E-10 |
| Marine ecotoxicity | species.yr | 6.871E-10 |
| Marine eutrophication | species.yr | 5.216E-10 |
| **Mineral resource scarcity** | **USD2013** | **4.449** |
| Ozone formation, Human health | DALY | 3.168E-05 |
| Ozone formation, Terrestrial ecosystems | species.yr | 4.514E-06 |
| Stratospheric ozone depletion | DALY | 1.220E-06 |
| Terrestrial acidification | species.yr | 1.687E-05 |
| Terrestrial ecotoxicity | species.yr | 1.001E-07 |
| Water consumption, Aquatic ecosystems | species.yr | 1.335E-11 |
| Water consumption, Human health | DALY | 4.906E-05 |
| Water consumption, Terrestrial ecosystem | species.yr | 2.984E-07 |

---

### Method 2 — EDP (2018)

| Impact Category | Reference Unit | Result |
|----------------|---------------|--------|
| Abiotic depletion, elements | kg Sb eq | 0.018965 |
| Abiotic depletion, fossil fuels | MJ | 0 |
| Acidification | kg SO₂ eq | 99.1749 |
| Eutrophication | kg PO₄ eq | 9.891598 |
| **Global warming (GWP100a)** | **kg CO₂ eq** | **16389.13** |
| Ozone layer depletion (ODP) | kg CFC-11 eq | 0.001047 |
| Photochemical oxidation | kg NMVOC | 29.17347 |
| **Water scarcity** | **m³ eq** | **948.9181** |

---

## 🔍 Key Findings

### Major Environmental Hotspots
1. **Global warming (GWP100a) = 16,389 kg CO₂ eq** per tonne CO₂ captured — strongly dependent on energy source used
2. **Water scarcity = 948.9 m³ eq** — driven by water-intensive process stages especially air contactor
3. **Acidification = 99.17 kg SO₂ eq** — linked to energy supply chain emissions
4. **Mineral resource scarcity = 4.45 USD2013** — from KOH and chemical production

### Dominant Contributors Across Impact Categories
| Impact | Main Driver |
|--------|------------|
| Freshwater ecotoxicity | Container glass production + oxygen supply |
| Global warming | Calciner energy + oxygen production |
| Eutrophication | Container glass + oxygen production |
| Water scarcity | Electricity (hydro) + oxygen production |
| Land use | Electricity from hydro power |
| Ozone formation | Container glass + oxygen production |

---

## 🏁 Conclusion

The LCA analysis using **ReCiPe 2016 Endpoint (H)** and **EDP (2018)** shows:

✅ DAC provides **climate benefits** by capturing and storing CO₂  
⚠️ However, it introduces **environmental trade-offs** in other categories  
⚠️ **GWP100a = 16,389 kg CO₂ eq** per tonne captured — net benefit only achievable with **low-carbon energy**  
⚠️ **Water scarcity** and **eutrophication** are significant concerns from chemical and material production  
⚠️ **Freshwater ecotoxicity** mainly linked to KOH and oxygen supply chains  

> The overall sustainability of DAC depends critically on transitioning to **low-carbon energy sources** and minimizing resource intensity across the full life cycle.

---

## 🗂️ File Structure

```
📁 lca-direct-air-capture/
│
├── README.md               ← This file
├── LCA_DAC_.pdf            ← Full literature survey and LCA report (16 pages)
│
└── 📄 Report Contents
    ├── Section 1   - Goal and Scope
    ├── Section 2   - System Boundary (cradle-to-gate)
    ├── Section 3   - Functional Unit
    ├── Section 4   - Inventory (all 4 unit operations)
    ├── Section 5.1 - ReCiPe 2016 Endpoint (H) results + 7 figures
    ├── Section 5.2 - EDP (2018) results + 2 figures
    ├── Section 6   - Conclusion
    └── Section 7   - References (7 peer-reviewed sources)
```

---

## 👥 Authors

| Name | Matriculation No. |
|------|-------------------|
| Mihir Dhirajbhai Rabadiya | 246119 |
| **Satyambhai Sureshbhai Shihora** | **244776** |
| Dainik Himmatbhai Savaliya | 244918 |

**Faculty:** System and Process Engineering — Otto von Guericke Universität Magdeburg  
**Course:** Sustainability Assessment (LCA) for Biofuels  
**Supervisor:** Dr. Liisa Rihko-Struckmann

[LinkedIn](https://www.linkedin.com/in/satyamshihora/) · [GitHub](https://github.com/sshihora13)

---

## 📚 References

1. Socolow, R. et al. *Direct Air Capture of CO₂ With Chemicals* — APS Panel (2011)
2. Madhu, K. et al. *Understanding environmental trade-offs of DAC through comparative LCA* — Nature Energy (2021)
3. Terlouw, T. et al. *Life Cycle Assessment of Direct Air Carbon Capture and Storage* — ES&T (2021)
4. Badger, N. et al. *Cradle-to-gate LCA of green methanol using DAC* (2024)
5. Breyer, C. et al. *Life cycle analysis of hybrid DAC and water extraction* — Mitigation & Adaptation (2020)
6. Madhu, K. et al. *Supplementary information — comparative LCA of DAC* — Nature Energy (2021)
7. McQueen, N. et al. *A review of DAC: scaling up commercial technologies* — IOP Science (2021)

---

## 📝 License

This project is open source and available under the [MIT License](LICENSE).
