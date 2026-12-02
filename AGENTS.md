# api-short-url

## Production validation at PR handoff

Follow the [Blink release validation standard](https://github.com/blink-ai/blink-engineering-standards/blob/main/release-validation.md). Before handing off a production change, schedule a risk-based, read-only watch in the originating chat and record the owner, task ID, cadence and stop condition in the PR. If scheduling is unavailable, record the gap and obtain a named owner for the timed checks. For changes with no production effect, state why.

Check the production GitHub Pages deployment for the target revision. Load the published Swagger UI, confirm the OpenAPI document and expected operations render, and check for schema errors or failed script, stylesheet or specification requests.
