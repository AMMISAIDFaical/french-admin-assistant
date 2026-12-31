# french-admin-assistant

Foreign students in France who want to become micro-entrepreneurs waste hours in Facebook
groups, YouTube videos and generic chatbots. This app gives them their personal steps,
documents and official links, from official sources only, and says "I don't know" when the
sources don't cover their case. It runs on a self-hosted model.

> **Status:** week 1 of 8. The project is set up; there is no usable app yet.
> When it is ready, it will give general information from official sources, not legal advice.

## Who it is for

Foreign students in France, mostly from North Africa (Algeria, Tunisia, Morocco), who want to
change status to micro-entrepreneur. The first version covers this one procedure, with national
rules and the Île-de-France prefectures first, in French and English.

## How it will work

- A rules engine in plain Python, fed by hand-checked data, decides the steps.
- The self-hosted model only understands the user and phrases answers. It never decides a fact.
- Every fact carries an official link and the date it was checked.
- Nothing about the user is stored on the server.

## 8-week plan

| Week | Topic | Work |
|---|---|---|
| 1 | Setup | Problem, Python, repository, CI |
| 2 | Talking to models | Prompt experiments, model input/output contract, list of failure cases |
| 3 | Local models | Compare small models in Ollama and pick one |
| 4 | Core logic | Rules engine, procedure data, model wrapper with validation and retries |
| 5 | RAG | Search over official pages, cited answers or "I don't know" |
| 6 | Web framework | FastAPI website, French and English |
| 7 | DevOps | Docker (model outside the image), CI build, responsible-AI notes |
| 8 | Ship | Compare with a cloud model, self-assessment, publish |

## Development

Requires [uv](https://docs.astral.sh/uv/), which installs Python 3.12 if needed.

```sh
uv sync
uv run ruff check .
uv run ruff format --check .
uv run pytest
```

## License

[MIT](LICENSE)
