<!-- Banner: tự đổi theo giao diện sáng/tối của GitHub -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Nguyễn Hoàng Cường, AI Engineer">
</picture>

<p align="center">
  <a href="https://5cuong.github.io"><img src="https://img.shields.io/badge/Portfolio-5cuong.github.io-B4582F?style=flat-square&logo=googlechrome&logoColor=white&labelColor=8A3F1F" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/c%C6%B0%E1%BB%9Dng-nguy%E1%BB%85n-ho%C3%A0ng-0266962a3/"><img src="https://img.shields.io/badge/LinkedIn-Ho%C3%A0ng_C%C6%B0%E1%BB%9Dng-0A66C2?style=flat-square&logo=linkedin&logoColor=white&labelColor=004182" alt="LinkedIn"></a>
  <a href="mailto:hoangcuong170825@gmail.com"><img src="https://img.shields.io/badge/Email-hoangcuong170825-EA4335?style=flat-square&logo=gmail&logoColor=white&labelColor=B31412" alt="Email"></a>
  <br>
  <a href="https://www.facebook.com/hoangcuong1725neu"><img src="https://img.shields.io/badge/Facebook-hoangcuong1725neu-1877F2?style=flat-square&logo=facebook&logoColor=white&labelColor=0C5DC7" alt="Facebook"></a>
  <a href="https://www.tiktok.com/@hoangcuong.vf"><img src="https://img.shields.io/badge/TikTok-%40hoangcuong.vf-FE2C55?style=flat-square&logo=tiktok&logoColor=white&labelColor=000000" alt="TikTok"></a>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3200&pause=900&color=B4582F&center=true&vCenter=true&width=720&lines=Camera-based+localisation+for+autonomous+parking;Fine-tuning+vision-language+models+with+QLoRA;LLM+agents+that+only+trust+tool+evidence;Measure+first%2C+fix+the+root+cause%2C+report+clearly" alt="Typing intro">
</p>

## About me

I build AI systems end to end and measure them before I change them.

- 🚗 **AI Engineer intern, R&D ADAS at VinFast** (10–12/2026): Multi-camera Visual SLAM for automated parking. The code is private under NDA; the approach is on my portfolio.
- 🧠 **AI Trainee, Vingroup AI Talent Program** (09/2026 – now): Team Lead/PO of Smart-TravelLife, VinUni AI Ambassador 2026–2027.
- 🎓 **B.Sc. IT & Digital Economy — National Economics University (NEU)**: Graduated early in 8/2026 (GPA: 3.5/4.0 | TOEIC: 805)
- 🔭 Open to full-time AI roles in automotive and AI products from 12/2026.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/highlights-dark.svg">
  <img src="assets/highlights-light.svg" width="100%" alt="Highlights: 4.5x lower SLAM end-point error, F1 0.09 to 0.43, minus 70 percent OCR latency, mean Dice 0.80, competition score 74.8 to 90.0">
</picture>

## Projects

