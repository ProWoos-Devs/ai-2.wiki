Your AI-2 machine can serve its local model to programs, not just to the chat page. `ai-2 serve` starts llama.cpp's `llama-server` on demand with the recommended model and exposes an OpenAI-compatible API at:

```
http://127.0.0.1:8080
```

The server exits by itself when idle (how long is set by your [[tier|Capability Tiers]], 5 minutes on Tiny, 10 on Light), so a low-memory machine gets its RAM back. A chat page merely left open does not keep it alive. Stop it immediately with `ai-2 stop`.

## Using it

Any OpenAI-style client works by pointing its base URL at the server. For example:

```
curl http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages": [{"role": "user", "content": "Hello"}]}'
```

`ai-2 chat` uses this same server, it waits until the server reports ready (not just an open port, `llama-server` answers its health check while still loading a model on a slow disk) and opens the built-in web UI.

## From other devices

By default the API binds to localhost only. To use it from other machines on your network, an API key is required:

```
ai-2 serve --host 0.0.0.0 --api-key YOUR_KEY
```

Binding off localhost without a key is refused unless you explicitly pass `--insecure`.

## Good to know

* `ai-2 serve` warns when free RAM is below the model's measured peak, before you find out the hard way.
* `ai-2 chat --model X` refuses to attach to a server that holds a different model.
* Context size defaults come from the applied tier (1024 tokens on Tiny).
* With no [[AI Score|AI Score and Benchmarks]] measured yet, `serve` and `chat` fall back to the best model already on disk, so a fresh machine works before its first benchmark.
