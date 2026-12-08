# Groq: publish each served model's facts in its /openai/v1/models listing

- Upstream spec: Groq API reference https://console.groq.com/docs/api-reference
  (`GET /openai/v1/models` already returns `context_window` and
  `max_completion_tokens` per model); SDK `groq/groq-python`.
- Deliverables: `client/check.ts` (reference client, bun/node) and `server/`
  (a listing item whose `describedby` carries a model-layer facts document in
  the published shape, contract H4; fixture follows the docs' own list-models
  response example).
- Integration point (host side): the `/openai/v1/models` response builder —
  one descriptor per item from the route's own facts (H1-H5), so clients learn
  the window Groq actually serves per model; client precedence is C4.
- Verification: `bun client/check.ts server/listing.json llama-3.1-8b-instant`
  prints `{"model":"llama-3.1-8b-instant","layer":"model","context":131072,"output":8192}`
  with digest and size verified.
