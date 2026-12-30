# Hi, I'm Malavika (Malu) Dilu 👋

**Forward Deployed Engineer @ Samora AI (YC W26)** — AI voice agents, evaluation & applied ML  
B.Tech, Electronics & Communication Engineering · NIT Warangal '25

I ship AI systems that hold up in production: enterprise voice agents, and an open-source harness that grades every action an agent takes — not just its final answer.

<p>
  <a href="https://www.linkedin.com/in/malavika-dilu/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:dilumalavika@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" /></a>
  <img alt="Location" src="https://img.shields.io/badge/Bengaluru,%20India-4B5563?style=flat-square" />
</p>

---

## 🔭 What I'm working on

- **AI voice agents @ Samora AI** — deploying and customizing voice agents for real client use cases, wiring tool calls & APIs, and debugging latency, accuracy and edge cases in multi-turn conversations.
- **[Action Autopsy](https://github.com/MalooD-Lu/action-autopsy)** — an offline, reproducible harness that crash-tests tool-using agents and checks *every action* deterministically (no LLM judge, no API keys needed to run it).

## 🚀 Featured projects

### 🧪 [Action Autopsy — AI Agent Evaluation Harness](https://github.com/MalooD-Lu/action-autopsy)
*Crash-test your AI agents. Examine every action.*

- 120 reproducible customer-support scenarios × 14 deterministic checks: tool-call correctness, hallucination, privacy, escalation, completion, latency & tokens
- 5-rule prompt regression gate — in the offline demo it blocks a "fast" prompt that raises pass rate (+1.7 pts) while tripling hallucination (5.0% → 14.2%)
- Evaluator mutation lab — the full harness detects **120/120** seeded defects vs **68/120** for a final-state-only evaluator, with 0/120 golden false positives
- Streamlit dashboard, FastAPI service, CLI, Markdown/JSON reports, Docker Compose (API + dashboard + PostgreSQL), 127 passing tests
- Runs fully offline in deterministic fixture mode (simulated metrics are labelled as such); live mode works against any OpenAI-compatible API

`Python` `FastAPI` `Streamlit` `SQLAlchemy` `pytest` `Docker`

### 📊 [Campaign CSV Dashboard](https://github.com/MalooD-Lu/campaign-dashboard) · [Live demo](https://campaign-dashboard-drab.vercel.app)
Next.js full-stack app that processes CSV uploads and transliterates names via the Claude API in batches of 250 (5× larger batches than the first 50-per-call version), keeps the API key server-side and splits output files for download.

`Next.js` `React` `Claude API`

### 🎙️ [Whisper Grammar Scoring](https://github.com/MalooD-Lu/OpenAI-s-Whisper-for-grammar-score)
Grammar-score prediction (1–5) for spoken English: Whisper (large-v3) transcription + linguistic features → XGBoost / Ridge blend, with XGBoost at Pearson ≈ 0.80 on the held-out test split.

`Whisper` `transformers` `XGBoost` `scikit-learn`

### 🎥 [Zebrafish Tracking & Path Prediction](https://github.com/MalooD-Lu/Zebrafish-Tracking-and-Path-Prediction)
Dual-camera 3D tracking from my ML research internship at NHRI, Taiwan: YOLOv7 detection (88% precision / 92% recall), an OpenCV + PyTorch stereovision pipeline (RMSE < 0.05 m), and a PyQt5 dashboard for live trajectory visualisation.

`Python` `YOLOv7` `OpenCV` `PyTorch` `PyQt5`

### 🐝 [IoT-Based Commercial Beekeeping](https://github.com/MalooD-Lu/IoT-Based-Commercial-Beekeeping-Technology)
ESP32 sensor system for hive monitoring — temperature, humidity, weight, sound and motion — with ML-driven alerts for bee mortality, swarming, harvest timing and hive security.

`ESP32` `IoT` `Sensors` `ML`

<details>
<summary><b>More projects</b></summary>

- 🔒 **[LOOGUARD](https://github.com/MalooD-Lu/LOOGUARD)** — smart restroom lock prototype that enforces flushing before exit, with emergency unlock and automatic fragrance emission (with demo video)
- 🧠 **[Brain Tumor Classification (SVM)](https://github.com/MalooD-Lu/Brain-Tumor-Classification-Using-SVM-mechansm)** — pituitary-tumor vs no-tumor classification on 1,401 MRI scans, SVM benchmarked against a regression baseline
- 📚 **[PubMed Pharma-Affiliation Scraper](https://github.com/MalooD-Lu/aganitha_papers)** — Python CLI (Typer) that queries PubMed, extracts paper metadata and flags pharma/industry authorship from affiliation text

</details>

## 🛠 Tech stack

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
  <img alt="TensorFlow" src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" />
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" />
  <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" />
  <img alt="Hugging Face" src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" />
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img alt="Flask" src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" />
  <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" />
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
  <img alt="React" src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" />
  <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" />
  <img alt="SQL" src="https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" />
  <img alt="ESP32" src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white" />
  <img alt="Arduino" src="https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white" />
  <img alt="Raspberry Pi" src="https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white" />
  <img alt="MATLAB" src="https://img.shields.io/badge/MATLAB-E16737?style=flat-square" />
  <img alt="C++" src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" />
</p>

## 📈 GitHub stats

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=MalooD-Lu&show_icons=true&theme=aura&hide_rank=true)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=MalooD-Lu&layout=compact&langs_count=8&theme=aura)

---

## 📬 Let's connect

- 💼 **LinkedIn:** [linkedin.com/in/malavika-dilu](https://www.linkedin.com/in/malavika-dilu/)
- 📧 **Email:** [dilumalavika@gmail.com](mailto:dilumalavika@gmail.com)
