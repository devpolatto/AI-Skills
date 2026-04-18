# Social Post Fallback — LinkedIn Variants

Use this reference only when the `social-post-generator` skill file cannot be found.

## Persona

- **Role**: DevOps Engineer / Solutions Architect (Angelo Polatto)
- **Tone**: Confident, peer-to-peer, practical. Never arrogant.
- **Emojis**: 1–3 max. Purposeful only.
- **Hashtags**: Always at end. Never mid-paragraph.
- **Closing**: Always end with an engagement question.

---

## Variant 1 — Técnico e Direto

**Structure:**
1. Bold hook sentence (announcement or bold claim)
2. 3–5 bullet points with `✅` or `→` listing practical takeaways or steps
3. 1 sentence on business/security value
4. Engagement question for engineers/architects
5. 5–7 technical hashtags

**Length:** 150–250 words

**Example hashtags for DevSecOps content:**
`#Elasticsearch #ElasticSIEM #DevSecOps #PCIDSS #Kubernetes #CloudSecurity #SRE`

---

## Variant 2 — Storytelling / Engajamento

**Structure:**
1. Open with the pain point or "before" state the audience knows
2. Short narrative arc: problema → descoberta → solução
3. 3–4 key takeaways with `→` arrows
4. Broader engagement question (can include non-engineers)
5. 5–8 mixed hashtags (technical + broader)

**Length:** 180–280 words

**Example hashtags for broader reach:**
`#Segurança #Compliance #DevOps #Cloud #ElasticStack #Monitoramento #Tech`

---

## Platform Rules Summary

| Platform | Max Length | Format |
|---|---|---|
| LinkedIn | 300 words | Paragraphs + bullets |
| Instagram | 150 words | Short lines, line breaks |
| Twitter/X | 280 chars/tweet | Thread of 2–4 tweets |

---

## Output

Present both variants using the `message_compose_v1` tool with `kind: "other"`.
Labels: `"Técnico e Direto"` and `"Storytelling"`.
