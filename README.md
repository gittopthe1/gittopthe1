<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=220&section=header&text=gittopthe1&fontSize=64&fontColor=ffffff&fontAlignY=38&desc=AI%20%E5%BA%94%E7%94%A8%E5%BC%80%E5%8F%91%20%C2%B7%20Agent%20%C2%B7%20RAG&descAlignY=58&descSize=20" width="100%"/>

<a href="https://github.com/gittopthe1">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2600&pause=900&color=2C9CDB&center=true&vCenter=true&width=760&lines=%E6%8A%8A%E5%A4%A7%E6%A8%A1%E5%9E%8B%E8%90%BD%E5%9C%B0%E6%88%90%E8%83%BD%E4%BA%A4%E4%BB%98%E3%80%81%E8%83%BD%E8%BF%90%E7%BB%B4%E7%9A%84%E7%B3%BB%E7%BB%9F;Agent%20%2F%20RAG%20%2F%20NLP%20%E5%85%A0%E6%A0%88%E5%AE%9E%E6%88%98;2k%2B%20Star%20%E5%BC%80%E6%BA%90%E9%A1%B9%E7%9B%AE%E8%B4%A1%E7%8C%AE%E8%80%85" alt="typing"/>
</a>

<p>
  <img src="https://img.shields.io/badge/%E5%BC%80%E6%BA%90%E8%B4%A1%E7%8C%AE-BossHunter%202k%2B%20%E2%AD%90-FF6B35?style=for-the-badge&logo=github&logoColor=white"/>
  <img src="https://img.shields.io/badge/PR-%E5%B7%B2%E6%8F%90%E4%BA%A4%20182-2C9CDB?style=for-the-badge&logo=git&logoColor=white"/>
  <img src="https://img.shields.io/badge/%E5%B7%B2%E5%90%88%E5%B9%B6-54%20Merged-2EA44F?style=for-the-badge&logo=checkmarx&logoColor=white"/>
</p>

**AI 应用开发工程师方向** —— 专注 Agent 系统、RAG 检索增强与 NLP 模型落地。
不做 demo 级玩具：每个项目都按可交付标准做 —— 真实数据导入、多租户隔离、幂等与安全、回归测试兜底。

</div>

---

## 🏆 开源贡献 · [BossHunter](https://github.com/shengjidaguai-china/BossHunter)

> **2,000+ ⭐ Star 开源项目贡献者**（284 Forks）—— 一款 AI 驱动的求职自动化工具

为 BossHunter 做了系统性安全审计与健壮性治理，累计提交 **182 个 PR**（每个问题可复现 + 回归测试），**54 个已合并进主分支**，2 个开放中；其余因维护者启用「每人同时最多 2 个 open PR」限额被批量关闭（分支与评审保留），正按同类问题归类分批重提，其中 38 个已通过一审。

| 贡献领域 | 代表工作 |
|---|---|
| 🔐 本地服务安全守卫 | 工作台全部 `/api` 本机同源守卫防 DNS rebinding/CSRF；CDP 代理 Host/Origin 校验防接管已登录 Chrome；hostname 点边界校验防子串冒充平台页 |
| 🔑 凭据保护 | Anthropic 跨源重定向不剥 `x-api-key` 外泄修复；畸形 YAML 报错回显 api_key 修复；改 base_url 清凭据、配置下载递归脱敏、凭据/端点同源绑定 |
| 🛡️ SSRF / XSS / 路径安全 | 字体/CSS 抓取盲 SSRF+大小上限（已合并）；简历 Markdown 原始 HTML 转义；简历文件名路径穿越清洗；静态资源符号链接逃逸 |
| 🧱 畸形输入健壮性 | 配置/AI 返回/页面载荷/评分 JSON 全链路降级，畸形输入不再崩进程或静默误判（数十项已合并） |
| 📡 采集可靠性 | 智联/51job/鱼泡/BOSS 解析与断点续采修复：保存失败不推进断点、详情失败隔离、限速升档、身份校验 |
| ⚙️ 状态机与并发一致性 | 评分落库/标记已发送/简历审核状态 CAS、退款式幂等、锁竞态与安全锁只延长不缩短 |
| 🚀 启动器与运行时 | 启动器假 ready/探针冒充防护、CDP session 失效重连、数据文件权限 0700/0600、Dependabot |

