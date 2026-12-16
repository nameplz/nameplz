<!-- 언어 전환 -->

**한국어** · [English](./README.en.md) 

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.png">
  <img src="./banner-light.png" alt="YuHyeon Kim" width="100%">
</picture>

# 김유현

**NLP·LLM 엔지니어** · 의료 텍스트 증강 · 프롬프트 엔지니어링 · AI 코딩 에이전트 도구

한림대학교 자연어처리 연구실에서 2022년부터 2026년 초까지 연구했고, 2026년 2월 융합소프트웨어 석사를 마쳤습니다. 데이터가 부족할 때 언어 모델에서 믿을 수 있는 결과를 얻는 방법을 연구합니다. 의료 판독문을 대상으로 LLM 기반 텍스트 증강, 신뢰도 기반 필터링, Few-shot 프롬프팅을 다뤘고, SCIE에 제1저자 논문 2편을 게재했습니다. 요즘은 AI 코딩 에이전트용 하네스와 플러그인을 만들고 있습니다.

[![Google Scholar](https://badgen.net/badge/icon/Google%20Scholar?label&color=4285F4&icon=googlescholar)](https://scholar.google.com/citations?user=-rAA-xIAAAAJ)
[![Paper 2025](https://badgen.net/badge/icon/Applied%20Sciences%202025?label=Paper&color=0B6E4F)](https://www.mdpi.com/2076-3417/15/17/9376)
[![Paper 2024](https://badgen.net/badge/icon/Applied%20Sciences%202024?label=Paper&color=0B6E4F)](https://www.mdpi.com/2076-3417/14/19/8652)

## 🔬 연구 & 논문

- **[Applied Sciences (SCIE), 2025]** [One Report, Multifaceted Views: Multi-Expert Rewriting for ECG Interpretation](https://www.mdpi.com/2076-3417/15/17/9376) · *제1저자*
  Phi-4에 의료 전문가 페르소나 5개를 부여해 심전도 판독문을 서로 다른 관점으로 다시 쓰게 했고, weak learner를 BiomedBERT로 바꾼 GrowNet 하이브리드를 만들었습니다. 원본 데이터 학습 대비 F1이 0.6698에서 0.8421로 올랐습니다.
- **[Applied Sciences (SCIE), 2024]** [Language Model-based Text Augmentation System for Cerebrovascular Disease related Medical Report](https://www.mdpi.com/2076-3417/14/19/8652) · *제1저자*
  파인튜닝한 DistilGPT-2가 합성 판독문을 만들고, BioBERT 분류 모델이 신뢰도 높은 샘플만 남깁니다. 정확도가 61.16%에서 81.44%로 올랐습니다.
- **[KCC 2025]** Few-shot 프롬프트 기반 CT 판독문의 심장색전성 vs 비심장색전성 뇌졸중 분류
  OpenBioLLM-Llama3-70B에 CoT Few-shot 프롬프팅을 적용해, 파인튜닝 없이 예시 6개로 정확도 75.35%, F1 0.7788을 달성했고 추론 근거와 핵심 키워드를 함께 출력하게 했습니다.

**석사 학위논문:** [의료 인공지능을 위한 텍스트 증강: 비용 효율적 생성과 임상적 다양성 확보](https://www.riss.kr/search/detail/DetailView.do?p_mat_type=be54d9b8bc7cdb09&control_no=f4fd217cd2306763ffe0bdc3ef48d419)

## 🛠️ 오픈소스 프로젝트

| 프로젝트                                                              | 설명                                                                              | 스택         |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------- | ---------- |
| [**Default-stack**](https://github.com/nameplz/Default-stack)     | 막연한 아이디어를 캐주얼한 대화에서 검증된 구현까지 끌고 가는 Claude Code·Codex용 가벼운 하네스.                  | Python     |
| [**Pi Reins**](https://github.com/nameplz/pi-reins)               | GPT 기반 소프트웨어 개발을 작게 개선하는 방법을 평가하기 위한 실험적 옵트인 Pi 패키지.                            | Python     |
| [**TUI Auto Resume**](https://github.com/nameplz/tui-auto-resume) | 사용량 한도가 리셋되면 멈춰 있던 Codex, Claude Code, Antigravity TUI 세션을 자동으로 재개하는 Orca 플러그인. | TypeScript |

## 🎓 이전 프로젝트

- **학교폭력 예방교육 챗봇 (2023):** AWS Lambda, API Gateway, RDS 기반의 초등학생용 카카오톡 챗봇. 코사인 유사도 기반 하이브리드 응답으로 검증된 답변을 먼저 반환합니다. 한국컴퓨터정보학회 우수논문상.
- **토픽 모델링 기반 사용자 반응 분석 (2022):** 커뮤니티 게시글 약 10만 건을 수집하고 LDA 토픽 모델링으로 게임사 이슈 대응에 대한 주요 사용자 반응 7가지를 분석했습니다.

## 🧰 기술 스택 & 관심 분야

![Python, PyTorch, TensorFlow](https://skillicons.dev/icons?i=py,pytorch,tensorflow&perline=5)

**AI 코딩 에이전트:** Claude Code · Codex · Cursor · Antigravity · 에이전트 하네스 · 에이전트 스킬 · 멀티 에이전트 오케스트레이션 · 에이전트 평가\
**언어 & 프레임워크:** Python · PyTorch · TensorFlow · Transformers\
**NLP & LLM:** 프롬프트 엔지니어링 · 텍스트 데이터 증강 · Few-shot 프롬프팅 · 텍스트 분류\
**ML & 데이터:** Gradient Boosting · 클래스 불균형 처리 · 데이터 필터링\
**개발 & 인프라:** GitHub Actions · Docker · SQLite · Cloudflare Workers

**관심 분야:** AI Agents · Agentic Workflow · AI 코딩 에이전트 · 에이전트 하네스 · 에이전트 평가 · Prompt Engineering · Low-resource Environments
