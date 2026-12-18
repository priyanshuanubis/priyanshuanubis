# Hi, I'm Priyanshu Raj

<p>
  <a href="https://priyanshuanubis.me"><img src="assets/pill-portfolio.svg" alt="Portfolio — priyanshuanubis.me" /></a>
  <a href="https://drive.google.com/file/d/1M38miIm81BJ5XKz6x3TDwF-pF__7wd2B/view?usp=drive_link"><img src="assets/pill-resume.svg" alt="Resume PDF" /></a>
  <a href="https://linkedin.com/in/priyanshu-raj-05633831b"><img src="assets/pill-linkedin.svg" alt="LinkedIn" /></a>
  <a href="mailto:priyanshuanubis33@gmail.com"><img src="assets/pill-email.svg" alt="Email" /></a>
</p>

## About Me

- **Data Science & ML Engineering undergrad** pursuing a **BS in Data Science & Applications at IIT Madras** (`2024–Present`), building across **Computer Vision, Applied NLP, Competitive AI, and MLOps/Cloud Systems**.
- Recently engineered competitive and applied ML systems spanning **18-model LLM authorship attribution**, **real-time dual-speed VLM gaming agents**, **verifiable quantum circuit compilation**, and **10 Hz NFL Combine biomechanics**, alongside **lightweight multimodal computer vision** and **classical CPU-only edge safety systems**.
- I build end-to-end: data ingestion and leak-free cross-validation, feature & model engineering, containerized APIs, CI/CD automation, and interactive dashboards.
- **Head of Cultural Events, Paradox @ IIT Madras** (2 years — led a 30-member team organizing 50+ events for 5,000+ attendees), former **Web Designer @ Gotech Digi** (`10+` client sites), and collegiate **Football Team Captain**.

---

## Featured Projects

