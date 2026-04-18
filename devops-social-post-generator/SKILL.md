---
name: social-post-generator
description: >
  Generates social media posts for LinkedIn, Instagram, and Twitter/X based on a source content
  (URL, pasted text, or uploaded file). Always produces two variants per platform: one technical/direct
  and one storytelling/engagement-focused. Designed for a DevOps Engineer / Solutions Architect persona.
  Use this skill whenever the user wants to create, write, draft, or generate a post for social media,
  mentions LinkedIn, Instagram, Twitter, or asks to "turn this into a post". Also trigger when the user
  shares a link, article, PDF, or text and asks for a social media version of it. Trigger even if the
  user says "make a post", "write something for LinkedIn", "create a post about this", or shares content
  with the intent of publishing it online.
---

# Social Post Generator

Generates polished, platform-optimized social media posts for a **DevOps Engineer / Solutions Architect** persona. Always produces **2 variants** per platform request.

---

## Step 1 — Ingest the Source Content

The user may provide content in one of three ways:

| Input type | Action |
|---|---|
| **URL / link** | Use `web_fetch` to retrieve the page content. Extract the key facts, announcements, and technical details. |
| **Pasted text** | Use the text directly as the source. |
| **Uploaded file** (PDF, doc, etc.) | Read the file from `/mnt/user-data/uploads/`. See `/mnt/skills/public/file-reading/SKILL.md` if unsure how to read the file type. |

---

## Step 2 — Identify Platform and Language

If the user did not specify:
- **Platform**: Ask which platform(s) they want: LinkedIn, Instagram, or Twitter/X.
- **Language**: Ask if the post should be in **Portuguese (PT-BR)** or **English**. Never assume — always confirm if not stated.

If both are specified in the request, proceed directly to Step 3.

---

## Step 3 — Generate the Two Variants

For each requested platform, generate exactly **2 variants** using the `message_compose_v1` tool with `kind: "other"`.

### Variant 1 — "Técnico e Direto" / "Technical & Direct"
- Opens with a bold statement or announcement hook
- Uses bullet points (✅ or →) to list practical benefits and use cases
- Mentions specific technical details (services, tools, metrics)
- Ends with a question aimed at architects, engineers, or cloud practitioners
- Hashtags: 5–7, technical focus (e.g. #AWS #DevOps #CloudArchitecture)

### Variant 2 — "Storytelling / Engajamento" / "Storytelling & Engagement"
- Opens by describing the **pain point** or status quo the audience knows well
- Tells a brief story arc: problem → solution → possibilities
- Uses arrows (→) or numbered bullets for the key takeaways
- Ends with a broader, more open-ended engagement question
- Hashtags: 5–8, mix of technical and broader audience (e.g. #Cloud #Tech #Innovation)

---

## Persona & Voice

All posts must reflect this author profile:

- **Role**: DevOps Engineer / Solutions Architect
- **Tone**: Confident, practical, and knowledgeable — but never arrogant
- **Style**: Speaks peer-to-peer with other engineers and architects; occasionally bridges to business value for broader audiences
- **Emojis**: Used sparingly and purposefully — never decorative clutter. Typically 1–3 per post.
- **Hashtags**: Always at the end of the post. Never mid-paragraph.
- **Engagement question**: Every post ends with one question to invite comments. Make it specific and thought-provoking.

---

## Platform-Specific Rules

Read the platform guidelines from `references/platforms.md` before writing. Key summary:

| Platform | Length | Format | Tone |
|---|---|---|---|
| **LinkedIn** | 150–300 words | Paragraphs + bullets | Professional, peer-to-peer |
| **Instagram** | 80–150 words | Short punchy lines, line breaks | Inspirational + technical |
| **Twitter/X** | Max 280 chars per tweet | Single tweet or short thread (2–4) | Punchy, direct, opinionated |

For full formatting rules and examples, see `references/platforms.md`.

---

## Output Format

Always use the `message_compose_v1` tool to deliver the variants. This gives the user Copy buttons for easy use.

- `kind`: always `"other"`
- `summary_title`: e.g. `"Post LinkedIn — Amazon S3 Files"`
- `variants`: exactly 2 items, labeled clearly:
  - Label in PT-BR: `"Técnico e Direto"` / `"Storytelling"`
  - Label in EN: `"Technical & Direct"` / `"Storytelling"`

---

## Example Invocations

> "Faz um post pro LinkedIn sobre isso: [URL]"
> "Turn this article into an Instagram post in English: [text]"
> "Quero postar esse anúncio da AWS no LinkedIn e no Twitter, em português"
> "Cria dois posts para o LinkedIn baseado nesse PDF que subi"

---

## Notes

- If the user asks for **multiple platforms at once**, generate a separate pair of variants for each platform in sequence.
- If the source content is thin or lacks technical depth, ask the user for 1–2 extra context points before generating.
- Never fabricate technical details not present in the source. If uncertain about a fact, omit or flag it.