# Deep Cut

Needs Node 20.6+. No `npm install`.

1. Keep `server.js` and `index.html` in one folder.
2. Add a `.env` file there (do not commit it):

       GROQ_API_KEY=your_key_here

   Optional overrides:

       GROQ_MODEL=openai/gpt-oss-120b        # judge, validator and summary model
       GROQ_SPELL_MODEL=openai/gpt-oss-20b   # typo fixer
       PORT=3000

3. Run `node --env-file=.env server.js` and open http://localhost:3000

## How scoring works
- Groq judges validity and estimates rarity. Points: 10, 15, 30, 60, 85 or 100. Low-confidence answers are capped at 60.
- `data.json` stores prompts, judgements and anonymous answer counts.
- Once 140 prompts exist, rounds reuse them. A prompt with 30+ accepted answers blends real shares into the AI estimate (the weight of real data grows with more answers).

## How prompts are generated and selected
- Prompts are written by Groq in batches, then **independently validated** by a second Groq call before they are saved. A prompt is accepted only if it has clear membership criteria, a large answer pool (at least 30 distinct legitimate answers, ideally 50+, which rejects narrow prompts like *"Name a planet with rings"*), and every entry in its `common` calibration list is genuinely valid for it. Prompts that fail are discarded and replaced; the whole batch is never regenerated just to fix one prompt.
- Accepted prompts are tagged `v: 2` in `data.json`. Older prompts without that tag are kept on disk (so historical stats and judgements are preserved) but are **never selected** for new rounds.
- **Fuzzy deduplication** runs on load and at generation time so near-identical prompts cannot both be served. Matching is exact-text, order-insensitive over content words, or Jaccard overlap ≥ 0.5 after a light stemmer is applied — so *"Name a fruit with a peel"*, *"Name a type of fruit that can be peeled"* and *"Name a fruit that has peels"* all collapse to the same prompt. If your `data.json` already contains exact-text duplicates, they are removed automatically on first boot (a `Dedup: removed N …` line is logged).
- Once the bank holds 140 **distinct** `v: 2` prompts, rounds reuse them **least-recently-used first**: the seven prompts whose `servedAt` round number is oldest are picked (with a random tiebreak), then stamped with the current round number. This guarantees a full cycle through the entire bank before any prompt repeats (~20 rounds of fresh prompts), instead of the pure random sampling of earlier versions.

## How the final summary works
- After all seven prompts are completed, `POST /api/summary` asks Groq for a one- or two-sentence closing observation about how the player played — their risk appetite, how they adapted, whether they leaned on safe answers, and so on. It deliberately does **not** narrate the tier list ("opened with Rare, dipped to Schooler…") and refuses to restate the score.
- The summary is generated **once per round** and cached on the in-memory round object. Reopening the dive report never triggers another Groq call, and concurrent requests share a single in-flight promise.
- The report renders immediately with the heading *"DIVE ANALYSIS"* and a placeholder; the summary is filled in when the call returns. If the call fails, the section is quietly removed and nothing else is affected.
- The summary uses a small output-token budget (500) and runs only after the round is over, so it can never affect the 25-second per-prompt timer.

## Before putting it online
- Run it as one long-lived Node process. Rounds are kept in memory; the summary cache lives on those round objects and therefore disappears when the process restarts.
- Add per-visitor rate limiting, and move `data.json` to a database. Repeat plays by one person currently count toward answer stats.
- Prompt generation is now two Groq calls (write + validate) per batch, and each completed round adds a third (summary). Budget for that accordingly.