### Hi, I'm Lân. I build machine-learning systems that can show their evidence.

I work across the whole path of a model: cleaning and versioning data, training and fine-tuning models, and shipping LLM and RAG applications that point to where every answer comes from. I studied Data Science at the Industrial University of Ho Chi Minh City (GPA 3.61/4.0) and I am currently an AI intern at two companies in Ho Chi Minh City.

**Open to full-time AI/ML Engineer roles from December 2026.**
[Portfolio](https://wsunicorn.github.io) · [LinkedIn](https://www.linkedin.com/in/wsunicorn/) · nguyenngoclan120904@gmail.com

#### Where I work now

- **TMA Solutions, AI Engineer Intern.** I built the retrieval and output-validation layers of an LLM pipeline that drafts structured exercises. Valid drafts rose from 34 of 40 to 40 of 40.
- **InspireUI, Mobile AI Developer Intern.** I designed and built an AI study app that answers only from the learner's own documents and cites the page. On 157 test questions, 99.5% of its citations were correct.

#### Selected work

**LLM and RAG**

| Project | What it solves | Result |
|---|---|---|
| [viragops](https://github.com/wsunicorn/viragops) | Question answering over university regulations, where every change to retrieval, prompts or models must pass an automated quality gate | Recall@5 of 0.932; the gate blocked all 9 harmful changes in 16 scenarios, with no false alarms |
| [AI-Agent-Platform-with-Human-Approval](https://github.com/wsunicorn/AI-Agent-Platform-with-Human-Approval) | A customer-support agent that classifies tickets, drafts replies and calls tools, while a person approves every sensitive action | Three-level action policy (safe, needs approval, blocked), full audit log, unit to end-to-end tests |

**NLP and research**

| Project | What it solves | Result |
|---|---|---|
| [vihallulens](https://github.com/wsunicorn/vihallulens) | Bachelor's thesis: detecting hallucinations in Vietnamese RAG from the model's own attention | A 2,271-parameter classifier matches fine-tuned PhoBERT-large (macro-F1 0.745 vs 0.749) |
| [Medical-VQA-Vietnamese](https://github.com/wsunicorn/Medical-VQA-Vietnamese) | Answering questions about medical images in Vietnamese | 0.76 to 0.81 test accuracy; BERTScore F1 of 0.743 on open answers, with ViT + ViT5 fine-tuned by LoRA |

**Computer vision**

| Project | What it solves | Result |
|---|---|---|
| [VEHICLE-COUNTING-SYSTEM](https://github.com/wsunicorn/VEHICLE-COUNTING-SYSTEM-USING-DETECTION-TRACKING-COUNTING) | Counting vehicles by turning movement from a fixed traffic camera | 98.96% counting accuracy (95 of 96 vehicles) with YOLO and Kalman/Hungarian tracking |

**Machine learning and MLOps**

| Project | What it solves | Result |
|---|---|---|
| [sleep-disorder-mlops](https://github.com/wsunicorn/sleep-disorder-mlops) | A 7-class sleep-disorder classifier from EEG signals, run like a production service | Data versioned with DVC, models in an MLflow registry, retraining on drift, CI/CD to AWS ECS |

**Data analysis**

| Project | What it solves | Result |
|---|---|---|
| [Risk-sensitiveRLForTrading](https://github.com/wsunicorn/Risk-sensitiveRLForTrading) | Do risk-aware reinforcement-learning agents hold up better than buy-and-hold in a crash? | In the 2020 crash, CVaR-PPO kept the worst drawdown at 15% against 34%; in the 2023–24 bull market, buy-and-hold still won |

Each project page on the [portfolio](https://wsunicorn.github.io/projects/) explains the problem, how I evaluated it, what did not work, and links the file behind every number.

#### How I work

- I fix the test set and the pass mark before running an experiment, not after.
- I report limits and negative results next to the headline numbers.
- I treat output from a model or a coding agent as a draft: I check it against evidence and tests before I accept it.

#### Tools

- **LLM and RAG:** LangGraph, LangChain, LiteLLM, Qdrant, PostgreSQL + pgvector, Langfuse
- **Machine learning:** PyTorch, Transformers, scikit-learn, LightGBM, LoRA fine-tuning, YOLO
- **Data and MLOps:** Python, SQL, Pandas, DVC, MLflow, Docker, GitHub Actions, AWS ECS
- **Backend and apps:** FastAPI, Django, Redis, React Native
