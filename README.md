# gittopthe1

AI application engineer focused on **Agent systems, RAG, and NLP** — building LLM applications to a deliverable standard: real data import, multi-tenant isolation, idempotency, security guards, and regression tests. **60 merged PRs** across four upstream open-source projects (evidence below).

## Upstream contributions

Merged PRs as of 2026-12-31. Each row links to representative merged PRs and to the full merged-PR query for that repository.

| Project | Stars | Merged PRs | Representative merged PRs | All merged |
|---|---:|---:|---|---|
| [RAGFlow](https://github.com/infiniflow/ragflow) — RAG engine | ~97k | 2 | [#24418](https://github.com/infiniflow/ragflow/pull/24418), [#24527](https://github.com/infiniflow/ragflow/pull/24527) | [query](https://github.com/infiniflow/ragflow/pulls?q=is%3Apr+author%3Agittopthe1+is%3Amerged) |
| [MaxKB](https://github.com/1Panel-dev/MaxKB) — knowledge-base QA platform | 23.8k | 1 | [#8549](https://github.com/1Panel-dev/MaxKB/pull/8549) | [query](https://github.com/1Panel-dev/MaxKB/pulls?q=is%3Apr+author%3Agittopthe1+is%3Amerged) |
| [boss-helper](https://github.com/Ocyss/boss-helper) | 2,806 | 2 | [#189](https://github.com/Ocyss/boss-helper/pull/189), [#191](https://github.com/Ocyss/boss-helper/pull/191) | [query](https://github.com/Ocyss/boss-helper/pulls?q=is%3Apr+author%3Agittopthe1+is%3Amerged) |
| [BossHunter](https://github.com/shengjidaguai-china/BossHunter) — AI job-search automation | 2,061 | 55 | [#840](https://github.com/shengjidaguai-china/BossHunter/pull/840) and 54 more | [query](https://github.com/shengjidaguai-china/BossHunter/pulls?q=is%3Apr+author%3Agittopthe1+is%3Amerged) |

Full cross-repository query: [all merged PRs by gittopthe1](https://github.com/search?q=author%3Agittopthe1+type%3Apr+is%3Amerged&type=pullrequests) (207 submitted in total, 16 currently open).

Working style for upstream fixes: one verified issue per PR, isolated reproduction first, regression test included, self-reviewed before submission.

For BossHunter I ran a systematic security and robustness audit (182 PRs submitted, 55 merged, 1 open; the remainder were bulk-closed when maintainers introduced a max-2-open-PRs-per-person limit, with branches and reviews kept for grouped resubmission).

<details>
<summary>BossHunter contribution areas (7 domains)</summary>

| Area | Representative work |
|---|---|
| 🔐 Local-service security guards | Same-origin guard on all workbench `/api` routes against DNS rebinding/CSRF; CDP proxy Host/Origin validation against hijacking a logged-in Chrome; hostname dot-boundary checks against substring impersonation of platform pages |
| 🔑 Credential protection | Fixed `x-api-key` leaking on cross-origin redirects; malformed-YAML errors echoing the api_key; credential clearing on base_url change, recursive redaction in config downloads, credential/endpoint origin binding |
| 🛡️ SSRF / XSS / path safety | Blind SSRF + size caps on font/CSS fetching (merged); raw-HTML escaping in resume Markdown; path-traversal cleaning of resume filenames; symlink escape in static assets |
| 🧱 Malformed-input robustness | Graceful degradation across config / AI responses / page payloads / scoring JSON — malformed input no longer crashes the process or silently misjudges (dozens merged) |
| 📡 Collection reliability | Parser and resumable-collection fixes for Zhaopin/51job/Yupao/BOSS: failed saves don't advance checkpoints, detail failures are isolated, rate-limit step-up, identity checks |
| ⚙️ State machines & concurrency | CAS on scoring persistence / sent-marking / resume-review state, refund-style idempotency, lock races, security locks that only extend, never shorten |
| 🚀 Launcher & runtime | Fake-ready/probe impersonation guards, CDP session reconnect, data-file permissions 0700/0600, Dependabot |

</details>

## Selected projects

Private repositories — no public links; architecture and live demos available in interviews.

| Project | What it is | Evidence |
|---|---|---|
| Merchant customer-service Agent *(private)* | LangGraph-based AI support for e-commerce merchants: real product/order/policy file import, multi-merchant data isolation, BM25 + jieba + RRF hybrid retrieval, refund idempotency with human approval | 329 automated tests; 30-task scenario set 30/30 in two DeepSeek rounds (refund chain 6/6); frozen external 50-task set mean 45.5/50 (rounds of 47 and 44) |
| Chinese medical NER + RAG knowledge base *(private)* | MacBERT span model for CMeEE medical entity recognition, plus a guarded RAG medical QA knowledge base | Validation Micro F1 0.6682; frozen 120-question QA set: 95.7% key-point hit, 96.1% correct refusal, 0 dangerous answers (knowledge-base QA metric, not clinical validation); 182 tests |
| Multi-sequence MRI brain-tumor segmentation *(private)* | BraTS four sequences (FLAIR/T1/T1ce/T2), four-branch 2D U-Net with adaptive modality fusion, patient-level split over 368 cases, WT/TC/ET Dice + HD95 with ablations | Main model mean Dice 0.8216 on the 37-case test set; differences vs. ablation variants are not statistically significant |

## Tech stack

<img src="https://skillicons.dev/icons?i=python,pytorch,fastapi,redis,docker,git,linux,vue,ts&perline=9" alt="Python, PyTorch, FastAPI, Redis, Docker, Git, Linux, Vue, TypeScript"/>

LangGraph agent orchestration · RAG pipelines (chunking / hybrid retrieval / reranking / citations) · Transformers fine-tuning · FastAPI backends · security auditing (SSRF, XSS, CSRF, DNS rebinding, credential-leak paths)

---

## 中文简介

AI 应用开发方向，专注 Agent 系统、RAG 检索增强与 NLP 模型落地，不做 demo 级玩具：项目按可交付标准打磨 —— 真实数据导入、多商家隔离、退款幂等、安全守卫与回归测试兜底。开源方面已在 RAGFlow（约 9.7 万 Star）、MaxKB、boss-helper、BossHunter 四个上游项目合并 60 个 PR，每个问题先隔离复现、带回归测试、自审后再提交。自有项目（商家客服 Agent、中文医疗实体识别 + RAG 知识库、多序列 MRI 脑肿瘤分割）为私有仓库，面试可现场演示与讲解架构。正在寻找 AI 应用开发 / Agent / RAG 方向的机会，欢迎通过 GitHub 联系。
