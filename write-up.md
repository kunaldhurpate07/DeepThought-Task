# Write-up: The Daily Reflection Tree
*Design rationale — DeepThought Fellowship Assignment*

---

## Why these questions

The hardest part of this assignment is the constraint that sounds obvious but isn't: **no free text**. Every question must have options that genuinely capture the spectrum — not options that feel right but secretly all point the same way. That's the work.

I spent the first hour not writing questions. I spent it reading Rotter's original 1966 monograph (the locus of control concept predates the famous 1954 paper), re-reading Dweck's central studies on entity vs. incremental theory, and tracking down Maslow's 1969 *Journal of Transpersonal Psychology* paper on self-transcendence. I did this not because I expected to cite them, but because the quality of a question is directly upstream of the depth of your understanding.

**Axis 1 — Locus (Victim vs. Victor)**

Rotter's key insight, often missed in pop-psychology versions, is that locus of control is *not* a binary and it's *not* stable. It's a learned expectancy that can shift with evidence. This means that asking "do you have an internal or external locus?" is useless — people will claim internal regardless. The diagnostic question is behavioral: *what did you do when things went wrong?*

So rather than asking "do you feel in control?", I ask what the person's *first move* was. "I looked for what I could still control" vs. "I waited" is behaviorally distinguishable. People can be honest about what they actually did. The second key question — "think of a moment where you had a choice you might not have noticed" — is more important. This is the Dweckian move: growth mindset isn't about feeling powerful, it's about *retrospective revision*. Can you see the choice now, even if you couldn't see it then? That's the skill developing.

**Axis 2 — Orientation (Contribution vs. Entitlement)**

Campbell et al.'s work on psychological entitlement is uncomfortable because entitlement is nearly invisible to the person experiencing it. It registers as *fairness consciousness*, not selfishness. "They got more than they deserved" sounds righteous, not entitled.

The trap in designing for this axis is creating questions that shame people into the "contribution" answer. I tried to design for honesty instead. The "keeping score" question works because it's specific and behavioral — *did you track who got credit?* — not evaluative. Most people will admit to this if you ask it non-judgmentally. The follow-up question about whether you needed the effort to be seen is the real question. "Wanted acknowledgment" is not the same as entitlement — wanting recognition is human. The distinction is whether that wanting shapes *whether* you give.

**Axis 3 — Radius (Self-Centric vs. Altrocentric)**

Maslow's self-transcendence is underappreciated because it was published two years before he died and didn't make it into the famous hierarchy diagram. His claim was that the healthiest people aren't merely self-actualized — they're *other-oriented*. Batson's perspective-taking research (2011) operationalizes this: it's not sympathy (feeling for someone) but genuine cognitive modeling of another's experience.

The "who was in the room in your mind" question surfaces this without naming it. Someone who answers "just me" isn't bad — they're just narrow-framed. The tree follows up: was anyone else on your mind at all? This gives even self-focused respondents a path to nuance. The meaning question (is there a through-line to something larger?) is explicitly Maslovian — it targets whether the person can situate their work inside a story larger than their own career.

---

## How I designed the branching

**The macro-structure** is fixed: Axis 1 → Axis 2 → Axis 3. The axes flow because they're naturally connected. Someone who recognizes their agency (Axis 1) is better positioned to look at contribution (Axis 2), because agency-awareness reduces defensive posture. And someone who's looked at their contribution pattern is better positioned to look outward (Axis 3), because the shift from "what did I earn?" to "who did I serve?" is natural from a contribution frame.

**The micro-structure** within each axis uses a two-stage design:

1. A *triage question* that routes into a "high" or "low" track on the axis signal
2. A *nuancing question* that complicates the signal before the reflection

This is the key architectural decision. I didn't want a simple "you're internal, here's your reflection / you're external, here's yours" binary. Real people are messier. Someone who had a bad day (external triage) might still have made a deliberate choice somewhere. The nuancing question gives them that path. Someone who had a good day (internal triage) might still have been reactive in their actual decision-making. The nuancing question surfaces this too.

**The reflection language** was the hardest part. The brief says: "A wise colleague — not a therapist, not a manager, not a motivational poster." I drafted and discarded about 8 reflection texts because they were too warm (therapist), too evaluative (manager), or too punchy (poster). The thing I kept coming back to: the reflection should *name what happened* and then open a question, not close one. "You found agency in retrospect — that's not failure, that's how the skill develops" names, explains, and leaves the person with something to do with it. It doesn't grade them.

**Trade-offs I made:**

- I chose a weather metaphor as the opening question because it's low-stakes and concrete, but it comes at a cost: "clear skies" and "stormy" are a little too obviously positive/negative. In a real product I'd test whether people anchor on the valence of the weather word rather than the actual texture of their day.
- The Axis 2 entitlement branch has a "not my job" option that leads to the harder reflection. I debated softening this, but the assignment says no moralizing — and I think the text earns it by asking a question at the end rather than pronouncing judgment.
- The summary is signal-weighted (dominant pole wins), not path-traced. This means two people who took very different routes to the same dominant signal get the same summary text. A more sophisticated version would have path-specific summary interpolations — 6–8 possible texts per axis based on which nodes were hit. I'd build this with more time.

---

## What the psychology sources gave me (that Wikipedia didn't)

**From Rotter (1966):** The understanding that locus of control is about *generalized expectancy* — a belief about the cause-effect relationship between action and outcome — not about self-confidence. This is why the questions focus on behavioral moves ("what did you do") rather than self-assessment ("do you feel in control?").

**From Dweck (2006):** The retrospective access to growth. The question "was there a small choice you had that you might not have noticed at the time?" is directly from the growth mindset research — Dweck's subjects with growth mindsets were distinguished not by having more control, but by believing that their *understanding of what happened* was revisable.

**From Campbell et al. (2004):** The invisibility of entitlement. Designing the entitlement questions without shame required understanding this — entitled people don't feel entitled, they feel *correct*. So the "keeping score" question works because it's neutral about whether the score was accurate.

**From Maslow (1969):** The hierarchy above self-actualization. The "through-line to something larger" question is specifically targeting what Maslow called *self-transcendence* — not purpose in a vague sense, but orientation toward something beyond one's own biography.

---

## What I'd improve with more time

1. **Path-specific summary texts.** The current summary picks one of two texts per axis based on dominant signal. A better version would interpolate the *specific nodes hit* — "you said your first move was to look for what you could control, and then you said the choice was driven by strategy — that's a consistent internal story."

2. **Longitudinal state.** The real power of a reflection tool is the accumulation across days. A tree that remembered last week's signal pattern and asked "you've ended the last three sessions on an external signal — let's pay attention to that" would be significantly more valuable.

3. **Better option design for edge cases.** A few options feel like they might not distinguish enough in practice — particularly options B and C on some questions. User testing with real employees would surface this quickly.

4. **Axis 2 → Axis 3 bridge question.** The current Axis 2 reflection flows directly to the bridge. I'd add one more question between contribution/entitlement and radius — something that explicitly connects the two axes: "You gave today [or tracked today] — when you gave/tracked, who were you thinking about?" This would make the axis progression feel more earned.

---

*Total nodes: 46 | Question nodes: 13 | Decision nodes: 11 | Reflection nodes: 8 | Bridge nodes: 2 | Summary: 1 | Start: 1 | End: 1*
