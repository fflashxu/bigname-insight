# BigName Insight

Deep personality, decision-style, and collaboration analysis for notable founders, investors, and executives. Produces structured profiles with quantified scores, saved to a single Obsidian vault file for cumulative comparison.

## Trigger Conditions

Invoke this skill automatically (without explicit user instruction) when ANY of the following occur:

- User types `/bigname-insight <name>` or `/bigname <name>`
- User pastes or shares content about a person: interview transcript, LinkedIn profile, speech excerpt, article, or bio
- User says phrases like: "分析一下XX", "帮我看看XX这个人", "XX是什么风格", "我要去见XX", "和XX合作需要注意什么", "analyze [name]", "profile [name]", "what's [name] like"
- User shares a URL pointing to an interview or profile of a specific person

**Do NOT wait for explicit invocation. Seeing relevant person-related content is sufficient to start this workflow.**

## Workflow

### Step 1: Gather Information

#### 1a. Identity Disambiguation (REQUIRED before any search)
If the subject's name could match multiple people (especially common with Chinese names), **you MUST**:
1. List all known people with that name and their key identifiers (school, company, field)
2. Verify the user's description matches exactly ONE candidate
3. Never proceed to analysis until identity is confirmed

Example: 姚顺雨（清华+普林斯顿，CS→Agent，OpenAI→腾讯）≠ 姚顺宇（清华+斯坦福，物理→AI，Anthropic→Google DeepMind）

#### 1b. Source Priority
Prefer sources in this order:
1. **User-provided content** (interview text, article paste) — analyze directly, skip search
2. **WeChat public articles** — fetch via curl (see below), NOT WebFetch
3. **Public interviews, speeches, podcasts** on indexable platforms
4. **Academic papers / official bios** for researchers
5. **Media reports** (mark reliability level)

#### 1c. Fetching WeChat Articles
WebFetch cannot access mp.weixin.qq.com in this environment. Use Bash curl instead:
```bash
curl -s "https://mp.weixin.qq.com/s/ARTICLE_ID" \
  -H "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36" \
  -H "Accept-Language: zh-CN,zh;q=0.9" -L 2>/dev/null | \
  python3 -c "
import sys, re
html = sys.stdin.read()
content = re.findall(r'<p[^>]*>(.*?)</p>', html, re.DOTALL)
for p in content:
    text = re.sub('<[^>]+>', '', p).strip()
    if len(text) > 20:
        print(text)
"
```
This works for 张小珺, 36氪, 机器之心, and most Chinese media WeChat articles.

#### 1d. Research Checklist
Use the Agent tool (general-purpose subagent) to research:
1. Background: education, career path, founding story — **verify school/company match user's description**
2. Public interviews, speeches, podcasts — extract **verbatim quotes** (mark reliability: 🔴 paraphrase, 🟡 likely accurate, 🟢 verbatim)
3. Decision patterns: specific documented cases
4. External descriptions: from peers, investors, employees, media
5. Management style, communication patterns

If the user has provided source material directly (URL or pasted text), skip external search and analyze the provided content.

### Step 2: Produce the Analysis

Structure the analysis as follows:

---

#### 核心人格 (Core Personality)
One paragraph. Identify the fundamental mental model that drives this person. Give them a type label (e.g., "工程理性主义者", "终局思维者", "品类猎手"). Explain what makes them distinct from surface-level descriptions.

---

#### 四个核心特征 (Four Core Traits)
Identify the four most defining behavioral traits. For each trait:

```
**[特征名称]** — [1-2句描述]
> 关键引用或行为证据
评分: X/10 | 依据: [具体事实]
```

**特征汇总分**: (sum / 4, rounded to 1 decimal)

---

#### 四维能力评分 (Four-Dimension Scores)

Score each dimension 1–10 with a one-line rationale:

| 维度 | 分数 | 依据 |
|------|------|------|
| 执行力 (Execution) | X/10 | ... |
| 战略力 (Strategic Thinking) | X/10 | ... |
| 沟通难度 (Communication Difficulty) | X/10 | 10=极难合作, 1=极易沟通 |
| 合作友好度 (Collaboration Friendliness) | X/10 | 10=极度友好, 1=高度挑战 |

