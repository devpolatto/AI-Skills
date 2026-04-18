---
name: content-topic-extractor
description: >
  Reads content from a URL or local file path and extracts key topics that can become new focused articles.
  After listing the topics, asks the user which one they want to expand into a full article — then writes
  the article as a new Markdown file. Optionally chains into the devops-social-post-generator skill to
  create LinkedIn/Instagram/Twitter posts from the newly created article.
  Use this skill whenever the user wants to: extract topics from an article or document, repurpose existing
  content into smaller focused posts, generate new articles from a source, or build a content pipeline from
  a blog post, README, or technical doc. Also trigger when the user says things like "extraia tópicos",
  "quero criar artigos a partir disso", "aproveitar esse conteúdo", "gerar mais artigos", or provides a
  file path or URL and asks what topics could be explored further.
---

# Content Topic Extractor & Article Generator

Reads a source (URL or local file), extracts high-value topics, and turns the chosen topic into a new
focused Markdown article. Optionally generates social media posts from the new article.

---

## Step 1 — Ingest the Source Content

Determine the input type and read accordingly:

| Input type | Action |
|---|---|
| **URL** | Use `web_fetch` to retrieve the full page content. |
| **Local file path** (absolute or relative) | Use `Read` (Claude Code file tool) to read the file. Support `.md`, `.txt`, `.html`, `.pdf`. For PDFs, use `bash` with `pdftotext` if available, or read raw. |
| **Pasted text** | Use the text directly. |

After reading, extract the raw content and move to Step 2. Do not summarize yet.

---

## Step 2 — Extract and Present Topics

Analyze the content and identify **5–10 topics** that have potential to become standalone, focused articles.

For each topic, present:
- **Title**: A clear, direct article title
- **Why it's valuable**: One sentence explaining the angle and target audience
- **Suggested format**: e.g., "Tutorial passo a passo", "Comparativo X vs Y", "Guia de referência", "Post conceitual"

### Topic Quality Criteria

A good topic candidate:
- Covers a specific concept, tool, or technique mentioned in the source
- Can stand alone without requiring the full original article as context
- Has a clear practical audience (engineers, architects, compliance teams, etc.)
- Is narrow enough to be covered well in 500–1500 words

Present the topics in a numbered list and then ask:

> "Qual desses tópicos você quer transformar em um novo artigo? Pode escolher mais de um."

Wait for the user's response before proceeding.

---

## Step 3 — Generate the Article

Once the user selects a topic, create a full Markdown article following these rules:

### Article Structure

```markdown
# [Article Title]

> [One-line summary / tagline]

## Introdução
[2–3 paragraphs setting up the problem or context. No fluff.]

## [Main Section 1]
[Technical content. Use code blocks for commands/configs.]

## [Main Section 2]
...

## Conclusão
[Key takeaways in 2–3 sentences. What should the reader do next?]

## Referências
[Link back to the original source + any relevant docs]
```

### Writing Rules

- **Tone**: Technical, peer-to-peer, same persona as the source blog (DevOps/DevSecOps engineer)
- **Language**: Match the language of the original source (PT-BR or EN). If unclear, ask.
- **Length**: 600–1400 words depending on topic complexity
- **Code blocks**: Always use fenced code blocks with language identifiers (` ```bash `, ` ```yaml `, etc.)
- **No hallucination**: Only include technical details supported by the source content. If something needs elaboration beyond what the source provides, flag it with `<!-- TODO: expand this section -->`
- **Filename**: Use kebab-case based on the title. Examples:
  - `auditbeat-vs-filebeat-quando-usar.md`
  - `rbac-elasticsearch-pci-dss.md`
  - `elastic-siem-ilm-policy-guide.md`

### File Output (Claude Code)

Write the article to a new file using the `Write` tool. Default output directory:

- If the source was a local file: same directory as the source file
- If the source was a URL: current working directory (`./`)
- Always confirm the output path with the user before writing if unsure

After writing, report:
```
✅ Artigo criado: <filename>
📁 Caminho: <full path>
📝 ~<word count> palavras
```

---

## Step 4 — Offer Social Post Generation (Optional)

After the article is created, always ask:

> "Quer que eu crie um post para o LinkedIn (ou outra plataforma) baseado nesse novo artigo?"

If the user says **yes**:

1. Read `/mnt/skills/user/social-post-generator/SKILL.md` (or the equivalent path in the Claude Code skills directory — check common locations: `~/.claude/skills/`, `.claude/skills/`, `/mnt/skills/user/`)
2. Follow its instructions using the newly created article as the source content
3. Ask for platform and language if not specified

If the `social-post-generator` skill file is not found, fall back to:
- Generate 2 LinkedIn post variants inline following the persona and format described in `references/social-post-fallback.md`

---

## Step 5 — Offer Additional Topics

After completing the article (and optionally the social post), ask:

> "Quer criar artigos sobre mais algum dos tópicos que identifiquei? Ou posso extrair mais tópicos do mesmo conteúdo."

This keeps the content pipeline flowing.

---

## Multi-Topic Mode

If the user selects **more than one topic** in Step 2, process them sequentially:
- Generate article 1 → offer social post → ask to continue to topic 2
- Do not generate all articles at once without confirmation between each

---

## Error Handling

| Situation | Action |
|---|---|
| URL returns 403/404 or is unreachable | Tell the user and ask for a local copy or pasted text |
| Local file not found | Show the attempted path, ask the user to confirm the correct path |
| File is binary/unreadable | Explain the limitation, ask for a text export |
| Source content is too thin (<300 words) | Warn the user, ask for 2–3 extra context points before extracting topics |
| Topic is too broad | Suggest splitting into 2–3 narrower subtopics before writing |

---

## Example Invocations

> `"Lê esse artigo e me diz quais tópicos posso explorar: https://myblog.com/elastic-siem"`
> `"Extrai tópicos de /home/angelo/blog/pci-dss-guide.md"`
> `"Quero criar artigos menores a partir desse README"`
> `"Pega esse conteúdo e gera um artigo sobre RBAC no Elasticsearch"`
> `"Lê o arquivo ./docs/security-guide.md e cria um artigo sobre ILM"`

---

## Notes

- Always preserve the author's voice and technical depth from the source
- Never invent technical steps, commands, or configurations not present in the source
- When writing to disk in Claude Code, always use the `Write` file tool — never `bash echo` or redirection for Markdown files larger than a few lines
- If invoked from Claude.ai (no file write access), output the article as a Markdown code block instead and suggest the user copy it manually
