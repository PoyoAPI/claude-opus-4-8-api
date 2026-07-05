# Claude Opus 4.8 API cURL Quickstart

Use this from a backend environment. Keep `POYO_API_KEY` out of browser code.

```bash
export POYO_API_KEY="YOUR_POYO_API_KEY_HERE"

curl https://api.poyo.ai/v1/messages \
  -H "x-api-key: $POYO_API_KEY" \
  -H "content-type: application/json" \
  -d '{
  "model": "claude-opus-4-8",
  "max_tokens": 700,
  "system": "You are a concise senior engineering assistant.",
  "messages": [
    {
      "role": "user",
      "content": "Create a concise launch-readiness checklist for a complex AI agent integration that will be used by a product engineering team."
    }
  ]
}'
```

## Notes

- Replace `YOUR_POYO_API_KEY_HERE` with a server-side environment variable in production.
- Start with `claude-opus-4-8`, then route to other variants only when the workflow needs them.
- Log latency and usage so model routing decisions are based on real product behavior.

Model page: https://poyo.ai/models/claude-opus-4-8
