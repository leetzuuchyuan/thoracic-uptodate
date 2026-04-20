CLAUDE.md — Thoracic Weekly Report
胸腔科 / 肺癌 / 重症 每週治療趨勢報告

Project Purpose
Auto-generate weekly Markdown reports on thoracic oncology and critical care trends from:

PubMed MCP (mcp__claude_ai_PubMed__search_articles)
ClinicalTrials.gov MCP (mcp__claude_ai_Clinical_Trials__search_trials)
CrossRef API (via python main.py journals)
Web news (OncDaily RSS, OncLive / ESMO / JTO / AJRCCM via Google News RSS)

Before Writing a New Report
MANDATORY — do this BEFORE writing a single word of content:

# 1. Find the latest report
PREV=$(ls reports/ -t | head -1)
echo "Previous report: $PREV"

# 2. Read it fully — note every trial, drug approval, and section topic covered
# 3. Grep key trial names to see what's already documented
grep -E "KEYNOTE|IMpower|FLAURA|LAURA|ADAURA|MARIPOSA|PAPILLON|CROWN|CodeBreaK|KRYSTAL|TROPION|DESTINY-Lung|PANTHER|PACIFIC|CheckMate" reports/$PREV

After reading the previous report, answer these before writing:

Which trials were already covered with final/mature data? → skip entirely
Which trials had interim data last week? → include only if new follow-up published
Which drug approvals were already documented? → skip unless label expanded
Do NOT repeat any finding with identical numbers. Mark new follow-up data explicitly: [更新] before the subsection heading, and state what changed vs last week.

If a section has no genuinely new data this week: write _本週無新訊號_ and move on.

Report File Naming
reports/YYYY-WNN.md
Use ISO week number: python3 -c "from datetime import date; d=date.today(); print(f'{d.year}-W{d.isocalendar()[1]:02d}')".

Report Structure
Required Sections (繁體中文)

# 胸腔科治療趨勢週報 — YYYY-WNN

> 生成日期：YYYY-MM-DD｜資料來源：OncLive · OncDaily · JTO · AJRCCM · ESMO · FDA
> 涵蓋期間：YYYY-MM-DD 至 YYYY-MM-DD

---

## 摘要
（本週五大訊號 — bullet points，含具體數字）

## 一、EGFR 突變 NSCLC
## 二、ALK / ROS1 / RET / MET 靶向治療
## 三、KRAS G12C 與其他新興標靶
## 四、免疫治療（PD-1 / PD-L1）
## 五、抗體藥物複合體（ADC）
## 六、小細胞肺癌（SCLC）
## 七、重症醫學 — ARDS 與機械通氣
## 八、重症醫學 — Sepsis 與器官衰竭
## 九、進行中高優先試驗追蹤
## 十、台灣臨床情境備註
## 十一、本週 Key Takeaways

## 十二、媒體動態
（OncDaily / OncLive / ESMO / IASLC news table）

## 文獻速報 — CrossRef 期刊
（JTO / AJRCCM / Lancet Respir Med 重點文章）

Sections without new data this week should say: _本週無新訊號_

Writing Style
Language: 繁體中文，英文術語保留原文（osimertinib, HR, PFS, OS, ORR, EGFR, ALK 等）
Every clinical claim must cite trial name + author + journal + DOI
Tables: use Markdown tables for comparative data (trial vs control arm)
Numbers: always include HR, CI, p-value when available
Avoid vague superlatives; every "significant" needs a number

Data Pipeline
Run in order before writing:

uv run python main.py scrape          # OncDaily + OncLive + ESMO news
uv run python main.py journals        # CrossRef journal articles

Cached data locations:

data/webscrape_cache.json — web news articles
data/journals_cache.json — CrossRef journal articles

CrossRef filtering note: When writing the report, read data/journals_cache.json and filter in-session — discard any article whose primary topic is not thoracic oncology or critical care. Only include articles confirmed relevant in the 文獻速報 section.

Key Trials to Track (2026)
肺癌：
- LAURA — osimertinib stage III EGFR+ 鞏固治療
- MARIPOSA-2 — amivantamab + lazertinib vs platinum（osimertinib 進展後）
- FLAURA3 — osimertinib + chemo vs osimertinib 一線
- TROPION-Lung08 — Dato-DXd + pembrolizumab 一線非鱗 NSCLC
- DESTINY-Lung03 — T-DXd 在 HER2 突變 NSCLC
- CodeBreaK 200 — sotorasib vs docetaxel KRAS G12C 二線
- KRYSTAL-12 — adagrasib vs docetaxel KRAS G12C 二線

重症：
- PANTHER — subphenotype 導向 ARDS 治療
- PROSPECT — prone positioning + NMB 在中度 ARDS

After Writing
Check word count: report should be 2000–6000 words
Verify every table has header separators (|---|---|)
Commit: git add reports/YYYY-WNN.md && git commit -m "report: YYYY-WNN"
Push → GitHub Action auto-publishes to Wiki

Duplicate-Avoidance Checklist
Before finalising, cross-check against the previous report:

PREV=$(ls reports/ -t | head -2 | tail -1)
grep -E "KEYNOTE|IMpower|FLAURA|LAURA|MARIPOSA|TROPION|PANTHER|CodeBreaK|KRYSTAL" reports/$PREV
grep -E "HR [0-9]|PFS [0-9]|OS [0-9]|ORR [0-9]" reports/$PREV | head -20

Rules:
Same trial + same numbers → delete the section
Same trial + new data (updated follow-up, subgroup, approval) → keep with [更新] tag
Brand new trial → include normally

Claude.ai 手動使用 Prompt（方案一：無 API）
每週把 data/webscrape_cache.json 的內容貼到 Claude.ai，使用以下 prompt：

---
你是胸腔科 / 肺癌 / 重症的醫學文獻整理助理。
以下是本週自動抓取的文章清單，請整理成繁體中文週報。

格式要求：
1. 試驗名稱（若有）
2. 主要結果（含 HR、PFS、OS、ORR 數字，附 95% CI）
3. 臨床意義：對目前 NCCN / ESMO / ATS guideline 的影響
4. 適用族群：ECOG、驅動基因、PD-L1、分期
5. 本週無新資料的章節寫「本週無新訊號」

語言：繁體中文，藥名 / 試驗名 / 基因名保留英文原文。

[貼上 webscrape_cache.json 內容]
---
