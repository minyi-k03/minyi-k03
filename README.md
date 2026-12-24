## 👋 고용민 (Yongmin Ko)

**[B.S]Dept of Software Sangmyung University** 

**Aspiring AI Engineer · Applied AI Engineer · AX Engineer** 

> 모델을 호출하는 데서 그치지 않고 **에이전트 하네스 설계 → 정량 평가 파이프라인 → 비용 · 지연시간 최적화**까지, 실제로 동작하고 **숫자로 증명되는** AI 시스템을 만드는데 관심이 많습니다!!

<br>

## ✨ Experiences

| 활동 | 기간 | 비고 |
| :--- | :---: | :--- |
| **CGVI Lab 학부연구생** | 2025.06 ~ | AI · 컴퓨터 그래픽스 논문 서베이 및 코드 포팅 |
| **상명대학교 소프트웨어학과** | 재학 중 | 학사 |

---

## 🧑‍💻 Projects

### [M(EBA) — 같은 7B 모델로 정확도를 15.8%p 올린 질의응답 에이전트](https://github.com/minyi-k03/Intelligence-Software-Project)
`2026.11 ~ 2026.12` · `팀장 (4인)`

![LangGraph](https://img.shields.io/badge/LangGraph-agent-1C3C3C?logo=langchain&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-ChatOllama-1C3C3C?logo=langchain&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Qwen2.5--7B-000000?logo=ollama&logoColor=white)
![BM25](https://img.shields.io/badge/BM25-retrieval-5A67D8)
![pytest](https://img.shields.io/badge/pytest-test-0A9EDC?logo=pytest&logoColor=white)

<img src="https://raw.githubusercontent.com/minyi-k03/Intelligence-Software-Project/main/docs/reports/figures/fig2_accuracy.png" width="560" alt="파이프라인별 정확도">

- **결과** 정확도 **50.8% → 66.7%**, 모델 호출 6% · 입력 토큰 30% 감소 (Qwen2.5-7B 4-bit 고정)
- **내 역할** 평가 세트 해시 고정, Colab이 끊겨도 이어서 도는 측정 러너, 라우터 설계, LangGraph 전체 통합
- **핵심 판단** 기준 에이전트가 검색을 한 번도 안 하는 버그를 찾아 비교를 공정하게 바로잡음 · 절제 실험으로 향상의 대부분(−27.5%p)이 라우터에서 나왔음을 확인

<br>

### [Layer Fusion Study — 사전학습 언어모델의 여러 층을 섞으면 분류가 좋아질까?](https://github.com/minyi-k03/DeepLearning-Project)
`2026.11 ~ 2026.12` · `2인`

![PyTorch](https://img.shields.io/badge/PyTorch-2.15-EE4C2C?logo=pytorch&logoColor=white)
![Transformers](https://img.shields.io/badge/Transformers-5.23-FFD21E?logo=huggingface&logoColor=FFD21E)
![pytest](https://img.shields.io/badge/pytest-9.2-0A9EDC?logo=pytest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI-2088FF?logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Dev%20Container-2496ED?logo=docker&logoColor=white)

<img src="https://raw.githubusercontent.com/minyi-k03/DeepLearning-Project/main/docs/report/figures/fig0_architecture.png" width="560" alt="층 결합 파이프라인">

- **결과** 층 가중치 결합이 마지막 층 대비 MNLI 오차율 **−1.66%p** (5/5 시드 유의), 파인튜닝하면 이득이 사라짐
- **내 역할** 결합 방식 6종(B0, F1–F4, B0+) 구현, 판정 규칙 사전 고정, 가설 판정 · 분석 · 시각화, 최종 보고서
- **핵심 판단** 파라미터 수를 맞춘 대조군을 넣어 "결합 그 자체의 효과"라는 단정을 스스로 유보

<br>

### [CGVI Lab Research Archive](https://github.com/minyi-k03/CGVI-Lab-Research-Archieve)
`2025.06 ~` · `학부연구생`

![PyTorch](https://img.shields.io/badge/PyTorch-porting-EE4C2C?logo=pytorch&logoColor=white)
![Diffusion](https://img.shields.io/badge/Diffusion-SwiftSketch-6E40C9)
![CLIP](https://img.shields.io/badge/CLIP-image%20encoder-412991)

<img src="https://raw.githubusercontent.com/minyi-k03/CGVI-Lab-Research-Archieve/main/SIGGRAPH_2025_SwiftSketch/assets/swiftsketch_teaser.png" width="560" alt="SwiftSketch 스케치 생성 과정">

- **SwiftSketch (SIGGRAPH 2025)** 이미지 → 벡터 스케치를 0.5초에 생성하는 디퓨전 모델 서베이(56장 발표) 및 공개 코드 포팅

<br>

## 💻 Skills

#### AI / ML
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/> <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black"/> <img src="https://img.shields.io/badge/PEFT%20·%20LoRA%20·%20QLoRA-6E40C9?style=flat-square"/>

#### LLM / Agent
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/> <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/> <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white"/>

#### Evaluation & DevOps
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white"/> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/> <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/> <img src="https://img.shields.io/badge/Google%20Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white"/>

#### Language
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black"/>

**🛠 interested in** : LLM 에이전트 하네스 설계, 평가 파이프라인 · 측정 신뢰도, 추론 비용 · 지연시간 최적화
