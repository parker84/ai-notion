# Architecture sketch

Early and non-binding. The point is to show the filing pipeline is buildable and
where the hard parts are.

## Pipeline

```
capture ──> ASR ──> extract ──> route ──> merge ──> propose ──> digest
                                  │
                                  └──> contradiction check
```

**Capture.** Native client records locally, uploads audio to object storage.
Must work offline and queue — this path can never fail or feel slow, or the
retention problem gets worse.

**ASR.** Audio → transcript. No diarization needed (single speaker). Cheap and
solved; use a hosted API to start.

**Extract.** Transcript → `Atom[]`. A structured-output call that pulls discrete
ideas out of rambling speech, each tagged with a type (claim / decision /
question / fact / todo) and a topic guess. One utterance typically yields 3–15
atoms.

**Route.** For each atom, find candidate docs it belongs to. Embedding search
over doc summaries and existing atoms, then a model call to pick targets and
decide *create new doc vs. update existing*. This is the step most likely to feel
wrong to users, and the one to invest the most in.

**Merge.** Per affected doc: given the current doc, its pinned regions, and the
incoming atoms, regenerate the doc. Output a diff, not a replacement. Pinned
regions pass through untouched. Only touched docs regenerate — this keeps cost
proportional to new input, not corpus size.

**Contradiction check.** New atoms vs. existing atoms on the same topic. Look for
direct negation, changed decisions, and incompatible numbers. Emit a conflict
record with both sides and their timestamps rather than resolving it — the user
resolves, or explicitly marks it as "changed my mind," which becomes a first-class
event in the doc's history.

**Propose / digest.** Batch the diffs into a reviewable digest. Bulk-accept is
the default action; the diff is there for when something looks off.

## Data model

```
utterances   id, created_at, audio_url, transcript          -- append-only, sacred
atoms        id, utterance_id, type, text, embedding
docs         id, title, topic, parent_id, body_md, updated_at
doc_atoms    doc_id, atom_id                                -- provenance
pins         doc_id, anchor, text                           -- human-owned regions
conflicts    id, atom_a, atom_b, status
proposals    id, doc_id, diff, status
```

Postgres + pgvector is plenty at personal-corpus scale. Docs stored as markdown
with inline atom-id annotations so provenance survives regeneration.

The important property: **drop every table except `utterances` and the whole
system rebuilds.** That's what makes docs safe to treat as disposable.

## Hard parts, ranked

1. **Route quality.** Wrong doc = broken trust, immediately and viscerally.
2. **Merge without destruction.** Regenerating a doc must not quietly drop
   content the user cared about. Pins help; they aren't sufficient.
3. **Capture latency.** Must feel like a voice memo, not like an app.
4. **Incremental cost.** Naive full-corpus re-synthesis doesn't survive month 3.

## Stack (placeholder)

- Clients: Swift (iOS + macOS) for capture; Next.js for the web reader
- Backend: TypeScript, Postgres + pgvector, queue for the filing pipeline
- Models: hosted ASR; Claude for extract / route / merge / contradiction passes
