# The Daily Reflection Tree
*DT Fellowship Assignment — Submission*

---

## Repository structure

```
/tree/
  reflection-tree.json     ← Part A: complete tree data (46 nodes)
/agent/
  index.html               ← Part B: standalone web agent (no server needed)
/transcripts/
  persona-1-arjun-external.md   ← External/entitlement/self-centric path
  persona-2-priya-internal.md   ← Internal/contribution/altrocentric path
write-up.md                ← Design rationale (< 2 pages)
README.md                  ← This file
```

---

## Reading the tree (Part A)

Open `tree/reflection-tree.json`. Each node has:

| Field | Purpose |
|-------|---------|
| `id` | Unique node identifier |
| `type` | `start`, `question`, `decision`, `reflection`, `bridge`, `summary`, `end` |
| `text` | What the employee sees (supports `{placeholder}` interpolation) |
| `options` | Array of `{label, value}` pairs — only on question nodes |
| `routes` | Decision routing rules — only on decision nodes |
| `next` | Default next node after this one |
| `signal` | Tally recorded to state: `axis1:internal`, `axis2:contribution`, etc. |
| `summaryTemplates` | Only on the SUMMARY node — template texts keyed by axis + dominant pole |

**To trace a path manually:**
1. Start at `START`
2. At `question` nodes, pick an option
3. Follow `next` to the next node
4. At `decision` nodes, match the `routes` conditions against `state.answers` to find the `goto`
5. `reflection`, `bridge`, `start`, `end` nodes auto-advance via `next`
6. `signal` on any node → increment `state.signals[axis][pole]`
7. At `SUMMARY`, call `getDominant(axis)` for each axis to select the right summary template

---

## Running the agent (Part B)

1. Open `agent/index.html` in any modern browser — no server, no dependencies, no API keys
2. The tree data is embedded in the HTML for portability (in production it would load from the JSON)
3. Complete the session (10–14 questions depending on path taken)
4. The summary reflects the dominant signal on each axis

**No LLM is called at runtime.** The agent is fully deterministic: same answers → same path → same reflection. Every time.

---

## Tree statistics

| Metric | Count |
|--------|-------|
| Total nodes | 46 |
| Question nodes | 13 |
| Decision nodes | 11 |
| Reflection nodes | 8 |
| Bridge nodes | 2 |
| Summary | 1 |
| Start | 1 |
| End | 1 |
| Axes covered | 3 (Locus, Orientation, Radius) |
| Min questions per session | 10 |
| Max questions per session | 14 |
| Distinct leaf paths | 16 |

---

## Design principles

1. **No moralizing.** Every reflection names what happened and opens a question — it doesn't grade the employee. The "external locus" reflection doesn't say "you have an external locus." It says "take a moment with that."

2. **Fixed options that earn their place.** Every option had to represent a genuinely distinct behavioral reality, not just a sentiment. Options were tested by asking: "Could a real person, on a real day, honestly pick this?"

3. **The axes build.** The bridge questions aren't filler — they signal a shift in frame. Axis 1 is about *how* you moved. Axis 2 is about *what direction*. Axis 3 is about *who*. Each axis opens a wider lens.

4. **Interpolation over generation.** Reflection texts use `{A1_OPEN.answer}` placeholders to echo the employee's own words back to them. This creates the feeling of a personalized conversation without any AI at runtime.
