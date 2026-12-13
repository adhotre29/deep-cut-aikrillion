# Deep Cut

Needs Node 20.6+. No `npm install`.

1. Keep `server.js` and `index.html` in one folder.
2. Add a `.env` file there (do not commit it):

       GROQ_API_KEY=your_key_here

3. Run `node --env-file=.env server.js` and open http://localhost:3000

## How scoring works
- Groq judges validity and estimates rarity. Points: 10, 15, 30, 60, 85 or 100. Low-confidence answers are capped at 60.
- `data.json` stores prompts, judgements and anonymous answer counts.
- Once 140 prompts exist, rounds reuse them. A prompt with 30+ accepted answers blends real shares into the AI estimate (the weight of real data grows with more answers).

## Before putting it online
- Run it as one long-lived Node process. Rounds are kept in memory.
- Add per-visitor rate limiting, and move `data.json` to a database. Repeat plays by one person currently count toward answer stats.