**综合评分**: (average of 4, rounded to 1 decimal)

---

#### 与已有人物的对比 (Comparison with Existing Profiles)

Read the existing Obsidian file at:
`/Users/harryxu/Library/Mobile Documents/iCloud~md~obsidian/Documents/HarryXu/BigName Insight/BigName Insight.md`

If other profiles exist, generate a comparison table:

| 人物 | 核心驱动 | 执行力 | 战略力 | 沟通难度 | 合作友好度 | 综合 |
|------|---------|--------|--------|----------|------------|------|
| [已有人物1] | ... | X | X | X | X | X |
| [当前人物] | ... | X | X | X | X | X |

If no existing profiles, skip this section.

---

#### 共事注意事项 (Working With This Person)

Three subsections:

**沟通技巧**
- Bullet points on how to frame ideas, what language resonates, what to avoid saying

**工作方式**
- Bullet points on pace, decision-making style, what they expect from collaborators

**雷区**
- Bullet points on what will damage trust or credibility instantly

---

#### 信息来源 (Sources)
List sources used. Mark each:
- 🟢 Verbatim (video/official transcript)
- 🟡 Likely accurate (journalist direct quote)
- 🔴 Paraphrase/summary

---

### Step 3: Save to Obsidian

Read the existing file (if it exists):
`/Users/harryxu/Library/Mobile Documents/iCloud~md~obsidian/Documents/HarryXu/BigName Insight/BigName Insight.md`

**If the file does not exist**, create it with this header:

```markdown
---
type: people-intel
updated: YYYY-MM-DD
count: 0
---

# BigName Insight

> 人物深度分析库——创始人、投资人、高管的风格、决策模式与合作指南。

## 汇总对比表

| 人物 | 类型 | 执行力 | 战略力 | 沟通难度 | 合作友好度 | 综合 | 分析日期 |
|------|------|--------|--------|----------|------------|------|---------|

---
```

**Append** the new profile under the last entry using this template:

```markdown
## [人名] · [类型标签]

**分析日期**: YYYY-MM-DD  
**数据质量**: 🟢X 🟡X 🔴X（原话/可信引用/转述 各N条）

[完整分析内容，按 Step 2 结构]

---
```

Then **update the 汇总对比表** at the top of the file to include the new person.

Also update the frontmatter:
- `updated`: today's date
- `count`: increment by 1

### Step 4: Confirm

Tell the user:
- Profile saved to Obsidian ✓
- Key scores summary (one line)
- One non-obvious insight about this person that they might not expect

## Output Language

Default to Chinese (中文) for all analysis. Use English only for proper nouns, technical terms, or direct quotes originally in English.

## Scoring Guidelines

**执行力 (Execution)**: Speed of translating decisions into action, ability to operate under pressure, track record of delivery
- 9-10: Legendary executor (e.g., builds company in record time, delivers under extreme constraints)
- 7-8: Strong executor, consistent delivery
- 5-6: Average, dependent on team quality
- 1-4: Known for slow execution or frequent pivots without delivery

**战略力 (Strategic Thinking)**: Ability to see non-obvious patterns, identify correct long-term bets before consensus
- 9-10: Multiple contrarian calls proven correct years later
- 7-8: Consistently correct on major directional bets
- 5-6: Follows informed consensus
- 1-4: Reactive, mostly tactical

**沟通难度 (Communication Difficulty)**: How hard it is to get your ideas heard and accepted by this person (higher = harder)
- 9-10: Requires extensive proof, logic must be ironclad, very challenging to influence
- 7-8: High bar, needs strong data and framing
- 5-6: Open to persuasion with reasonable evidence
- 1-4: Collaborative and receptive

**合作友好度 (Collaboration Friendliness)**: How pleasant and productive the working relationship tends to be (higher = better)
- 9-10: Highly supportive, gives autonomy, long-term relationship builder
- 7-8: Good partner once trust is established
- 5-6: Transactional but fair
- 1-4: Demanding, high-conflict, or unpredictable

## Example Invocations

- `/bigname-insight 张一鸣`
- `/bigname 黄峥`
- User pastes a 36kr interview → auto-trigger
- "我下周要见红杉的沈南鹏，帮我分析一下他" → auto-trigger
