# Agentic AI Wiki

An English-language, source-linked research encyclopedia about LLM agents, maintained collaboratively with ChatGPT and Codex.

## Local development

```sh
python -m venv .venv
# macOS/Linux: source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
mkdocs serve
mkdocs build --strict
```

## Publishing

In repository Settings → Pages, select **GitHub Actions** as the source. The workflow builds on pull requests and deploys after pushes to main. Run it manually if needed.

Expected site: https://andreas-kaufmann2000.github.io/agentic-ai-wiki/

See `AGENTS.md` for editorial rules. Articles are starter research notes, not an exhaustive or independently peer-reviewed survey.
