# Multimodal Healthcare AI (Azure Project 2026)

Welcome to the **Multimodal Healthcare AI** repository. This project focuses on integrating clinical data modalities (text, medical imaging, lab reports, and vitals) into a unified AI framework deployed on Microsoft Azure infrastructure.

---

## 📁 Repository Structure

```text
Multimodal_Healthcare_AI_Azure_Project_2026/
├── README.md
├── docs/               # System documentation & specs
├── literature_survey/  # Research papers, review notes, & references
├── architecture/       # System & cloud architecture diagrams
├── dataset/            # Dataset schema, sample data, preprocessing scripts
├── src/                # Core source code
│   ├── frontend/       # User interface & clinician dashboards
│   ├── backend/        # REST APIs, orchestration, & database services
│   ├── ai_model/       # Multimodal deep learning models & training scripts
│   └── azure/          # Azure deployment scripts, ARM/Bicep templates, & cloud functions
├── results/            # Model benchmarks, metrics, evaluation reports
├── presentation/       # Project slide decks, demos, & final deliverables
└── references/         # External standards, citations, & datasets catalog
```

---

## 🌿 Git Branch Workflow

We follow a strict multi-tier Git branching workflow to isolate features, support collaboration, and ensure integration stability:

```text
                    main
                      │
                   develop
      ┌───────────┼───────────┐
      │           │           │
feature/student1 feature/student2 feature/student3
```

- **`main`**: The primary production-ready branch. Contains final, tested, and verified code.
- **`develop`**: The integration branch. All completed features are merged here for testing before releasing to `main`.
- **`feature/student1`**: Dedicated working branch for Student 1 (AI models / data pipeline development).
- **`feature/student2`**: Dedicated working branch for Student 2 (Backend & Cloud Azure development).
- **`feature/student3`**: Dedicated working branch for Student 3 (Frontend UI & visualization development).

### 🔄 Workflow Rules

1. Work directly on your designated feature branch (`feature/studentX`).
2. Pull updates regularly from `develop` into your feature branch to stay up to date:
   ```bash
   git checkout feature/student1
   git fetch origin
   git merge origin/develop
   ```
3. Open a Pull Request (PR) from `feature/studentX` into `develop` for review before merging into `develop`.
4. Merges into `main` are reserved for final milestone releases.

---

## 🚀 Getting Started

### Prerequisites
- Python 3.10+
- Node.js 18+ / npm
- Azure CLI (`az`)
- Git

### Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/Caraxexs/Multimodal_Healthcare_AI_Azure_Project_2026.git
   cd Multimodal_Healthcare_AI_Azure_Project_2026
   ```
2. Switch to your feature branch:
   ```bash
   git checkout feature/student1 # (or student2 / student3)
   ```