[**Lightweight Multimodal Driver Distraction Detection**](https://github.com/priyanshuanubis/Lightweight-Multi-Modal-Driver-Distraction-Detection-System)
Fuses **MobileViT-XXS** (`320D` visual embeddings) with **MediaPipe FaceMesh & Pose** (`12D` geometric EAR, gaze, and posture signals) into a `332D` **Residual MLP** classifier. Evaluated strictly on **subject-wise driver splits** (zero subject overlap) with class-weighted loss, t-SNE/PCA feature-space analysis, and confusion-matrix diagnostics.

[**Name That LLM — Frontier Model Attribution**](https://github.com/priyanshuanubis/Name-That-LLM)
Authorship attribution across **18 frontier LLMs** (OpenAI, Google, Anthropic, Qwen, ZAI, Moonshot AI) from short unseen-prompt passages using 5-fold `StratifiedGroupKFold`. Pairs an offline `456`-feature stylometric/typographic CPU ensemble (`0.40081` OOF Balanced Accuracy) with a `2×T4` GPU stack featuring prompt-centered GSQ 27B, typographic invariant masks, and **Sub-Sinkhorn + Hungarian** prompt-group refinement.

[**Generalist Gaming Agent (GGA)**](https://github.com/priyanshuanubis/Generalist-Gaming-Agent)
Offline real-time vision-language agent playing 32 unseen browser games across 10 genres at 20 fps (`200 ms` decision grid). Implements a dual-speed architecture pairing a fast **`Qwen3.8-Flash-Next` (SGLang)** actor with an asynchronous stateful thinking coach, scene-epoch tracking, and guarded stall recovery.

[**Verifiable Quantum Circuit Compilation**](https://github.com/priyanshuanubis/Google-Quantum-AI---Verifiable-Quantum-Circuit-Compilation)
Compilation and optimization pipeline for Google Quantum AI's Qualtran / `kickmix` benchmarks (`invsqrt`, `dqi`, and FeMoCo `dfthcsos`), introducing batched $O(C)$ **Cayley orthogonal gauge optimization** and sound peephole passes executed prior to official verification.

[**NFL Big Data Bowl 2027 — OL Redirect Burst**](https://github.com/priyanshuanubis/NFL-Big-Data-Bowl-2027)
Links **10 Hz NFL Scouting Combine** 5-Yard Wave Drill tracking data to regular-season pass-protection performance across **101 offensive linemen and 56,694 snaps** (2023–2025). Introduces the within-year z-scored **Redirect Burst Index ($\text{RBI}_{cz}$)**, improving peak pressure probability ($R^2: 0.145 \to 0.196$, $p = 0.0176$) and 5-fold CV correlation ($r = +0.247$, $p = 0.0128$).

[**Automated Essay Scoring 2.0 (AES NLP)**](https://github.com/priyanshuanubis/automated-essay-scoring-nlp)
Modular 5-fold Stratified CV pipeline combining `38` stylometric/readability features and `35` OOF TF-IDF/SVD features across Ridge, LightGBM, CatBoost, and SLSQP blending with nested OOF Powell threshold optimization — reaching **0.8182 Nested OOF QWK**.

[**SolarShield AI**](https://github.com/priyanshuanubis/Solar-Shield-AI)
End-to-end space-weather forecasting platform built with Python, Streamlit, and Plotly. Ingests NASA CDAWeb Wind SWE `.cdf`/`.csv` telemetry, performs cadence-aware resampling (`5/10/15 min`), engineers plasma/lag features, and runs residual delta forecasting (`HistGradientBoosting`, Random Forest, XGBoost) across 30-min to 12-hour horizons.

[**HandGuardCV**](https://github.com/priyanshuanubis/HandGuardCV)
Real-time hand-proximity virtual boundary monitor built **strictly with classical computer vision** (`OpenCV` + `NumPy`) — no deep learning, no MediaPipe. Uses dual-space HSV/YCrCb skin segmentation, morphological filtering, contour-based fingertip localization, and SAFE / WARNING / DANGER proximity alerts at 8–25+ FPS on CPU.

[**Loan Approval Prediction (MLOps)**](https://github.com/priyanshuanubis/Loan-Application)
Production-style MLOps pipeline for financial risk assessment integrating **DVC** data versioning, **MLflow** experiment tracking, automated unit tests, **Docker** containerization, **Kubernetes** manifests, **GitHub Actions** CI/CD, and **Prometheus + Grafana** operational monitoring.

[**Placement Portal Application (V2)**](https://github.com/priyanshuanubis/Placement-Portal-App)
Multi-role campus recruitment platform (Admin, Recruiter, Student) built with **Flask** REST APIs, **Vue 3** (ESM), **Bootstrap 5**, **SQLite**, **Redis** caching/sessions, and **Celery** background & periodic batch jobs for applicant pipelines and async CSV exports.

---

## Project Directory

### Computer Vision & Deep Learning
- [`Lightweight-Multi-Modal-Driver-Distraction-Detection-System`](https://github.com/priyanshuanubis/Lightweight-Multi-Modal-Driver-Distraction-Detection-System) — MobileViT-XXS + MediaPipe multimodal driver-distraction classifier
- [`HandGuardCV`](https://github.com/priyanshuanubis/HandGuardCV) — classical-CV real-time virtual boundary safety monitor
- [`Detection-Tool`](https://github.com/priyanshuanubis/Detection-Tool) — 81-class road-sign benchmark (HOG/SVM, PyTorch CNN, YOLOv8, SAM)
- [`traffic-sign-recognition-benchmark`](https://github.com/priyanshuanubis/traffic-sign-recognition-benchmark) — SVM (raw / HOG) vs. PyTorch CNN with center-crop study on GTSRB
- [`cifar10-classical-vs-cnn`](https://github.com/priyanshuanubis/cifar10-classical-vs-cnn) — Logistic Regression, LightGBM & RBF-SVM vs. custom `CifarResNet` on CIFAR-10
- [`pneumonia-detection-cnn`](https://github.com/priyanshuanubis/pneumonia-detection-cnn) — TensorFlow/Keras CNN for chest X-ray classification

### AI, NLP, Quantum & Competitive ML
- [`Name-That-LLM`](https://github.com/priyanshuanubis/Name-That-LLM) — 18-model LLM authorship attribution with stylometric & GPU ensembles
- [`Generalist-Gaming-Agent`](https://github.com/priyanshuanubis/Generalist-Gaming-Agent) — dual-speed VLM (`Qwen3.8-Flash-Next`) + reflex gaming agent
- [`Google-Quantum-AI---Verifiable-Quantum-Circuit-Compilation`](https://github.com/priyanshuanubis/Google-Quantum-AI---Verifiable-Quantum-Circuit-Compilation) — Cayley gauge refit & sound peephole optimization (`Qualtran`)
- [`NFL-Big-Data-Bowl-2027`](https://github.com/priyanshuanubis/NFL-Big-Data-Bowl-2027) — 10 Hz NFL Combine tracking & OL Redirect Burst analytics
- [`automated-essay-scoring-nlp`](https://github.com/priyanshuanubis/automated-essay-scoring-nlp) — modular NLP ensemble pipeline (`0.8182` Nested OOF QWK)
- [`jd-skill-tag-eval`](https://github.com/priyanshuanubis/jd-skill-tag-eval) — deterministic audit & schema-constrained evaluation of LLM skill tagging (`67.0%` → `82.6%` simulated precision)
- [`Heavy-Machinery-Price-Prediction`](https://github.com/priyanshuanubis/Heavy-Machinery-Price-Prediction) — out-of-fold stacking (`LightGBM`, `XGBoost`, `CatBoost`, `Random Forest`)

### MLOps, Cloud & Distributed Systems
- [`Loan-Application`](https://github.com/priyanshuanubis/Loan-Application) — DVC, MLflow, Docker, Kubernetes, GitHub Actions, Prometheus & Grafana
- [`Automated-CI-CD-Pipeline`](https://github.com/priyanshuanubis/Automated-CI-CD-Pipeline) — Flask analytics app deployed via Jenkins, GitHub & AWS (EC2, S3, VPC)
- [`log-monitoring-system`](https://github.com/priyanshuanubis/log-monitoring-system) — distributed Bash log generation, `scp` shipping & real-time alerting
- [`Solar-Shield-AI`](https://github.com/priyanshuanubis/Solar-Shield-AI) — NASA CDAWeb solar-wind forecasting & Plotly/Streamlit dashboard

### Full-Stack & Healthcare Systems
- [`Placement-Portal-App`](https://github.com/priyanshuanubis/Placement-Portal-App) — Flask, Vue 3, Redis & Celery role-based campus placement system
- [`Vehicle-Parking-App`](https://github.com/priyanshuanubis/Vehicle-Parking-App) — Flask, SQLite & Bootstrap multi-role parking reservation app
- [`AI-Enabled-Closed-Loop-Patient-Safety-Incident-Management`](https://github.com/priyanshuanubis/AI-Enabled-Closed-Loop-Patient-Safety-Incident-Management) — Next.js 16, Prisma & TypeScript patient safety platform
- [`n-Patient-Pharmacy-Indent-Return-Management`](https://github.com/priyanshuanubis/n-Patient-Pharmacy-Indent-Return-Management) — Next.js 16, Prisma & TypeScript inpatient pharmacy workflow
- [`SmartAlert-ICU-Alarm-Management-Dashboard`](https://github.com/priyanshuanubis/SmartAlert-ICU-Alarm-Management-Dashboard) — TypeScript monorepo ICU alarm management dashboard
- [`Personal-Portfolio`](https://github.com/priyanshuanubis/Personal-Portfolio) — multi-page developer portfolio with interactive AI assistant ([priyanshuanubis.me](https://priyanshuanubis.me))

---

## GitHub Stats & Activity

<div align="center">
  <img src="https://streak-stats.demolab.com?user=priyanshuanubis&background=171d25&border=26303d&stroke=26303d&ring=10b981&fire=10b981&currStreakNum=ffffff&sideNums=ffffff&currStreakLabel=38bdf8&sideLabels=94a3b8&dates=94a3b8&border_radius=12" alt="Priyanshu Raj GitHub Streak" />
</div>

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=priyanshuanubis&show_icons=true&hide_rank=true&bg_color=171d25&title_color=10b981&icon_color=38bdf8&text_color=e2e8f0&border_color=26303d&border_radius=12" alt="Priyanshu Raj GitHub Stats" height="175" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=priyanshuanubis&layout=compact&langs_count=6&bg_color=171d25&title_color=10b981&text_color=e2e8f0&border_color=26303d&border_radius=12" alt="Most Used Languages" height="175" />
</div>

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=priyanshuanubis&theme=github_dark" alt="Priyanshu Raj Profile Summary" />
</div>

---

## Languages & Tools

### Programming Languages
<p>
  <img src="https://skillicons.dev/icons?i=py,cpp,c,java,js,ts,php,rust,bash" alt="Programming Languages" />
</p>

SQL

### AI / ML & Computer Vision
<p>
  <img src="https://skillicons.dev/icons?i=pytorch,tensorflow,opencv,sklearn" alt="AI ML Frameworks" />
</p>

LightGBM · XGBoost · CatBoost · MediaPipe · YOLOv8 · SAM · SGLang · Qualtran

### Frontend
<p>
  <img src="https://skillicons.dev/icons?i=react,nextjs,vue,html,css,bootstrap,tailwind" alt="Frontend Stack" />
</p>

### Backend & Data Apps
<p>
  <img src="https://skillicons.dev/icons?i=flask,nodejs,fastapi,prisma" alt="Backend Stack" />
</p>

Streamlit · Plotly · Celery · REST APIs

### Databases
<p>
  <img src="https://skillicons.dev/icons?i=sqlite,redis,postgres,mysql" alt="Databases" />
</p>

### MLOps, Cloud & Tooling
<p>
  <img src="https://skillicons.dev/icons?i=aws,docker,kubernetes,jenkins,githubactions,git,linux,prometheus,grafana,vscode" alt="MLOps and Cloud Tools" />
</p>

DVC · MLflow

---

## Education & Leadership

- **Indian Institute of Technology Madras (IIT Madras)** — BS in Data Science & Applications (`2024–Present`)
- **Head of Cultural Events, Paradox @ IIT Madras** (2 Years) — Led a 30-member team to organize 50+ events for 5,000+ cumulative attendees
- **Web Designer, Gotech Digi** (`Sep 2023 – Apr 2024`) — Designed and shipped 10+ client websites across PHP, Shopify, and HTML

---

## Connect with Me

<p align="center">
  <a href="https://priyanshuanubis.me"><img src="assets/card-portfolio.svg" alt="Portfolio — priyanshuanubis.me" /></a>
  <a href="https://drive.google.com/file/d/1M38miIm81BJ5XKz6x3TDwF-pF__7wd2B/view?usp=drive_link"><img src="assets/card-resume.svg" alt="Resume / CV (PDF)" /></a>
  <a href="https://linkedin.com/in/priyanshu-raj-05633831b"><img src="assets/card-linkedin.svg" alt="LinkedIn — Priyanshu Raj" /></a>
  <a href="mailto:priyanshuanubis33@gmail.com"><img src="assets/card-email.svg" alt="Email — priyanshuanubis33@gmail.com" /></a>
  <a href="https://www.instagram.com/priyanshuanubis"><img src="assets/card-instagram.svg" alt="Instagram — @priyanshuanubis" /></a>
</p>

<p align="center">
  <sub>Priyanshu Raj · New Delhi, India · <a href="https://priyanshuanubis.me">priyanshuanubis.me</a></sub>
</p>
