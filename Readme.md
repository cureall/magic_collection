# MTGA Collection (AI-Ready Dataset)

my own collection ,no use for other user

这是一个专为大语言模型（LLM）及 AI Agent 优化的《万智牌：竞技场（MTGA）》个人卡牌收藏数据集。原始收藏数据经过去重、瘦身与防截断切片处理，确保 AI 能够以极低的上下文成本 **100% 精确无损** 地读取全部可用构筑牌池。
对其他玩家完全无用，只针对一个具体玩家。

---

## 📦 文件结构说明

* **`mtga_collection_forAI_1.csv` ~ `mtga_collection_forAI_Y.csv`**：面向 AI 读取的分片核心牌库（按字母顺序切片，单个文件控制在 ~15 KB 以内，避免触发网页抓取工具 ~24 KB 的单页截断限制）。

### 数据格式与校验机制
每个分片文件严格遵循以下结构：
```csv
# file=X/Y, rows=N, total_rows=NN
Name,Count
A Killer Among Us,2
...
# END_OF_FILE
```
* **第一行元数据**：标明当前分片序号、本文件卡牌行数及全库总行数。
* **极简字段（`Name,Count`）**：移除了 `Color` 与 `mana_cost` 等 AI 已知的冗余属性，最大化降低 Token 占用。
* **完整性哨兵（`# END_OF_FILE`）**：位于每个文件末行。若 AI 读取结果中未出现该标记，说明数据在传输或抓取过程中发生了截断。

---

## 📋 收录范围与构筑前提（AI 必读）

为压缩体积，AI 专用分片文件已剔除以下类别：
1. **Common（铁牌）**
2. **Basic Land（基本地）**
3. **Token（衍生物）**

**⚠️ AI 构筑默认前提**：
* 本仓库中仅显式记录 **Uncommon（银）、Rare（金）、Mythic（秘稀）** 以及特殊/奖励插槽稀有度单卡。
* **所有未列出的 Common（铁牌）与 Basic Land（基本地），均默认用户已完整拥有（视作满编 4 张 / 无限张）**，构筑时可直接自由使用。

---

## 🤖 给 AI Agent 的读取与缓存避坑指南

1. **必须全量并发读取**：构筑任何套牌前，必须完整读取全部分片（`_1` 至 `_Y`），严禁只读部分分片或跳过多色/地牌的核对。
2. **校验哨兵标记**：必须确认每个文件末尾均读到了 `# END_OF_FILE`，方可认定本次读取无损。
3. **绕过缓存机制**：
   * GitHub 对 `/raw/refs/heads/main/...` 路径存在约 **5 分钟** 的 CDN 缓存。
   * 仓库更新后若需 AI 立即读取最新版本，提示用户手工贴出带 **Commit Hash** 的 Raw 链接（例如 `.../raw/<commit_id>/mtga_collection_forAI_1.csv`），即可 0 秒穿透 CDN 与模型抓取缓存。
4. **URL 白名单提示**：部分聊天型网页浏览模型限制“仅能访问用户 Prompt 中明确给出的完整 URL”，此时需由用户在对话中直接粘贴全部 Raw 链接。
