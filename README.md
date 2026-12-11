# nomadvisa

Spain digital nomad visa: UGE eligibility check, sworn translators, tax estimates, facts. nomadvisa is a local forwarding client for the hosted MCP service at iberiapath.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`check_dnv_eligibility`** — Проверяет проходимость кейса на визу цифрового кочевника (Digital Nomad Visa) в Испании по официальным правилам UGE: порог дохода с учётом семьи, стаж отношений с работодателем, маршрут подачи. Required: `income_monthly_eur`, `employment`, `tenure_months`, `location`.
- **`find_sworn_translators`** — Ищет присяжных переводчиков (traductores jurados) из официального реестра МИД Испании по языку и провинции. Required: `language`.
- **`estimate_spain_taxes`** — Оценивает налоги в Испании за 2026 год: IRPF по общему режиму (государственная и региональная шкалы всех 17 автономий плюс Страна Басков и Наварра, личные и семейные минимумы, региональные вычеты), режим Бекхэма (24%), вариант нерезидента IRNR и взносы (Seguridad Social или RETA для autónomo). Required: `gross_income_eur_year`, `employment`, `region`.
- **`get_dnv_facts`** — Возвращает актуальные требования визы цифрового кочевника Испании: пороги дохода, сроки, маршруты подачи, правила апостиля.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/nomadvisa mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "nomadvisa": {
      "command": "npx",
      "args": ["-y", "@reneturcios/nomadvisa", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/nomadvisa
docker run --rm ghcr.io/cloudcorprecords/nomadvisa check_dnv_eligibility '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
nomadvisa check_dnv_eligibility '{"income_monthly_eur":1,"employment":"contractor","tenure_months":1,"location":"spain"}'
nomadvisa find_sworn_translators '{"language":"test language"}'
nomadvisa --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://iberiapath.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so nomadvisa sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `nomadvisa error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 4 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
