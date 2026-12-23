# Scan to Recommend

Personal PWA: photograph a public bookshelf, get each book scored against your
taste. Not the German exam trainer, which is the separate `german-practice` repo.
See `README.md` for features, environment variables and known limits.

## Commands
Needs Node 22 or newer. Run `npm install` first.

- `npm run dev`: API server and web app. Without an API key it uses sample data.
- `npm test` and `npm run typecheck`: run both before finishing.
- `npm run build`: run after changes to `web/` or the build config.

## Layout
- `web/`: React + Vite front end, German and English
- `server/`: Hono API, catalogue lookup, Claude calls, scoring
- `shared/`: types and genre list used by both sides. When changing these,
  check both `web/` and `server/`.

## Rules
- API keys stay in `.env` on the server. Never send them to the browser.
- Never write photos to disk. Taste profile and finds stay in localStorage.
- Scoring limits belong in code, in `server/scoring/rules.ts`, not in the prompt.
- A book that neither the model nor a catalogue recognises gets no summary and
  no score. Never invent one.
- A catalogue being down must not fail a scan; skip it.
- Real Claude calls cost money. Use sample data (`MOCK=1`) unless asked.

## Agent skills

### Issue tracker

Issues and specs live in this repo's GitHub Issues, via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five default triage labels, used as named. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.