> Same order as my [portfolio](https://5cuong.github.io). Each card: what I built, the measured result, the stack, and the code.

### 01 · 🚗 Visual SLAM & sensor fusion
<sub>10–12/2026 · R&D ADAS internship</sub>

Camera-based localisation for automated parking on fisheye cameras, real-time on CPU: benchmarked 5 SLAM systems in 172 automated runs, traced 12 measured root causes, fused CAN + gyro with a Kalman filter and joined 4 cameras in an SE(2) pose graph.

📈 End-point error of the 4-camera rig **43.5 → 9.7 cm** · front-camera ATE **3.4 → 0.10 m** · **14.2 ms** per frame on CPU

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++"> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"> <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV"> <img src="https://img.shields.io/badge/ORB--SLAM3-2A1F19?style=flat-square" alt="ORB-SLAM3"> <img src="https://img.shields.io/badge/Kalman_filter-6B5A4E?style=flat-square" alt="Kalman filter"><br>
<img src="https://img.shields.io/badge/Code-private_%C2%B7_NDA-6B5A4E?style=flat-square&logo=lock&logoColor=white&labelColor=2A1F19" alt="Private under NDA">

### 02 · 🛣️ Qwen3-VL QLoRA for road damage
<sub>10/2026 · personal practice project</sub>

Fine-tuned a 4B vision-language model to box potholes, cracks and manholes as JSON, unfreezing one block at a time (LLM → projector → ViT) with a session-level split to avoid leakage.

📈 Test F1 **0.09 → 0.43** · valid JSON **83% → 100%** · 10.1 GB peak VRAM

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"> <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face"> <img src="https://img.shields.io/badge/QLoRA_4--bit-8A2BE2?style=flat-square" alt="QLoRA 4-bit"> <img src="https://img.shields.io/badge/Qwen3--VL--4B-615CED?style=flat-square" alt="Qwen3-VL-4B"><br>
<a href="https://github.com/5cuong/qwen3vl-qlora-road-damage"><img src="https://img.shields.io/badge/Code-qwen3vl--qlora--road--damage-181717?style=flat-square&logo=github&logoColor=white&labelColor=181717" alt="Code"></a>

### 03 · 🛎️ Smart-TravelLife eKYC kiosk
<sub>09–10/2026 · Team Lead / PO, team of 4</sub>

Hotel self check-in: ID-card OCR, face match and liveness feed a rule-based PASS / REVIEW / FAIL decision; unsure cases go to the front desk.

📈 OCR latency **3.0 → 0.9 s** on CPU (−70%, one clear synthetic card) · AI time per check-in **< 3 s** on CPU (estimated 1.6–2.4 s from per-stage timings) · stored photos auto-completing check-in **2 → 0** (8 synthetic API cases)

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/PaddleOCR-0062B0?style=flat-square" alt="PaddleOCR"> <img src="https://img.shields.io/badge/VietOCR-DA251D?style=flat-square" alt="VietOCR"> <img src="https://img.shields.io/badge/ArcFace-00897B?style=flat-square" alt="ArcFace"> <img src="https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white" alt="ONNX Runtime"> <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangGraph"> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"><br>
<img src="https://img.shields.io/badge/Repo-coming_soon-8F7D70?style=flat-square&logo=github&logoColor=white&labelColor=6B5A4E" alt="Repo coming soon">

### 04 · 🩻 3D spleen segmentation for VR
<sub>04–05/2026 · personal project</sub>

3D U-Net on abdominal CT with MONAI, then mesh export so the organ can be explored in a VR simulation.

📈 Mean validation Dice **0.80** (8 cases, also used for checkpoint selection) · best case **0.92**

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"> <img src="https://img.shields.io/badge/MONAI-00A3A3?style=flat-square" alt="MONAI"> <img src="https://img.shields.io/badge/3D_Slicer-2E6DB4?style=flat-square" alt="3D Slicer"><br>
<img src="https://img.shields.io/badge/Repo-coming_soon-8F7D70?style=flat-square&logo=github&logoColor=white&labelColor=6B5A4E" alt="Repo coming soon">

### 05 · 🎙️ Speaker recognition
<sub>02–03/2026 · personal project</sub>

Recognising 5 speakers from short recordings with MFCC features and classic classifiers.

📈 **15/17** test clips correct with SVM (88.2%) vs **14/17** with KNN

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/librosa-4B8BBE?style=flat-square" alt="librosa"> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn"><br>
<img src="https://img.shields.io/badge/Repo-coming_soon-8F7D70?style=flat-square&logo=github&logoColor=white&labelColor=6B5A4E" alt="Repo coming soon">

### 06 · ⚖️ Vietnamese consumer-law RAG chatbot
<sub>09/2026 · team of 4, I built indexing and dense search</sub>

Chatbot with citations. My part: structure-aware chunking, multilingual embeddings, the ChromaDB index and dense search. Teammates built BM25, RRF fusion, generation and the A/B evaluation.

📈 Context recall **0.81 → 0.85** (team result, dense → hybrid, 16 questions) · 0.166 s retrieval per query

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/ChromaDB-FF6446?style=flat-square" alt="ChromaDB"> <img src="https://img.shields.io/badge/BM25-CF9442?style=flat-square" alt="BM25"> <img src="https://img.shields.io/badge/Sentence--Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Sentence-Transformers"><br>
<img src="https://img.shields.io/badge/Repo-coming_soon-8F7D70?style=flat-square&logo=github&logoColor=white&labelColor=6B5A4E" alt="Repo coming soon">

### 07 · 🤝 Multi-agent complaint resolution over MCP
<sub>09/2026 · my own entry in a scored competition</sub>

A coordinator and 5 specialists working through MCP tools; a claim is accepted only when tool evidence confirms it.

📈 Competition score **74.8 → 90.0 / 100**

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/MCP-B4582F?style=flat-square" alt="MCP"> <img src="https://img.shields.io/badge/JSON_Schema-000000?style=flat-square&logo=json&logoColor=white" alt="JSON Schema"><br>
<img src="https://img.shields.io/badge/Repo-coming_soon-8F7D70?style=flat-square&logo=github&logoColor=white&labelColor=6B5A4E" alt="Repo coming soon">

### 08 · 🔍 RAG evaluation and failure analysis
<sub>09–10/2026 · personal practice project</sub>

A 20-case golden set from easy to adversarial, 5 offline metrics, LLM-as-judge with a fallback, and "5 Whys" on the worst cases.

📈 **11/20** cases pass · failures auto-labelled by word overlap, then reviewed by hand

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/BM25-CF9442?style=flat-square" alt="BM25"> <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama"> <img src="https://img.shields.io/badge/LLM--as--judge-7B3FE4?style=flat-square" alt="LLM-as-judge"><br>
<a href="https://github.com/5cuong/rag-evaluation"><img src="https://img.shields.io/badge/Code-rag--evaluation-181717?style=flat-square&logo=github&logoColor=white&labelColor=181717" alt="Code"></a>

### 09 · 🧮 Personal-finance ReAct agent
<sub>09/2026 · personal practice project</sub>

ReAct loop with 2 MCP tools and guard rails (step limit, no repeated calls, honest NOT_FOUND); Gemini, OpenAI and an offline mock share one interface.

📈 **5/5** scenarios pass with the mock provider; not yet run on a real model

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/MCP-B4582F?style=flat-square" alt="MCP"> <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini"><br>
<img src="https://img.shields.io/badge/Repo-coming_soon-8F7D70?style=flat-square&logo=github&logoColor=white&labelColor=6B5A4E" alt="Repo coming soon">

### 10 · 💰 Financial AI advisor for individuals & SMEs
<sub>05–08/2026 · personal project, end to end</sub>

Transactions, cash-flow forecasting, an LLM advisor grounded on the user's own numbers and automatic reports.

📈 Built end to end by me: data, models, API and UI

<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js"> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"> <img src="https://img.shields.io/badge/Prophet-0668E1?style=flat-square&logo=meta&logoColor=white" alt="Prophet"> <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama"><br>
<img src="https://img.shields.io/badge/Repo-coming_soon-8F7D70?style=flat-square&logo=github&logoColor=white&labelColor=6B5A4E" alt="Repo coming soon">

### 11 · 📰 Vietnamese news topic modelling
<sub>02–03/2026 · personal project</sub>

Crawled Vietnamese news, segmented words, found topics with LDA and mapped them with t-SNE.

📈 **7** topics (number chosen by hand) · the largest (21% of articles) matched the political calendar of the time

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/BeautifulSoup-3B7A57?style=flat-square" alt="BeautifulSoup"> <img src="https://img.shields.io/badge/underthesea-DA251D?style=flat-square" alt="underthesea"> <img src="https://img.shields.io/badge/LDA_%C2%B7_t--SNE-6B5A4E?style=flat-square" alt="LDA · t-SNE"><br>
<img src="https://img.shields.io/badge/Repo-coming_soon-8F7D70?style=flat-square&logo=github&logoColor=white&labelColor=6B5A4E" alt="Repo coming soon">

## Tech stack

<table>
<tr>
<td align="center" width="25%"><b>Computer vision & SLAM</b><br><br>
<img src="https://skillicons.dev/icons?i=cpp,opencv&perline=2" alt="C++, OpenCV"><br>
<img src="https://img.shields.io/badge/ORB--SLAM3-2A1F19?style=flat-square" alt="ORB-SLAM3"> <img src="https://img.shields.io/badge/Kalman_filter-6B5A4E?style=flat-square" alt="Kalman filter"> <img src="https://img.shields.io/badge/DSO_%C2%B7_LSD_%C2%B7_SVO-2A1F19?style=flat-square" alt="DSO · LSD · SVO">
</td>
<td align="center" width="25%"><b>Deep learning & LLMs</b><br><br>
<img src="https://skillicons.dev/icons?i=python,pytorch&perline=2" alt="Python, PyTorch"><br>
<img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face"> <img src="https://img.shields.io/badge/QLoRA_4--bit-8A2BE2?style=flat-square" alt="QLoRA 4-bit"> <img src="https://img.shields.io/badge/MONAI-00A3A3?style=flat-square" alt="MONAI"> <img src="https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white" alt="ONNX Runtime">
</td>
<td align="center" width="25%"><b>Agents & RAG</b><br><br>
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangGraph"> <img src="https://img.shields.io/badge/MCP-B4582F?style=flat-square" alt="MCP"> <img src="https://img.shields.io/badge/ChromaDB-FF6446?style=flat-square" alt="ChromaDB"> <img src="https://img.shields.io/badge/BM25-CF9442?style=flat-square" alt="BM25"> <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" alt="Ollama"> <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini">
</td>
<td align="center" width="25%"><b>Backend, web & tools</b><br><br>
<img src="https://skillicons.dev/icons?i=fastapi,nextjs,postgres,docker,linux,git&perline=3" alt="FastAPI, Next.js, PostgreSQL, Docker, Linux, Git">
</td>
</tr>
</table>

## GitHub activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=5cuong&hide_border=true&background=00000000&ring=B4582F&fire=CF9442&currStreakLabel=B4582F&sideLabels=8F7D70&dates=8F7D70&currStreakNum=8F7D70&sideNums=8F7D70" alt="Contribution streak">
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/5cuong/5cuong/output/snake-dark.svg">
  <img src="https://raw.githubusercontent.com/5cuong/5cuong/output/snake.svg" width="100%" alt="Snake eating my contribution graph">
</picture>

<p align="center"><sub>Measure first, fix the root cause, report clearly.</sub></p>
