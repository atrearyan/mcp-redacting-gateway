# MCP redacting gateway for Google SecOps

A local [MCP](https://modelcontextprotocol.io) gateway that lets an AI agent investigate Google Security Operations (Chronicle) alerts and look up indicators in Google Threat Intelligence, without sending usernames, IP addresses or tenant IDs to the model provider.

It comes with `investigate-alert`, a small investigation agent built on the [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) that uses the gateway and writes a Markdown incident summary.

This started as an example for [google/mcp-security](https://github.com/google/mcp-security) (issue 316). The maintainers preferred to keep that repository focused on the core MCP servers and suggested publishing it separately.

> **Status:** the test suite (364 tests) and the offline demo pass. It has been checked against the published `gti-mcp` server, but **not** against a live Chronicle tenant or the OpenAI API yet. Treat it as a prototype.

## How it works

```
OpenAI Agents SDK  --stdio-->  redacting gateway  --streamable HTTP-->  remote Chronicle MCP server
  (sees placeholders)          (holds real values)  --stdio----------->  gti-mcp (Google Threat Intelligence)
```

- **Redaction.** Usernames, emails, display names, domain SIDs, IP addresses and tenant IDs in tool results become typed placeholders such as `[[USER_001]]` or `[[IP_EXT_001]]` before the agent sees them. Every result, error text included, is redacted and leak-checked; a result that fails the check is withheld.
- **Restoration.** Real values are put back only into outgoing tool arguments (escaped for UDM queries). Unknown or malformed placeholders are rejected before any upstream call.
- **Read-only tools.** Only an allowlist of 8 Chronicle and 4 GTI read tools is exposed. Write and upload tools are hidden and denied.
- **Credentials stay local.** A Google ADC token is fetched per request and attached only to HTTPS requests for the expected Chronicle host. `VT_APIKEY` goes only to the GTI process.
- **GTI safeguards.** Internal addresses and usernames are never sent to VirusTotal, lookups stop after a quota error, and there is a per-run cap.
- **Honest results.** Every tool result carries a status (`OK`, `EMPTY`, `NOT_FOUND`, `AUTH`, `QUOTA`, `UPSTREAM_ERROR`, ...), so a failed lookup is never reported as "no evidence". The report's coverage table lists lookups that did not complete.
- **Token map.** The placeholder-to-value map for a run is written with mode 0600 next to the report. `investigate-alert --reveal` writes a copy of a report with the real values, on your machine only.

## Try it without any credentials

```
git clone <this repository> && cd mcp-redacting-gateway
uv run investigate-alert --demo --out-dir ./runs
```

The demo serves synthetic Chronicle and GTI data and uses scripted models, so it needs no keys and makes no network calls to Google or OpenAI. It prints the path of the redacted `incident_summary.md`.

## Use it on a real alert

Requirements: Python 3.11+, [uv](https://docs.astral.sh/uv/), Google Application Default Credentials with access to your SecOps instance, a VirusTotal / GTI API key, and an OpenAI API key.

```
export CHRONICLE_PROJECT_ID=my-project
export CHRONICLE_CUSTOMER_ID=<SecOps customer UUID>
export CHRONICLE_REGION=us
export VT_APIKEY=<GTI API key>
export OPENAI_API_KEY=<OpenAI key>
export OPENAI_MODEL=<model name>

uv run investigate-alert --check            # report missing or wrong settings by code
uv run investigate-alert --alert-id <ID>    # writes a run directory under ~/.secops-investigations
uv run investigate-alert --reveal <report>  # local copy with real values
```

Options: `--no-gti` skips Threat Intelligence, `--max-iocs` caps GTI lookups, `--out-dir` changes where run directories go.

The gateway can also run on its own for any MCP client that speaks stdio:

```
uv run redacting-gateway --check
uv run redacting-gateway --map ./run/token_map.json
```

By default it starts the published GTI server with `uvx --from gti-mcp gti_mcp`. Set `GTI_MCP_COMMAND` to run another build, for example a local checkout of google/mcp-security:

```
export GTI_MCP_COMMAND="uv run --directory /path/to/mcp-security/server/gti gti_mcp"
```

## Known gaps

- A name that appears only in free text, before any user field reveals it, is not detected. The agent fetches the alert first to close most of this.
- IPv4 written as one integer or in hex, and PTR names, are not handled. An IPv6 address glued to the end of a word can leave a visible prefix.
- A bare username used as a JSON object key is not redacted.
- Chronicle results are capped by size only; per-tool field trimming needs real response formats.

## Development

```
uv run --extra test python -m pytest tests -q   # 364 tests
```

Tests use in-memory fake Chronicle and GTI servers and synthetic data only (documentation IP ranges, `example.com`). An egress canary test plants users, IPs and tenant IDs upstream and checks that none reach the agent. CI runs the suite and the offline demo on Python 3.11, 3.12 and 3.14.

## License

Apache License 2.0, see [LICENSE](LICENSE).
