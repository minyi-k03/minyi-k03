## 👋 Introduction

- **Name** : 고용민 (Yongmin Go)
- **University** : 상명대학교 소프트웨어학과 재학
- **Target Roles** : AI Engineer · Applied AI Engineer · AX Engineer
- **GitHub** : [@minyi-k03](https://github.com/minyi-k03)

> 단순한 모델 호출을 넘어, **에이전트 하네스 설계**, **정량적 평가 파이프라인 구축**, **비용·지연시간 최적화**를 통해 실제로 동작하는 AI 시스템을 만드는 일을 좋아합니다.

<br>

## ✨ Experiences

| 활동 | 기간 | 비고 |
| :--- | :---: | :--- |
| **CGVI Lab 학부연구생** | 2026.07 ~ | AI · 컴퓨터 그래픽스 논문 서베이 및 코드 포팅 |
| **지능형소프트웨어 프로젝트 팀장** | 2026.11 ~ 2026.12 | 4인 팀, LLM 에이전트 하네스 설계 · 평가 |
| **심층학습 프로젝트** | 2026.11 ~ 2026.12 | 2인 팀, ModernBERT 층 결합 연구 |
| **상명대학교 소프트웨어학과** | 재학 중 | 학사 |

---

## 🧑‍💻 Projects

- **[M(EBA) : 같은 7B 모델로 정확도를 15.8%p 올린 질의응답 에이전트](https://github.com/minyi-k03/Intelligence-Software-Project)** (2026.11 ~ 2026.12)

  모델(Qwen2.5-7B 4-bit)은 고정하고 에이전트 코드만 바꿔, 표준 ReAct 대비 **정확도 50.8% → 66.7%** (McNemar p < 0.001), **모델 호출 6% · 입력 토큰 30% 감소**를 달성했습니다.

  → ***role*** : 팀장 (4인). 평가 세트 해시 고정, 문항 단위로 이어서 도는 측정 러너, 라우터 설계, LangGraph 전체 통합. 기준 에이전트가 검색을 한 번도 하지 않는 버그를 찾아 비교를 공정하게 바로잡았고, 절제 실험으로 성능 향상의 대부분(−27.5%p)이 라우터에서 나왔음을 확인했습니다.<br>
  → ***Skills*** : Python, LangGraph, LangChain, Ollama, BM25, pytest, McNemar 검정, Colab

  <img src="https://raw.githubusercontent.com/minyi-k03/Intelligence-Software-Project/main/docs/reports/figures/fig2_accuracy.png" width="600" alt="파이프라인별 정확도">

  <br>

- **[Layer Fusion Study : 사전학습 언어모델의 여러 층을 섞으면 분류가 좋아질까?](https://github.com/minyi-k03/DeepLearning-Project)** (2026.11 ~ 2026.12)

  고정된 ModernBERT-base의 층 표현 23개를 결합하는 6가지 방식을 MNLI · SST-2 · IMDB에서 **120회 실험**으로 비교했습니다. 층 가중치 결합이 마지막 층보다 MNLI 오차율을 **1.66%p** 낮췄고(5/5 시드 유의), 파인튜닝하면 이득이 사라진다는 것을 확인했습니다.

  → ***role*** : 모델 · 결합 방식(B0, F1–F4, B0+) 구현, 판정 규칙 사전 고정, 가설 판정 · 결과 분석 · 시각화, 최종 보고서. 파라미터 수를 맞춘 대조군으로 "결합 그 자체의 효과"라는 단정을 스스로 유보했습니다.<br>
  → ***Skills*** : Python, PyTorch, Hugging Face Transformers · Datasets, pytest, GitHub Actions, Docker

  <img src="https://raw.githubusercontent.com/minyi-k03/DeepLearning-Project/main/docs/report/figures/fig0_architecture.png" width="600" alt="층 결합 파이프라인">

  <br>

- **[CGVI Lab Research Archive](https://github.com/minyi-k03/CGVI-Lab-Research-Archieve)** (2026.07 ~)

  학부연구생으로 참여한 연구실에서 AI · 컴퓨터 그래픽스 논문을 서베이하고 공개 코드를 포팅한 기록입니다.

  → ***SwiftSketch (SIGGRAPH 2025)*** : 이미지 → 벡터 스케치 생성 디퓨전 모델 서베이 및 포팅<br>
  → ***Skills*** : Python, PyTorch, Diffusion Model, CLIP

<br>

## 💻 Skills

#### AI / ML
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/> <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black"/> <img src="https://img.shields.io/badge/PEFT%20·%20LoRA%20·%20QLoRA-6E40C9?style=flat-square"/>

#### LLM / Agent
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/> <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/> <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white"/>

#### Evaluation & DevOps
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white"/> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/> <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/> <img src="https://img.shields.io/badge/Google%20Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white"/>

#### Language
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white"/> <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black"/>

**🛠 interested in** : LLM 에이전트 하네스 설계, 평가 파이프라인 · 측정 신뢰도, 추론 비용 · 지연시간 최적화

<br>

## 📈 Stats

<a href="https://github.com/minyi-k03"><img src="https://github-readme-stats.vercel.app/api?username=minyi-k03&show_icons=true&theme=github&hide_border=true&include_all_commits=true" height="165" alt="GitHub Stats"/></a>
<a href="https://github.com/minyi-k03"><img src="https://github-readme-stats.vercel.app/api/top-langs/?username=minyi-k03&layout=compact&theme=github&hide_border=true" height="165" alt="Top Languages"/></a>
