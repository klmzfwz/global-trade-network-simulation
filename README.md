# Global Trade Network Simulation

This project studies the structure and resilience of the global trade system under systemic shocks (e.g., trade wars, removal of key economies). It combines **network analysis**, **gravity-based reallocation**, and **dynamic simulations** to quantify disruption and recovery in trade flows.

> Note: Raw data and intermediate datasets are not shared due to licensing and sensitivity. This repo contains notebooks and a summary paper.

## Objectives
- Model trade networks and identify key communities/blocs.
- Simulate shocks (tariffs, node removal) and reallocation via gravity models.
- Assess resilience and recovery paths across 200+ economies.

## Methods
- Network analytics: centrality, community detection (Louvain), connectivity.
- Gravity-based reallocation and meta-population style dynamics.
- Scenario simulation: trade war shocks and node/edge perturbations.

## Repo Contents

- `Global_Trade_Network_Analysis.ipynb` — main analysis & network construction (global trade graph, centrality, communities)
- `Trade_War_Simulation_and_Dynamics.ipynb` — trade-war shock scenarios and dynamic propagation
- `International_Groups_Connectivity.ipynb` — blocs & institutions overlay (EU, OECD, BRICS, etc.)
- `Gravity_Reallocation_and_Resilience_Model.ipynb` — gravity-based reallocation and system resilience assessment
- `simulation_and_modeling_paper.pdf` — paper-style summary of methods and findings

## Tech Stack
Python, NetworkX, Pandas, NumPy, Matplotlib, Geopandas (optional)

## License & Usage
For academic and educational purposes only. Do not redistribute datasets.