<p>
  <a href="https://github.com/shengjidaguai-china/BossHunter/pulls?q=is%3Apr+author%3Agittopthe1">
    <img src="https://img.shields.io/badge/%E6%9F%A5%E7%9C%8B%E6%88%91%E7%9A%84%E5%85%A8%E9%83%A8%20PR-BossHunter-181717?style=flat-square&logo=github"/>
  </a>
  <img src="https://img.shields.io/github/stars/shengjidaguai-china/BossHunter?style=flat-square&logo=github&label=BossHunter%20Stars&color=FF6B35"/>
</p>

---

## 🚀 精选项目

### 🤖 电商商家客服 Agent
面向真实商家场景的智能客服系统，按付费交付标准打磨：

- **真实文件导入**：商品 / 订单 / 物流数据批量导入，多商家数据隔离
- **混合检索**：BM25 + jieba 分词 + RRF 融合排序，知识库问答有据可依
- **交易安全**：退款幂等设计，重复请求不重复退款
- **工程质量**：278 个自动化测试，30 任务评测集验证机制完整性

### 🩺 中文医疗实体识别 + RAG 知识库
- **MacBERT Span 模型**做 CMeEE 中文医疗命名实体识别，验证集 **Micro F1 0.6682**（两轮迭代 0.6236 → 0.6682）
- 配套 **RAG 医疗知识库**问答，140 个测试覆盖

### 🧠 [多序列 MRI 脑肿瘤分割](https://github.com/gittopthe1/brats-multimodal-fusion)
- BraTS 四序列（FLAIR / T1 / T1ce / T2）四分支 2D U-Net，**自适应融合**各模态特征
- 368 例患者级划分，WT / TC / ET 三区域 Dice + HD95 完整评估，含消融与对比模型

> 前两个项目仓库整理中，面试可现场演示与讲解架构。

---

## 🛠️ 技术栈

<div align="center">

<img src="https://skillicons.dev/icons?i=python,pytorch,fastapi,langchain,redis,docker,git,linux,vue,ts&theme=dark&perline=10"/>

<p>
  <img src="https://img.shields.io/badge/Agent-LangGraph-1C3C3C?style=flat-square"/>
  <img src="https://img.shields.io/badge/RAG-BM25%20%2B%20RRF%20%E6%B7%B7%E5%90%88%E6%A3%80%E7%B4%A2-2C9CDB?style=flat-square"/>
  <img src="https://img.shields.io/badge/NLP-Transformers%20%2F%20MacBERT-FF6B35?style=flat-square"/>
  <img src="https://img.shields.io/badge/%E5%AE%89%E5%85%A8%E5%AE%A1%E8%AE%A1-%E5%AE%88%E5%8D%AB%20%2F%20SSRF%20%2F%20XSS-2EA44F?style=flat-square"/>
</p>

</div>

- **AI 应用**：LangGraph Agent 编排、RAG 流水线（切分 / 检索 / 重排 / 引用）、大模型 API 集成与凭据安全
- **模型训练**：PyTorch、Transformers 微调、医学影像分割、Kaggle GPU 实验管理
- **后端工程**：Python / FastAPI、并发与幂等、配置与凭据治理、自动化测试
- **安全意识**：DNS rebinding、CSRF、SSRF、XSS、凭据外泄路径审计 —— 在 2k+ Star 项目里实战验证

---

## 📊 GitHub 数据

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=gittopthe1&theme=tokyonight" width="100%"/>

<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=gittopthe1&theme=tokyonight"/>
<img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=gittopthe1&theme=tokyonight"/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=gittopthe1&theme=tokyonight&hide_border=true"/>

</div>

---

<div align="center">

### 📫 找我聊聊

<a href="https://github.com/gittopthe1">
  <img src="https://img.shields.io/badge/GitHub-gittopthe1-181717?style=for-the-badge&logo=github"/>
</a>

**正在寻找 AI 应用开发 / Agent / RAG 方向的机会** —— 欢迎通过 GitHub 联系我。

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=110&section=footer" width="100%"/>

<sub>统计卡片由第三方公开服务生成</sub>

</div>
