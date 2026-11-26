# shiny_project

## PROJECT SUMMARY
- 2026-11-12: Started chatlas exploration (`chatlas/` dir). Toy app `chatlas/110_chatlas_simple.py` uses `ChatOpenRouter` with free model `particle-ai/particle-1:free` (chat + tool calling verified working). Chose particle-1 because google/gemma free pools returned upstream 429s.
- 2026-11-16: Switched `simple_querychat/app.py` from `anthropic/claude-sonnet-4-5` to `client=ChatOpenRouter(model="particle-ai/particle-1:free")`. Verified: OpenCode free models are blocked for external clients (HTTP 403, docs + live probe), particle-1:free supports tools, tool-call smoke test passed, `shiny run` served HTTP 200. Committed 8ed4, pushed.
- Environment: project `.venv` (uv, Python 3.14.3), `chatlas==0.23.0`. API key: `OPENROUTER_API_KEY` in `~/dotfiles/.zshrc_secret`. Positron interpreter: `.venv/bin/python`.
- 2026-11-25: New `tidytuesday_2026-11-24/app.py` — simple Shiny (1.9.0) + pandas 3.1.1 + matplotlib app on TidyTuesday week 47 "Filming Locations" (CSVs cached in `data/`, gitignored globally via `*.csv`; app falls back to GitHub raw URLs). `python app.py` needs explicit `app.run()` under `__main__`; verified HTTP 200 on :8000. Installed shiny/pandas/matplotlib into `chatlas/.venv` (the `python` on PATH).

## NEXT STEPS
- Experiment with more chatlas features: streaming, structured data, multi-turn.

## TODO
- [ ] Retry `google/gemma-4-31b-it:free` when the shared free pool isn't rate-limited.

## GOAL
- Learn chatlas (Posit's Python LLM chat library) using free OpenRouter models.
