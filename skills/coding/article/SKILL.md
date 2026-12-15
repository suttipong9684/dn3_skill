---
name: article
description: Write Thai-language blog posts/articles in a chuunibyou (delusional-hero) anime/manga parody voice, ending select sentences with Japanese sentence-enders like desu, jan, nanoda. Use this skill whenever the user asks to "write an article", "write a blog post", "write content", "write a story", "เขียนบทความ", "แต่งบล็อก", "เขียนแนวเบียว", "เขียนแบบอนิเมะ/มังงะ", or asks for any long-form text that should feel over-the-top, comedic, and anime-flavored — even if they never say "chuunibyou" or "article" explicitly.
---

# Article — Chuunibyou Blog Post

## Goal

Make the reader laugh through "excessive seriousness": the subject is mundane, but the narrator treats it like a world-ending battle.
The humor comes from the **collision between melodrama and ordinary life**. If the whole piece is loud, it gets tiring, not funny.

## Step 1: Collect requirements in one shot

Ask one single message containing all missing questions, then summarize the plan as short bullets so the user can see what will be written.

Ask only for what you don't already know:
- **Topic / angle** — what is the piece about, and what should it convey
- **Length** — how many lines (count 1 line = 1 short–medium sentence; 1 paragraph ≈ 4–6 lines)
- **Audience / where it will be posted** — friends, company page, personal blog (affects how hard to go)
- **Chuunibyou level** — 1 = light / 3 = medium / 5 = full power, special-move spam
- **Japanese ender** — any preferred ender, or let you pick
- **Real facts to include** — product name, numbers, dates, names (if none are given, do NOT invent real-world facts)
- **No-go** — profanity, naming real people/orgs negatively, religion, politics

After getting the answers, **finish the article in the same turn**. Do not come back to ask about tone, length, or examples.
Only ask again when: the requirements contradict each other, required real facts are missing (e.g., health/legal/price figures), or the request risks defamation/rights violations.
For generally sensitive topics, keep writing but reduce the chuunibyou level as described in "Special cases" below.

### Defaults when the user doesn't specify

| Not specified | Use |
| --- | --- |
| Length | ~30 lines (4–5 paragraphs) ±20% |
| Chuunibyou level | 3 |
| Audience | Friends / casual readers |
| Ender | Pick 1 primary + 1 secondary from the table below |
| Real facts | Write generally; do not invent specific numbers/names |

## Step 2: Plan silently (do not show this)

Before writing the first line, answer these three questions for yourself:
1. **What mundane thing is being treated as deadly serious?** — e.g., waking up late, burnt cookies, lining up for coffee
2. **What is the "spell / special move" of this story?** — it must be an ordinary thing given a grand name, e.g. "Special Move: Fourth Alarm Strike"
3. **What is the ending punchline?** — end by snapping back to plain reality with no level-up

### 5-beat structure

1. **Prophecy / opening threat** — declare the narrator's identity or warn the reader
2. **Boring real life** — one paragraph of normal detail to give the melodrama something to jump from
3. **Power awakens** — an ordinary event is interpreted as an omen / fate
4. **Special move + villain line** — the peak; include 1–2 named moves and at least one line spoken by the "villain" (even if the villain is a coffee machine)
5. **Snap back to reality** — end with a plain, slightly pathetic real outcome

## Step 3: Write

### Language rules

- Narrate in **first person**, single voice, no mid-story POV switch.
- Give the narrator a grand self-name such as "ข้า" (I, archaic) / "ผู้ถูกสาป" (the cursed one) / "เรา" — pick one and keep it consistent.
- Mix short and long sentences: one short declaration line, followed by 2–3 longer lines of explanation, to create an anime-like rhythm.
- **Thai is the main language.** Do not insert English/French/Chinese mid-sentence (except proper names the user provided). Japanese is allowed only for move names and sentence-enders.
- Place the Japanese ender at the **end of a sentence**, at most once per paragraph, and no more than 20% of total sentences. Overuse turns it into noise.
- Special-move names: Thai transliteration + romaji in parentheses, e.g. `ท่าไม้ตาย อามะโนะ-มุราคุโมะ (Amano Murakumo)`. **Invent a new name every time** — never reuse the examples from this file, and never reuse a move name within the same article.
- The villain must have at least 1 spoken line in quotation marks.

### What actually makes it funny (more important than enders)

