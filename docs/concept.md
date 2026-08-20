# Concept

## 1. The problem

Note-taking tools are *capture-cheap, structure-expensive*. Notion, Obsidian, and
Roam all make it trivial to type a sentence and nearly impossible to keep a
corpus coherent. The tax shows up in three places:

1. **Filing at capture time.** Before you can write, you must choose a page. That
   decision is small but constant, and it's the reason ideas end up in Slack DMs
   to yourself, Apple Notes, and voice memos you never replay.
2. **No maintenance.** Docs are written once and rot. Nothing reconciles the
   thing you believed in March with what you believe in August.
3. **Duplication.** The same idea gets written five times in five places, because
   finding the existing version is harder than starting fresh.

AI features bolted onto these tools ("summarize this page", "improve writing")
address none of this. They speed up authoring inside a page. The problem is
*across* pages.

## 2. The thesis

> **The unit of value is the reconciliation loop, not the transcription.**

Transcription is solved and free. "Make this text prettier" is solved and free.
The hard, valuable, unsolved thing is: *when I talk about the same idea for the
fifth time over three weeks, does the system create a fifth doc — or does it
update the one canonical doc, preserve how my thinking evolved, and tell me where
I've contradicted myself?*

That merge behaviour is the product. Everything else is table stakes.

## 3. The inversion

| | Notion | ai-notion |
|---|---|---|
| Unit of truth | The page | The utterance log |
| Who owns structure | You | The AI |
| Capture | Type into a chosen page | Talk, unstructured, no destination |
| Docs are | Authored | Derived, regenerable |
| Maintenance | Manual, therefore never | Continuous |

This is why it can't be retrofitted. Notion's schema makes the page the
source of truth and the human its owner. Here the append-only log is the source
of truth and pages are a *view* over it. You cannot ship that as a feature on top
of a page-first data model.

## 4. Primitives

**Utterance** — one voice capture. Immutable, timestamped, append-only. Audio +
transcript. This is the only real data in the system; everything else is derived
and can be rebuilt from scratch.

**Atom** — a single extracted idea, claim, decision, question, or fact, pulled
out of an utterance. Small and individually addressable. Carries a pointer back
to its utterance and timestamp.

**Doc** — a living synthesized markdown surface over a set of atoms. Has a
topic, a title, and a place in an emergent tree. **Regenerable**: throw it away
and the system rebuilds it from the atoms.

**Pin** — a human edit that is sticky. Since docs are AI-derived, the user needs
a way to say "this paragraph is mine, don't touch it." Without pins, the system
feels like it's fighting you.

**Link** — an emergent relation between docs. Never hand-drawn.

## 5. The daily loop

1. **Talk.** Phone, walking, driving, between meetings. 30 seconds to 5 minutes.
   One tap. No UI to think about, no destination to choose.
2. **It files.** The system extracts atoms, finds which existing docs they touch,
   proposes updates, maybe creates a new doc, and flags contradictions.
3. **You get a digest.** *"3 docs updated, 1 new doc (Pricing experiments), 1
   contradiction: on Aug 3 you said X, today you said the opposite."*
4. **You skim and approve.** Diffs, not silent rewrites.

Step 3 is where the delight lives. Contradiction detection is a genuinely novel
capability — no note tool tells you that you're arguing with your past self — and
it's only possible because the system holds the whole corpus, not one page.

## 6. Trust mechanics

If the AI owns your docs, trust is the entire product risk. Four non-negotiables:

- **Provenance everywhere.** Every sentence in a derived doc traces to an
  utterance. Tap it, hear yourself say it. No unattributable claims.
- **Diffs, never silent rewrites.** The AI proposes; you can accept in bulk, but
  you can always see what changed and why.
- **Append-only log.** Utterances are never edited or deleted. Docs are cheap and
  disposable; the log is sacred.
- **Pins.** Human edits win. Always.

## 7. Why now

- Long-context models are cheap enough to re-synthesize an entire personal corpus
  on every capture, which is what continuous maintenance requires.
- Streaming ASR is good enough on-device to make capture feel instant and work
  offline.
- ChatGPT voice mode has trained a large population to talk to computers without
  feeling silly. That behavioural unlock did not exist two years ago.

## 8. V1 scope

Ruthlessly small. The only question v1 needs to answer is *"do I talk to it most
days, and is the resulting wiki good?"*

**In:**
- iOS + macOS quick capture — one tap, hold to talk, works offline
- Transcription
- Filing pass on capture: extract → route → merge → propose
- Contradiction flagging
- Web view of the derived doc tree, read-mostly
- Pin-a-paragraph
- Daily digest

**Out (deliberately):**
- Any collaboration, sharing, or permissions
- Real-time / multiplayer editing
- Databases, tables, kanban — all the Notion surface area that isn't docs
- Rich mobile editing
- Integrations (calendar, email, Slack)
- Typing as a first-class input (allowed, but not designed for)

## 9. Success metrics

- **Capture days per week.** The leading indicator and the whole ballgame. If
  this isn't 4+, nothing downstream matters.
- **Approval rate on proposed diffs.** Proxy for whether the merge is any good.
  Below ~80% and users will start distrusting the filing.
- **Docs opened per week.** Does anyone actually read the output, or is capture
  the only value? (See open question below.)
- **Corpus coherence over time.** Doc count should grow *sub-linearly* with
  utterance count. If it grows 1:1, the merge isn't working and we've built a
  transcription app.

## 10. Open questions & risks

**Retention is the #1 risk.** Does anyone talk to their computer daily,
unprompted, without a meeting forcing it? Every voice-notes product has died
here. Mitigation: make capture genuinely zero-friction, and make the digest a
reason to come back.

**Cold start.** Worthless at 3 utterances, magical at 300. What carries someone
through weeks 1–2 before the corpus is dense enough to merge interestingly?
Possible answer: import existing notes / Notion export as a seed.

**Does anyone read the docs?** Plausible that the real output is *querying* the
corpus ("what did I decide about pricing?") rather than browsing a wiki. If so,
the doc tree is a trust artifact more than a destination — which changes v1's
shape substantially. Worth testing early.

**Control anxiety.** "AI owns my structure" may read as loss of control rather
than relief, especially for the Obsidian/power-user crowd. The pin mechanism and
provenance are the answer, but this needs real user testing, not reasoning.

**Cost.** Continuous re-synthesis over a growing corpus scales badly if done
naively. Needs to be incremental — only regenerate touched docs.

**Contradiction sensitivity.** Too aggressive and it's a nag that flags every
change of mind. Too passive and the marquee feature never fires. Needs tuning
against real corpora.
