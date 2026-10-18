# Llm Replay Proxy

![Llm Replay Proxy cover](assets/readme-cover.svg)

Record and replay OpenAI-compatible API calls for deterministic local tests.

`Python`

## Start here

```bash
git clone https://github.com/mertefekurt/llm-replay-proxy.git
cd llm-replay-proxy
python -m pip install -e ".[dev]"
llm-replay examples/request.json
```

## Project map

```text
.github/        CI workflow
examples/       sample inputs
src/            package source
tests/          test coverage
.gitignore      project file
```

## Repository

[Open the source on GitHub →](https://github.com/mertefekurt/llm-replay-proxy)

[MIT License](LICENSE)
