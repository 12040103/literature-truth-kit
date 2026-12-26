<p align="center">
  <img src="./assets/banner.svg" alt="Literature Truth Kit" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/License-MIT-047857?style=for-the-badge" alt="MIT">
  <img src="https://img.shields.io/badge/API%20Cost-%240%20Free-1d4ed8?style=for-the-badge" alt="Free">
  <img src="https://img.shields.io/badge/Dependencies-Python%20Stdlib%20Only-b45309?style=for-the-badge" alt="Stdlib">
  <img src="https://img.shields.io/badge/Output-RIS%20%7C%20BibTeX%20%7C%20PRISMA%20HTML-6d28d9?style=for-the-badge" alt="Output">
</p>

> **专治大模型写论文/写综述“一本正经胡编假文献和假 DOI”！**  
> 完全基于 **OpenAlex 公开学术库 + Python 标准库（零第三方包、免 API Key）**，自动完成循证检索、PRISMA 计数链、证据分级与 Zotero/EndNote 题录导出。

<p align="center">
  <img src="./assets/workflow_lit.svg" alt="Literature Truth Kit Workflow" width="96%" />
</p>

---

### 🔥 为什么本硕博和高校老师都在找这套工具？

| 痛点 | 直接问大模型写综述 | 使用 `literature-truth-kit` |
|---|---|---|
| **文献真实性** | 经常张冠李戴、凭空编造不存在的 DOI | **100% 来自 OpenAlex 真实接口**，无真实 DOI 绝不入表 |
| **使用成本** | 各种文献数据库付费订阅或昂贵 API | **0 元、免注册、免 API Key**，利用 OpenAlex 免费额度运行 |
| **可复现性** | 换次对话结果全变，审稿人一问就露馅 | 自动生成 **PRISMA 计数链 + 检索式快照 + 十节审计报告** |
| **软件对接** | 手动复制粘贴改格式 | 一键输出 **`.ris` / `.bib` / `.csv`**，直接拖进 Zotero / EndNote |

---

### 🚀 30 秒快速上手

```bash
git clone https://github.com/12040103/literature-truth-kit.git
cd literature-truth-kit
python3 scripts/oalit.py --help
```

也可以直接把整个仓库丢给 **Claude Code / WorkBuddy / Antigravity / Cursor** 当作标准科研 Skill 调用（完整规则与参数详见 [`SKILL.md`](./SKILL.md) 与 [`references/`](./references/)）。

---

### 🤖 周博士 · AI 数字分身（24 小时在线数字人）

> **不加私人微信、不耗费双方时间，直接和我的 AI 数字分身聊：**  
> 👉 [**点此微信直连「周博士 · AI 数字分身」↗**](https://work.weixin.qq.com/kfid/kfced7543147a2842e0)  
> 支持 24 小时自助领取开源 Skill 一句话安装口令、查询《求真六部曲》全本与学习单、咨询高校公益合作或企业 AI 落地评估。

### 📺 全平台官方阵地（全网统一搜索：`求真本分`）

| 阵地类型 | 平台 | 搜索名 | 主要更新内容 |
|---|---|---|---|
| **主力视频号** | **微信视频号** / **抖音** / **B 站** | **`求真本分`** | 10 分钟+ 横屏实战教程（百业 AI 100 讲 / 开源×一人公司 / AI 底层课与 FDE / 求真晨读会） |
| **深度图文** | **今日头条** / **知乎** / **微信公众号** | **`求真本分`** | 开源神器实测拆解、FDE 与一人公司算账深度长文、配套图文精读与工具领取 |

> ⭐ 觉得这些开源项目和实战内容对你有帮助，欢迎点亮右上角 **Star** 支持周博士持续更新！
