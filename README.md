# claude-notebooks

Hands-on Jupyter notebooks for building with the Claude API: prompting, tool use, RAG and agents.

Each folder holds the notebooks from one Anthropic Academy course, one topic per notebook, with short explanations and runnable code.

## Courses

| Folder | Course | Status |
|--------|--------|--------|
| [`building-with-claude-api`](./building-with-claude-api) | Building with the Claude API | In progress |
| *coming soon* | Next Claude certification | Planned |

## Setup

Requires Python 3.10+ and an [Anthropic API key](https://platform.claude.com).

```bash
git clone https://github.com/<your-username>/claude-notebooks.git
cd claude-notebooks
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
echo "ANTHROPIC_API_KEY=your-key-here" > .env
```

Open any notebook in VS Code or Jupyter and select the `.venv` kernel.
