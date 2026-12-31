# UK Freight Fleet Cost & Carbon Linear Optimisation (Python PuLP + HiGHS)

**Aston University — MSc Business Analytics Portfolio (Repo 5)**  
**Modules Mapped:** `BBM126` Programming for Data Analytics & `BBM116` Operations & Supply Chain Analytics  
**Author:** Amardeep

---

## 1. Executive Summary & Commercial Impact (£ GBP)
* **Cost Minimization Headline:** Formulated and solved a multi-constraint Linear Programming (LP) model in **Python (`PuLP` + `HiGHS`)** across 6 UK freight corridors (`2,000` quarterly pallets), cutting total transport expenditure from **£40,660.00** (all-diesel baseline) to **£36,160.00**—saving **£4,500.00 (-11.1%)** per quarter.
* **Net-Zero Decarbonization:** Achieved a **50.0% Electric HGV fleet share** (`1,000` EV pallets / `1,000` Diesel pallets, exceeding the 45.0% corporate threshold by `100` pallets) and reduced quarterly emissions by **46.2%** from **28,414.0 kg** to **15,290.0 kg CO₂e** (`1,910.0 kg` slack below the `17,200.0 kg` carbon cap).
* **Shadow Price & Infrastructure ROI Audit:** Dual sensitivity analysis pinpointed four binding EV charging bottlenecks: **Birmingham (`Max_EV_Birmingham`)** and **London (`Max_EV_London`)** at **-£4.30/pallet**, **Manchester (`Max_EV_Manchester`)** at **-£3.10/pallet**, and the **Manchester–Glasgow long-haul corridor (`RT-03`)** at **-£2.20/pallet**—quantifying the exact £ GBP payback of depot EV charger CapEx.

---

## 2. Optimal Q1 2027 Corridor Dispatch Summary

| Route ID | Corridor | Demand (Pallets) | Diesel Pallets | EV Pallets | Optimal Cost (£ GBP) | Emissions (kg CO₂e) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **RT-01** | Birmingham → London | 420 | 70.0 | 350.0 | £6,265.00 | 1,603.0 |
| **RT-02** | Birmingham → Leeds | 310 | 310.0 | 0.0 | £5,518.00 | 3,720.0 |
| **RT-03** | Manchester → Glasgow | 280 | 120.0 | 160.0 | £7,384.00 | 3,308.0 |
| **RT-04** | Manchester → Birmingham | 390 | 250.0 | 140.0 | £5,104.00 | 2,460.0 |
| **RT-05** | London → Bristol | 340 | 250.0 | 90.0 | £6,039.00 | 3,289.0 |
| **RT-06** | London → Manchester | 260 | 0.0 | 260.0 | £5,850.00 | 910.0 |
| **Total** | **All UK Corridors** | **2,000** | **1,000.0** | **1,000.0** | **£36,160.00** | **15,290.0** |

---

## 3. Repository Structure
```text
05-uk-fleet-lp-optimisation/
├── data/
│   └── UK_Fleet_LP_Inputs.xlsx                   # Multi-sheet Excel constraints, depot caps & costs
├── notebooks/
│   └── Day16_UK_Fleet_LP_PuLP.ipynb              # PuLP + HiGHS LP formulation, duals & chart export
├── visuals/
│   └── Fleet_Dispatch_Optimisation.png           # Stacked bar chart of optimal EV vs. Diesel mix (300 DPI)
├── reports/
│   ├── UK_Fleet_Optimisation_Pack.xlsx           # Multi-sheet LP schedule, shadow prices & inputs
│   └── UK_Fleet_Logistics_Executive_Briefing.docx # 240-word Operations executive briefing
└── README.md
```

---

## 4. Data Governance & Reproducibility
All corridor distances, pallet volumes, unit cost rates, and DEFRA-aligned emission factors use standardized operational benchmarks with pre- and post-solve constraint slack verified across `UK_Fleet_Optimisation_Pack.xlsx`.
