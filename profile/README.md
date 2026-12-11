<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/SolverUno/.github/raw/main/profile/assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/SolverUno/.github/raw/main/profile/assets/header-light.svg">
  <img alt="solver.uno: one request in, the solved captcha out. A captcha grid gets solved while POST /v1/solve returns a ready task." src="https://github.com/SolverUno/.github/raw/main/profile/assets/header-dark.svg" width="100%">
</picture>

**solver.uno is a captcha solving API.** Send the captcha type and the values the widget needs to `POST /v1/solve`; the request stays open until the task is finished (up to 120 seconds) and the response carries the solution. No task ID to keep, no polling loop to write.

You pay per solved task from a prepaid balance. Failed and timed-out tasks cost nothing, and `uno_test_` sandbox keys are free.

### Quick start

Create a sandbox key in the [panel](https://solver.uno/en/signup), then:

```bash
export SOLVER_UNO_KEY=uno_test_...

curl -sS --max-time 130 -X POST https://api.solver.uno/v1/solve \
  -H "Authorization: Bearer $SOLVER_UNO_KEY" \
  -H "Content-Type: application/json" \
  -d '{"type": "turnstile", "websiteURL": "https://example.com/login", "websiteKey": "0x4AAAAAAAXXXXXXXXXXXXXX"}'
```

```json
{ "id": "0193a5b2-…", "type": "turnstile", "status": "ready", "solution": { "token": "uno_test_…" } }
```

A sandbox key is validated like a live key but never reaches a solver: after about a second it returns a `ready` task with a placeholder token, and costs nothing. Switch to a `uno_live_` key to solve for real; nothing else changes. Always check `status` before reading `solution`: a task that could not be solved comes back as `failed` with an `error`.

### SDKs

Thin clients for the same API, with typed errors, retries with backoff and idempotency keys built in. They install from GitHub for now; registry releases are planned.

| Language | Repository | |
|---|---|---|
| Python | [solveruno-python](https://github.com/SolverUno/solveruno-python) | Python 3.10+, standard library only |
| Node.js | [solveruno-node](https://github.com/SolverUno/solveruno-node) | Node 20+, ESM, no runtime dependencies |
| PHP | [solveruno-php](https://github.com/SolverUno/solveruno-php) | PHP 8.1+ with ext-curl, Composer package |
| Go | [solveruno-go](https://github.com/SolverUno/solveruno-go) | Go 1.22+, standard library only |
| Java | [solveruno-java](https://github.com/SolverUno/solveruno-java) | Java 17+, `java.net.http` client |
| .NET | [solveruno-dotnet](https://github.com/SolverUno/solveruno-dotnet) | .NET 8+, async with `CancellationToken` |
| Rust | [solveruno-rust](https://github.com/SolverUno/solveruno-rust) | async, built on reqwest and tokio |

### Links

[Website](https://solver.uno) · [Documentation](https://solver.uno/en/docs) · [API reference](https://solver.uno/en/docs/api) · [OpenAPI](https://solver.uno/openapi.json) · [Captcha types](https://solver.uno/en/captcha) · [Pricing](https://solver.uno/en/pricing) · [llms.txt](https://solver.uno/llms.txt) · [agents.md](https://solver.uno/agents.md) · [Telegram](https://t.me/solveruno)
