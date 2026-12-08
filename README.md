# hostrates

Published hosting price lists: domain TLDs, cloud servers, email, mail relay and SSL products. hostrates is a local forwarding client for the hosted MCP service at mcp.izhost.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`check_domain_availability`** — Bir alan adinin (domain) kayit icin musait olup olmadigini ve fiyatini sorgular. Required: `domain`.
- **`get_domain_pricing`** — izHost alan adi (domain) uzantilarinin (TLD) kayit/yenileme/transfer fiyat listesini doner.
- **`get_cloud_server_pricing`** — izHost bulut sunucu (Cloud Server / VDS) kaynak fiyatlandirmasini (CPU, RAM, disk vb.) ve planlarini doner.
- **`get_email_pricing`** — izHost kurumsal e-posta (izMail) paket ve fiyatlarini doner.
- **`get_mail_relay_pricing`** — izHost Mail Relay (SMTP gonderim) gunluk limit kademeleri ve fiyatlarini doner.
- **`get_web_hosting_pricing`** — izHost web hosting (Linux ve Windows) paket ve fiyatlarini doner.
- **`get_ssl_products`** — izHost SSL sertifikasi urunlerini (marka, tur, yillik fiyat) listeler.
- **`list_services`** — izHost'un sundugu tum hizmetlerin (bulut sunucu, hosting, kurumsal e-posta, mail relay, SSL, domain, IzDesk, AD Yonetimi) ozetini ve sayfa baglantilarini doner.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/hostrates mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "hostrates": {
      "command": "npx",
      "args": ["-y", "@reneturcios/hostrates", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/hostrates
docker run --rm ghcr.io/cloudcorprecords/hostrates check_domain_availability '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
hostrates check_domain_availability '{"domain":"example.com"}'
hostrates get_domain_pricing '{}'
hostrates --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://mcp.izhost.com`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so hostrates sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `hostrates error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 8 tools.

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