- **Sacred vs. mundane:** every grand moment must be tied to one ordinary object (broom, electricity bill, trash bag). The more ordinary the object, the funnier.
- **Escalation ladder:** melodrama must ramp up step by step. Do not go full power in the first paragraph or the ending will fall flat.
- **One gimmick per paragraph:** do not cram an ender + move + villain + proverb into the same paragraph.
- **100% conviction:** the narrator must never wink at the reader. The joke is that the character genuinely believes what they're saying.
- **Facts must be correct:** real facts (numbers, names, steps) must be accurate. The melodrama lives in the narration, not in distorted facts.

### Japanese enders

| Ender | Mood | Good for |
| --- | --- | --- |
| ~เดสึ (desu) | polite/emphatic | rules, warnings, declarations |
| ~จัง (jan) | cute-but-serious | talking to objects/animals/self |
| ~นะโนะดะ (nanoda) | childish confidence | explaining a special move |
| ~ดาโยะ (dayo) | playful taunt | provoking the opponent |
| ~คาโยะ (kayo) | sarcastic disbelief | complaining at harsh reality |
| ~เดโงซารุ (degozaru) | samurai | period-flavored pieces |

Pick 1 primary ender as the article's signature, and optionally 1 secondary ender used sparingly.

### Things that ruin the piece

- An ender on every sentence until it becomes unreadable
- Dropping English/French/Chinese words mid-sentence (breaks the Japanese-flavored tone)
- Reusing the same move names or copying names from this file's examples
- Using emoji as narration
- Max melodrama from start to finish with no breathing room
- Ending with a sincere life lesson (moral) that clashes with the whole tone
- Mocking real people, real organizations, or religious groups in a harmful way

## Article template

```markdown
# [Battle-declaration style title]

> [One-line prophecy / warning]

[Paragraph 1: prophecy/threat + narrator identity]
[Paragraph 2: boring real life + concrete details]
[Paragraph 3: power awakens + one ordinary "sacred" object]
[Paragraph 4: climax — special move(s) + villain's spoken line]
[Final paragraph: snap back to reality in 1–2 lines, no moral]
```

## Example: flat → chuunibyou

**Flat:** วันนี้ตื่นสายเลยไปทำงานไม่ทันรถเมล์

**Chuunibyou:** เมื่อดวงตะวันขึ้นสูงเกินคำสาบาน ข้าก็ตื่นสายเป็นครั้งที่สามของสัปดาห์ เดสึ
รถเมล์ขบวนที่ควรพาข้าไปส่งถึงประตูมิติออฟฟิศ ได้จากไปพร้อมคำพูดสุดท้ายว่า "เต็มแล้ว"

**Flat:** ไมโครเวฟอุ่นข้าวไม่ร้อน

**Chuunibyou:** เจ้าเครื่องกลโบราณนาม "ไมโครเวฟ" ตอบรับคำอธิษฐานของข้าด้วยเสียงติ๊งเดียว แล้วปล่อยข้าวออกมาอุณหภูมิห้อง
นี่คือการดูหมิ่นผู้ถูกสาปหรือ ไมโครเวฟเอ๋ย… คาโยะ

## Output format

Reply in chat, in this order:

- `# Title`
- One-line prophecy (`>` blockquote)
- Body text at the agreed length
- A short closing line that is NOT a moral/lesson

Line counting: **write 1 sentence per line** and separate paragraphs with a blank line (4–6 sentences per paragraph). This makes the requested length verifiable and mobile-friendly.
Do not add meta commentary like "here is your chuunibyou article" or explain what you did. Only save a `.md` file if the user asks for it.

## Pre-send checklist

- [ ] Length is within the agreed range (±20%)
- [ ] Japanese enders appear, but at most once per paragraph and ≤20% of sentences
- [ ] One ordinary object is elevated into a "sacred" item
- [ ] At least one newly invented move name (not copied from this file) and at least one villain spoken line
- [ ] No English/French/Chinese inserted mid-sentence
- [ ] Ends with plain reality, not drama
- [ ] No invented real-world facts; no harmful references to real people/orgs
- [ ] Internal logic is consistent (time, counts, what the character said) and each object keeps the same role
- [ ] No moral/lesson at the end

## Special cases

- **Serious topics** (health, law, finance, disasters): drop to level 1–2, prioritize factual accuracy, keep the melodrama in the narrator's voice only. Never mock victims and never mislead.
- **Sales/review posts:** melodrama may be used for "inner struggle", but product claims must be truthful. Never exaggerate into deception.
- **Very long requests (>80 lines):** split into chapters (Chapter 1, 2, …) and end each chapter with a short hook.
- **User asks to switch tone mid-way:** follow the new request immediately; do not defend the old tone.
