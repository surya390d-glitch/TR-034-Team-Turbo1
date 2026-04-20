# 🧬 ADMET Intelligence Platform (Team Turbo)

**Live Demo:** [tr-034-team-turbo1.vercel.app](https://tr-034-team-turbo1.vercel.app)

> **TENSOR '26 Hackathon Project**
> **Track:** Computational Chemistry | R&D
> **Problem Statement:** PS86 - Graph Neural Network-Based Molecule Property Predictor
> **Team:** Team Turbo

## 📌 Overview
Early-stage drug discovery requires rapid screening of molecular candidates for ADMET properties (absorption, distribution, metabolism, excretion, toxicity) before costly lab synthesis. 

This project is a high-throughput, Graph Neural Network (GNN)-based molecular property prediction system. It takes a molecule's SMILES representation, predicts multiple ADMET endpoints, and visualizes the exact substructures driving those predictions. 

## ✨ Key Features
* **Multi-Endpoint ADMET Predictions:** Predicts configurable target properties (solubility, toxicity, half-life, etc.) with confidence intervals.
* **Explainable AI (XAI) Heatmaps:** Visualizes substructure contributions to show exactly which atoms drive each prediction.
* **Composite Drug-Likeness Scoring:** Ranks molecules based on a combination of Lipinski's Rule of Five and predicted ADMET data.
* **High-Throughput Screening Dashboard:** Filters, sorts, and ranks candidate libraries of up to 10,000 molecules.
* **Automated Reporting:** Generates exportable screening reports in both CSV and PDF formats.

## 💻 Tech Stack
* **Frontend Dashboard:** Next.js, Tailwind CSS (Deployed on Vercel)
* **Machine Learning Engine:** PyTorch Geometric (PyG) for the Graph Neural Network
* **Cheminformatics:** RDKit (SMILES parsing, graph generation, Lipinski rules)
* **Data Pipelines:** PyTDC (Therapeutics Data Commons) for ADMET benchmark datasets
* **AI Orchestration:** Developed utilizing autonomous AI code generation via Cursor and Model Context Protocol (MCP) integrations.

## 🚀 Getting Started (Local Development)

### Prerequisites
* Node.js (v18+)
* Python (3.9+)
* Git

### Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
   cd TR-034-Team-Turbo1
