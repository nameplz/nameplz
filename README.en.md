<!-- Language switch -->

[한국어](./README.md) · **English**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.png">
  <img src="./banner-light.png" alt="YuHyeon Kim" width="100%">
</picture>

# YuHyeon Kim

**NLP & LLM engineer** · medical text augmentation · prompt engineering · tooling for AI coding agents

I finished an M.S. in Convergence Software at Hallym University (Feb 2026), after researching in its NLP lab from 2022 until early 2026. My research is about getting reliable results from language models when data is scarce: LLM-based text augmentation, confidence-based filtering, and few-shot prompting for medical reports. I published two first-author papers in SCIE. Lately I build harnesses and plugins for AI coding agents.

[![Google Scholar](https://badgen.net/badge/icon/Google%20Scholar?label&color=4285F4&icon=googlescholar)](https://scholar.google.com/citations?user=-rAA-xIAAAAJ)
[![Paper 2025](https://badgen.net/badge/icon/Applied%20Sciences%202025?label=Paper&color=0B6E4F)](https://www.mdpi.com/2076-3417/15/17/9376)
[![Paper 2024](https://badgen.net/badge/icon/Applied%20Sciences%202024?label=Paper&color=0B6E4F)](https://www.mdpi.com/2076-3417/14/19/8652)

## 🔬 Research & publications

- **[Applied Sciences (SCIE), 2025]** [One Report, Multifaceted Views: Multi-Expert Rewriting for ECG Interpretation](https://www.mdpi.com/2076-3417/15/17/9376) · *first author*
  Gave Phi-4 five medical-expert personas to rewrite ECG reports from different viewpoints, and built a GrowNet hybrid whose weak learners are BiomedBERT. F1 went from 0.6698 to 0.8421 over training on the original data.
- **[Applied Sciences (SCIE), 2024]** [Language Model-based Text Augmentation System for Cerebrovascular Disease related Medical Report](https://www.mdpi.com/2076-3417/14/19/8652) · *first author*
  A fine-tuned DistilGPT-2 generates synthetic reports, and a BioBERT classifier keeps only high-confidence samples. Accuracy rose from 61.16% to 81.44%.
- **[KCC 2025]** Few-shot prompt-based classification of cardioembolic vs. non-cardioembolic stroke in CT reports
  OpenBioLLM-Llama3-70B with chain-of-thought few-shot prompting, 6 examples and no fine-tuning: 75.35% accuracy, F1 0.7788, with reasoning and key keywords in the output.

**M.S. thesis:** [의료 인공지능을 위한 텍스트 증강: 비용 효율적 생성과 임상적 다양성 확보](https://www.riss.kr/search/detail/DetailView.do?p_mat_type=be54d9b8bc7cdb09&control_no=f4fd217cd2306763ffe0bdc3ef48d419) (*Text Augmentation for Medical AI: Cost-Efficient Generation and Clinical Diversity*)

## 🛠️ Open-source projects

| Project                                                           | What it is                                                                                                          | Stack      |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ---------- |
| [**Default-stack**](https://github.com/nameplz/Default-stack)     | A light harness for Claude Code and Codex that takes a vague idea from casual chat to a verified implementation.    | Python     |
| [**Pi Reins**](https://github.com/nameplz/pi-reins)               | An experimental, opt-in Pi package for evaluating small improvements to GPT-assisted software development.          | Python     |
| [**TUI Auto Resume**](https://github.com/nameplz/tui-auto-resume) | An Orca plugin that automatically resumes idle Codex, Claude Code, and Antigravity TUI sessions after quota resets. | TypeScript |

## 🎓 Earlier projects

- **School-violence prevention chatbot (2023):** a KakaoTalk chatbot for elementary students on AWS Lambda, API Gateway, and RDS, with a cosine-similarity hybrid response that returns verified answers first. Best Paper Award, Korean Society of Computer and Information.
- **User-reaction analysis with topic modeling (2022):** crawled about 100,000 community posts and used LDA topic modeling to analyze 7 main user reactions to a game company's issue response.

## 🧰 Tech stack & interests

![Python, PyTorch, TensorFlow](https://skillicons.dev/icons?i=py,pytorch,tensorflow&perline=5)

**AI coding agents:** Claude Code · Codex · Cursor · Antigravity · Agent Harnesses · Agent Skills · Multi-agent Orchestration · Agent Evals\
**Languages & frameworks:** Python · PyTorch · TensorFlow · Transformers\
**NLP & LLM:** Prompt Engineering · Text Data Augmentation · Few-shot Prompting · Text Classification\
**ML & data:** Gradient Boosting · Class Imbalance Handling · Data Filtering\
**Dev & infra:** GitHub Actions · Docker · SQLite · Cloudflare Workers

**Interests:** AI Agents · Agentic Workflow · AI Coding Agents · Agent Harnesses · Agent Evals · Prompt Engineering · Low-resource Environments
