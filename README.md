#  안녕하세요, 고용민입니다.

🎓 **B.S. Student, Dept. of Software, Sangmyung University**

🎯 **Target Roles: AI Engineer · Applied AI Engineer · AX Engineer**

단순한 모델 호출을 넘어, 에이전트 하네스(Harness) 설계, 정량적 평가 파이프라인 구축, 비용·지연시간 최적화를 통해 실제 동작하는 AI 시스템 구축을 좋아합니다.


### 🛠 Tech Stack
- **Languages: Python, C++, C**
- **ML/DL: PyTorch, Hugging Face Transformers**
- **LLM / Agent: LangChain, LangGraph, Ollama, PEFT, LoRA, QLoRA**
- **Evaluation: pytest, 통계 검정(McNemar 등), 재현 가능한 실험 러너**
- **Tools: Git, GitHub Actions, Docker, Colab**


---

### 📂 Featured Projects

#### [`Intelligence-Software-Project`](https://github.com/minyi-k03/Intelligence-Software-Project) · 질의응답 에이전트 하네스 설계 (팀장, 4인)
모델(Qwen2.5-7B 4-bit)을 고정하고 에이전트 코드만 바꿔 **정확도 50.8% → 66.7%** (McNemar p < 0.001), 모델 호출 6%·입력 토큰 30% 감소.
- 기준 에이전트(ReAct) 로그에서 낭비를 찾아 라우터 · 근거 판정 · 호출 예산 구조의 LangGraph 에이전트로 재설계
- 평가 세트 해시 고정, 문항 단위 재시작이 되는 측정 러너, 개발 세트에서만 튜닝하는 규칙으로 측정 신뢰도 확보
- 기준선이 검색을 한 번도 하지 않는 버그를 찾아 비교를 공정하게 정정, 절제 실험으로 성능 향상의 대부분이 라우터에서 나왔음을 확인

`LangGraph` `LangChain` `Ollama` `Evaluation`

#### [`DeepLearning-Project`](https://github.com/minyi-k03/DeepLearning-Project) · ModernBERT 층 결합 연구 (2인)
**사전학습 언어모델의 여러 층을 섞으면 분류가 좋아질까?** 6가지 결합 방식을 3개 데이터셋에서 120회 실험으로 비교.
- 고정 백본에서 층 가중치 결합이 마지막 층보다 MNLI 오차율 1.66%p 낮았고(5/5 시드 유의), 파인튜닝하면 이득이 사라짐을 확인
- 판정 규칙을 결과를 보기 전에 고정하고, 파라미터 수를 맞춘 대조군으로 "결합 그 자체의 효과"라는 단정을 스스로 유보
- 테스트 486개와 GitHub Actions CI, 층 벡터 캐시, 공용 GPU 순차 대기열까지 갖춘 CPU 테스트 가능 구조

`PyTorch` `Transformers` `Experiment Design` `CI`

---

### 🔬 Research Experience · CGVI Lab (학부연구생)
인공지능 및 컴퓨터 그래픽스 분야 논문을 서베이하고 공개 코드를 포팅합니다.

- [`CGVI-Lab-Research-Archive`](https://github.com/minyi-k03/CGVI-Lab-Research-Archieve) : 논문 서베이 및 포팅 아카이브
  - **SwiftSketch (SIGGRAPH 2025)** : 이미지→벡터 스케치 생성 디퓨전 모델 서베이 및 포팅

---

### 📫 Contact
GitHub [@minyi-k03](https://github.com/minyi-k03)
