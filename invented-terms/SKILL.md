---
name: invented-terms
description: Find invented terms in a project's documentation (coined phrases like "setup fingerprint" or "warm handoff window" that a newcomer would have to learn), define each in plain language, and help the user decide whether to keep it, swap it for a well-known term, drop it for its plain definition, or rename it to something more intuitive. Kept terms go in a shared glossary in the docs; every decision is recorded in a .term-audit.json dotfile in the working directory so later runs only look at terms no human has vetted. Use when the user asks to audit, find, or review invented, coined, made-up, or jargon terms, to build or update a glossary, or asks whether a term is a good name.
---

# Invented Terms

An invented term gives a complex idea a short handle. That can be worth a lot: a
reader who knows "setup fingerprint" can follow a dozen sentences that would
otherwise each repeat a definition. But every invented term is a cost too: each
reader has to learn it, and an unintuitive one keeps tripping people up after they
have. This skill finds a project's invented terms and walks each one through a short
series of questions, so that only terms that earn their cost survive, and those that
survive are defined in one place.

Only a human approves a term. The skill proposes; the user decides.

## Files

**The audit cache: `.term-audit.json`** in the working directory. It records every
term the skill has looked at and what was decided, so a later run skips terms a
human has already settled. It is a dotfile so users can gitignore it, or commit it
to share decisions with a team. Create it on the first run if it is missing.

```json
{
  "version": 1,
  "glossary": "docs/glossary.md",
  "terms": {
    "setup fingerprint": {
      "status": "approved",
      "definition": "A short code naming the exact AI models, model files, and code that were running when a result was produced, so results from different setups can be told apart.",
      "decided": "2026-12-27",
      "note": "No common term says this; 'build ID' misses the models."
    },
    "settled order": {
      "status": "replaced",
      "replacement": "completed order",
      "decided": "2026-12-26"
    }
  }
}
```

Statuses:

- `pending`: found and defined, not yet decided by a human.
- `approved`: a human chose to keep the term as it is. It goes in the glossary.
- `renamed`: a human chose a new name. Record `replacement`; the new name is then
  its own entry, `approved`.
- `replaced`: swapped for a well-known term. Record `replacement`.
- `inlined`: dropped, with its plain definition written where it was used.
- `ignored`: not an invented term after all (a product name, a real-world term the
  skill mistook).

Key entries by the term in lowercase, singular. Never set `approved`, `renamed`,
`replaced`, `inlined`, or `ignored` without the user's say-so for that term.

**The glossary.** One shared file where documentation lives: `docs/glossary.md` if
there is a `docs/` folder, otherwise alongside the main docs. If the project already
has a glossary or a terminology section (in a design doc, a README, or an
instructions file such as `CLAUDE.md`), use that instead and record its path in the
cache's `glossary` field. When unsure where it should go, ask. The glossary holds
only `approved` terms (including the new names from `renamed` ones), alphabetical,
each with its plain definition and, when it helps, one example.

## Steps

### 1. Find candidates

Read the project's documentation: the docs folder, READMEs, design docs, specs,
and instructions files. Skip code unless the user asks; note code identifiers that
match a term, because renaming a term may mean renaming them too.

A term is a candidate when a reader outside the project would not know it, or would
know it with a different meaning. Signs:

- a phrase in bold, italics, or quotes where it is first explained;
- a phrase defined with "X means", "we call this", "an X is", "known as";
- a multi-word noun phrase used repeatedly with a fixed, project-specific meaning;
- an everyday word used in a narrow, special sense (a "receipt" that is a database
  row, a "basket" that is a group of test runs);
- an acronym the project made up.

Leave out well-known technical terms used in their usual sense (API, JSON, queue,
transaction), product and company names, and names of code symbols used only as
code.

Then drop every candidate the cache already settled, unless the user asks for a
re-audit or the term's meaning in the docs has clearly changed since. Keep `pending`
ones: they still need a decision.

### 2. Define each one plainly

For each remaining candidate, write a definition someone outside the project would
understand on first read: plain words, no other invented terms, one or two
sentences. If the docs use the term inconsistently, say so; that's a finding in
itself. Note where it's used and how often.

Save each as `pending` in the cache now, so the work survives if the session ends.

### 3. Walk each term through four questions

Work through these in order and stop at the first that settles it.

1. **Is there a well-known term for this?** Look for a word or phrase a typical
   reader already knows that means the same thing, in everyday language or the
   field's standard vocabulary ("pseudonymous ID", "audit log", "soft delete",
   "idempotency key"). A known term costs the reader nothing to learn. Only suggest
   one that really matches; a near miss that changes the meaning is worse than an
   invented term. If one fits, propose `replaced`.

2. **Is a handle needed at all?** If the plain definition is about five words or
   fewer, the term saves almost nothing: write the definition where the term was
   used. A term used only once or twice also rarely earns its keep. If either
   holds, propose `inlined`.

3. **Is the idea worth a handle?** A term earns its cost when the idea is used often,
   is long to say, and readers need to hold it as one thing. If so, the term should
   stay in some form.

4. **Is this name intuitive?** This is the user's call, not yours. Ask whether the
   name suggests the right meaning to someone who hasn't read the definition. If
   the user says no, offer three or four alternatives that are short, use everyday
   words, and suggest the meaning without the definition, with a line on each.
   Propose `renamed` with their pick, or `approved` if they keep the name.

### 4. Present the decisions

Show the terms together, each with: the term, its plain definition, where it's used,
and your proposal with a one-line reason. Group them: proposed replacements,
proposed inlines, terms to keep, and terms whose names need the user's judgment.
Ask the user to decide each, in whatever way they prefer to answer questions (in
chat, or in a shared document if they have said they like that). Don't decide for
them, and don't mark a term settled because the user answered others.

### 5. Apply what the user decided

- **approved:** add or update the glossary entry. Where the docs use the term for
  the first time, link or point to the glossary if the docs' style allows.
- **renamed** or **replaced:** change every use in the documentation, keeping each
  sentence grammatical, then list code identifiers, file names, or IDs that still
  carry the old name and ask whether to rename those too. Changing code, database
  columns, or public names can break things, so never do it without asking.
- **inlined:** write the plain definition (or a fitting short form of it) where the
  term was used, and remove any definition of the term.
- **ignored:** nothing to change.

Update the cache with each decision and the date. If the project has its own rules
for where terms are defined (for example, a design process where a term lives in the
highest document that uses it), follow them, and keep the glossary pointing to that
definition rather than repeating it.

### 6. Report

Say what changed, what was left `pending`, and which code names still carry an old
term. Mention that `.term-audit.json` can be gitignored or committed.

## Example

> **setup fingerprint** (used 14 times across 4 docs)
>
> *Plain definition:* a short code naming the exact AI models, model files, and code
> that were running when a result was produced, so results from different setups can
> be told apart.
>
> 1. Well-known term? "Build ID" and "version" are close, but both suggest the code
>    only and miss the models and their files. None fits exactly.
> 2. Needed at all? The definition is about 25 words and the term is used often, so
>    yes.
> 3. Worth a handle? Yes: saved results, bug reports, and the benchmark all refer to it.
> 4. Intuitive? Your call. If not: "setup ID", "AI setup version", "pipeline
>    version".
>
> *Proposal:* keep, unless you find the name unclear.
