# Contributing

## Branches

- `AJ` is Atharva's branch, `SG` is SG's branch. Commit and push to your own branch only.
- `main` receives work through pull requests. Do not push to it directly.

## Workflow

1. `git checkout <your-branch>` and `git pull origin main` to start from current code.
2. Make a focused change and commit with a clear message.
3. `git push origin <your-branch>` and open a pull request into `main`.
4. The other person reviews and merges.

If you both touch the same file, say so in chat first; `main.py` is very large, so prefer adding code in new modules.

## Rules for the code

Read [AGENTS.md](AGENTS.md). The short version: no Qt widgets from `actions/` or `plugins/`, plugins return short strings and never raise, model calls go through `core.gemini`, and only use libraries already in `requirements.txt`.

## Secrets

Never commit API keys, `config/api_keys.json`, tokens, or machine-specific config such as `.mcp.json`.
