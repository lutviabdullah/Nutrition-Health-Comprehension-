<div align="center">

  <!-- Animated Typing Header -->
  <a href="#-repository-overview">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=23&duration=3000&pause=1000&color=2E6F5E&center=true&vCenter=true&width=760&lines=Public+Health+Nutrition+Analytics+%E2%80%A2+Python;Indonesia+Protein+Intake+%26+Selection+Sort+Ranking;South+Asia+Sugar+Consumption+%26+2024-2028+Forecast" alt="Public Health Nutrition Analytics" />
  </a>

  <p>
    Algorithmic nutrition ranking and cross-national dietary intake analytics in <b>Python</b> — combining provincial protein adequacy modeling across <b>Indonesia</b> with sugar consumption correlation and 5-year forecasting across <b>South Asia</b>.
  </p>

  <!-- Tech & Domain Badges -->
  <p>
    <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
    <img src="https://img.shields.io/badge/Algorithm-Selection_Sort_O(n%C2%B2)-2E6F5E?style=flat-square" alt="Selection Sort" />
    <img src="https://img.shields.io/badge/Pandas_%26_NumPy-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas and NumPy" />
    <img src="https://img.shields.io/badge/Matplotlib_%26_Seaborn-D97742?style=flat-square" alt="Matplotlib and Seaborn" />
    <img src="https://img.shields.io/badge/Domain-Public_Health_Nutrition-182622?style=flat-square" alt="Public Health Nutrition" />
  </p>

  <!-- Quick Navigation -->
  <p>
    <a href="#-repository-overview">Overview</a> •
    <a href="#-module-1-indonesia-protein-consumption--selection-sort">Indonesia Protein</a> •
    <a href="#-module-2-south-asia-sugar-intake--forecasting">South Asia Sugar</a> •
    <a href="#-repository-structure">Files</a> •
    <a href="#-quick-start">Quick Start</a>
  </p>

</div>

---

## 🧭 Repository Overview

This repository brings together two complementary public health nutrition analytics workflows designed to support evidence-based malnutrition and non-communicable disease (NCD) policy planning:

```mermaid
flowchart LR
    subgraph M1 ["🇮🇩 Module 1: proteinalg.py"]
        A1[("15 Provinces Dataset<br/>Susenas 2022 Simulation")] --> B1["AKG 2019 Classification<br/>Sangat Baik • Baik • Cukup • Kurang"]
        B1 --> C1["Selection Sort Engine<br/>Descending & Ascending + Swap Trace"]
        C1 --> D1["Provincial Ranking &<br/>Malnutrition Policy Brief"]
    end

    subgraph M2 ["🌏 Module 2: Sugar Intake Asia.txt"]
        A2[("8 South Asian Countries<br/>Intake • Pop • GDP • Urban %")] --> B2["KPI & Correlation Engine<br/>Total kt • Pearson r • OLS Trend"]
        B2 --> C2["6-Panel Visual Dashboard<br/>Bars • Bubble • Pie • Regression"]
        C2 --> D2["2024–2028 CAGR Forecast<br/>& NCD Intervention Insights"]
    end
