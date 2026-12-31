# llm-replay-proxy

Records OpenAI-compatible API responses and replays them, so tests that depend on an LLM can run offline and give the same answer every time.

Point your application at the local proxy instead of the real API. The first run records responses to files; later runs read them back.

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/llm-replay-proxy.git
cd llm-replay-proxy
python -m pip install .
```

## Example

The repository includes a fake API, so you can try this without a key. Start it, then start the proxy in a second terminal:

```bash
python examples/mock_upstream.py
```

```bash
llm-replay serve --upstream http://127.0.0.1:9001
```

Send a request through the proxy:

```bash
curl http://127.0.0.1:8787/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d @examples/request.json
```

Stop the fake API and send the same request again. The proxy answers from its recording. List recordings with:

```bash
llm-replay inspect
```

## Details

- `--mode record` always calls the real API, `replay` never does, and `auto` calls it only for new requests (default).
- Use `replay` in CI so an unexpected request fails instead of reaching the network.
- Recordings are saved in `.llm-replay`; change this with `--cassette-dir`.
- `--auth-env NAME` reads the API token from an environment variable.
- Recordings contain model responses. Check them for private data before committing them.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
```

## License

[MIT](LICENSE)
