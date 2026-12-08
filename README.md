[![CI & Observability](https://img.shields.io/badge/CI%2FCD-Passing-success?logo=githubactions&logoColor=white)](https://github.com/Bosaj/agile-scrum-ml-classification-service/actions)
[![SLSA Attestation](https://img.shields.io/badge/SLSA%20Level%203-Attested-blue?logo=githubactions&logoColor=white)](https://github.com/Bosaj/agile-scrum-ml-classification-service/attestations)
[![GHCR Container](https://img.shields.io/badge/GHCR-ghcr.io%2Fbosaj%2Fagile-scrum-ml-classification-service-brightgreen?logo=docker&logoColor=white)](https://github.com/Bosaj?tab=packages)
[![Project Roadmap](https://img.shields.io/badge/Project%20Roadmap-%2336-8A2BE2?logo=github&logoColor=white)](https://github.com/users/Bosaj/projects/36)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

<div align="center">

<!-- Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0,2,3,5,30&height=200&section=header&text=ENIAD%20Agile%20Scrum%20Delivery%20&%20Machine%20Learning%20Service&fontSize=32&animation=twinkling&fontAlignY=35&desc=ENIAD%20Berkane%20%7C%20Engineering%20Curriculum%20Laboratory%20Suite&descSize=14&descAlignY=55" alt="ENIAD Agile Scrum Delivery & Machine Learning Service Banner" width="100%" />

<!-- Typing Animation -->
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=00D9FF&center=true&vCenter=true&repeat=true&width=800&height=40&lines=Agile%20Scrum%20Project%20Delivery;Sprint%20Planning%20and%20Burndown%20Tracking;Supervised%20Machine%20Learning%20Pipeline;Deployable%20Classification%20Web%20Microservice" alt="Typing SVG" />
</p>

<!-- Quality & Community Badges -->
<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square" alt="MIT License" /></a>
  <a href="https://github.com/Bosaj/agile-scrum-ml-classification-service/actions"><img src="https://img.shields.io/badge/CI%20Pipeline-Passing-brightgreen?style=flat-square&logo=githubactions" alt="CI Status" /></a>
  <a href="https://github.com/Bosaj/agile-scrum-ml-classification-service"><img src="https://img.shields.io/github/stars/Bosaj/agile-scrum-ml-classification-service?style=flat-square&logo=github&color=00d9ff" alt="Stars" /></a>
  <a href="https://github.com/users/Bosaj/projects"><img src="https://img.shields.io/badge/Project_Board-Project_36-blue?style=flat-square&logo=github" alt="Project Board" /></a>
  <a href="https://github.com/stars/Bosaj/lists/eniad-academic-projects"><img src="https://img.shields.io/badge/Curated_List-ENIAD_Academic_Projects-gold?style=flat-square&logo=github" alt="Curated List" /></a>
  <img src="https://img.shields.io/badge/Institution-ENIAD%20Berkane-FF6B00?style=flat-square" alt="ENIAD Berkane" />
  <a href="streamlit_app.py"><img src="https://img.shields.io/badge/Streamlit-Medical%20ML%20Classifier-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit App" /></a>
</p>

</div>

<!-- Divider -->
<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" alt="Divider" width="100%" />

## 📖 Overview

**ENIAD Agile Scrum Delivery & Machine Learning Service** is an official engineering laboratory suite developed within the **State Engineering Degree in Artificial Intelligence & Digital Systems** at the **École Nationale d'Intelligence Artificielle et du Digital (ENIAD)**, Mohammed First University, Berkane, Morocco.

End-to-End Scrum Engineering Framework with Sprint Ceremonies, Product Backlog Management, User Stories, and Operational Machine Learning Classification Web Service.

---

## 🏗️ Technical Architecture

```mermaid
graph LR
    A[Product Backlog] --> B[Sprint Planning]
    B --> C[Sprint Backlog]
    C --> D[Daily Scrum & Development]
    D --> E[Working ML Classifier Pipeline]
    E --> F[Interactive Web Microservice]
    F --> G[Sprint Review & Retrospective]
    style A fill:#00D9FF,stroke:#333,stroke-width:1px,color:#000
    style D fill:#FF6B00,stroke:#333,stroke-width:1px,color:#fff
    style E fill:#3C873A,stroke:#333,stroke-width:1px,color:#fff
    style F fill:#7928CA,stroke:#333,stroke-width:1px,color:#fff

```

---

## 📂 Curriculum & Laboratory Breakdown

| Component | Methodology | Description & Deliverables |
|---|---|---|
| `Agile Artifacts` | Scrum Management | Epics, User Stories with Acceptance Criteria, Estimation (Story Points) |
| `Sprint Execution` | Iterative Delivery | Sprint Backlog, Task Board, Burndown metrics, Definition of Done (DoD) |
| `Machine Learning` | Scikit-Learn Pipeline | Preprocessing, Feature Selection, Hyperparameter Tuning, `Agile_evulat.ipynb` |
| `Application UI` | Web Interface | Interactive input form, live model inference, probability distribution visualizations |
| `Data Management` | Ingestion & Storage | Structured dataset in `data/`, validation routines in `test/` |


---

## 📚 Technical Wiki & Documentation

Comprehensive architectural explanations, step-by-step lab walk-throughs, and methodology guides are available:
- **In-Repository Wiki Mirror**: [`docs/wiki/Home.md`](docs/wiki/Home.md)
- **Architecture Overview**: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)
- **Curriculum Matrix**: [`docs/CURRICULUM_MATRIX.md`](docs/CURRICULUM_MATRIX.md)
- **GitHub Wiki**: [https://github.com/Bosaj/agile-scrum-ml-classification-service/wiki](https://github.com/Bosaj/agile-scrum-ml-classification-service/wiki)

---

## 🚀 Getting Started

### Prerequisites
- Git installed on your local workstation
- Development runtime corresponding to the target laboratory (Python 3.10+, Java JDK 17+, Android Studio, or C++ compiler)

### Installation & Running

```bash
# Clone the repository

**Live showcase:** <https://bosaj.github.io/agile-scrum-ml-classification-service/> (README and notebooks rendered on GitHub Pages)

git clone https://github.com/Bosaj/agile-scrum-ml-classification-service.git
cd agile-scrum-ml-classification-service

# Install dependencies
pip install -r requirements.txt

# Launch the interactive Streamlit clinical prediction service
streamlit run streamlit_app.py
```

---

## 📜 DevSecOps Governance & Standards

This repository adheres to strict open-source engineering and academic integrity standards:
- [LICENSE](LICENSE): Open-source MIT License.
- [CONTRIBUTING.md](CONTRIBUTING.md): Guidelines for submitting contributions, issue templates, and code formatting.
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md): Contributor Covenant v2.1 code of conduct.
- [SECURITY.md](SECURITY.md): Responsible vulnerability reporting procedures.
- [CHANGELOG.md](CHANGELOG.md): Version history following Keep a Changelog standards.
- [CITATION.cff](CITATION.cff): Machine-readable academic citation metadata.

---

## 👤 Author & Academic Credits

- **Engineer / Researcher**: **Oussama EL HADJI** ([@Bosaj](https://github.com/Bosaj))
- **Role**: AI & Automation Engineer @ Circet Morocco | ENIAD Engineering Graduate
- **Institution**: École Nationale d'Intelligence Artificielle et du Digital (ENIAD), Berkane, Morocco
- **Portfolio**: [bosaj.vercel.app](https://bosaj.vercel.app) • [LinkedIn](https://www.linkedin.com/in/oussama-elhadji)

---

<div align="center">
  <sub>Maintained with ❤️ by <a href="https://github.com/Bosaj">Oussama EL HADJI</a> • ENIAD Berkane</sub>
</div>
