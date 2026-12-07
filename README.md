# Namefi: Instant Search for Copilot

Brainstorm startup, business, and brand names with Copilot, then check which domains are available. Inspect public DNS records, including website addresses and email configuration.

This repository is a self-hosted Copilot plugin marketplace containing the MCP-only **Namefi Instant** plugin. No skills, hooks, or local server dependencies are bundled.

## Install locally

With a current GitHub Copilot CLI installed and signed in, run from this repository:

```sh
copilot plugin marketplace add .
copilot plugin install namefi-instant@namefi
copilot plugin list
```

Start a new session to use the tools. Namefi requires no account, API key, or OAuth login. Copilot requires its own access and may ask permission before using tools.

Alternatively, test the plugin directly with `copilot plugin install ./plugins/namefi-instant`. Use either installation method to avoid duplicate tools.

## Tools

| Tool | Purpose |
| --- | --- |
| `searchAvailability` | Check up to 20 domains per call. No prices. |
| `dnsOverHttp` | Look up public DNS records for a hostname. |

Both tools connect to `https://api.namefi.io/mcp-instant` over Streamable HTTP. They are read-only: they cannot buy domains, change DNS, enable parking, or transfer anything. Visit [Namefi](https://namefi.io) to register a domain.

Try asking:

- “Suggest ten names for a coffee subscription startup and check their .com domains.”
- “Is namefi.io available? If taken, check five alternatives.”
- “Show the A and AAAA records for namefi.io.”
- “Check the MX, SPF, and DMARC records for namefi.io.”

Availability is a point-in-time lookup, not a reservation. DNS records alone cannot guarantee email delivery. DKIM checks require a selector. Queries are sent to Namefi's public service; no Namefi credentials are configured or bundled.

## Share the marketplace

Add the [Namefi marketplace](https://github.com/d3servelabs/namefi-copilot-plugin) and install the plugin:

```sh
copilot plugin marketplace add d3servelabs/namefi-copilot-plugin
copilot plugin install namefi-instant@namefi
```

Keep the marketplace name `namefi` and plugin name `namefi-instant` stable. Publishing does not imply inclusion in GitHub's built-in marketplace or endorsement by GitHub.

This package targets Agent Plugins 1.0 and Copilot CLI. Other Copilot surfaces require separate compatibility checks.

## Review and maintenance

See [TESTING.md](TESTING.md) for acceptance scenarios and verification status, and [CONTRIBUTING.md](CONTRIBUTING.md) for maintenance steps.

References: [GitHub marketplace guide](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/create-and-share-plugin-marketplaces) and [Copilot plugin reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference).

## Support and policies

- [Support](https://namefi.io/agent-plugin-support) · support@namefi.io
- [Terms of service](https://namefi.io/tos)
- [Privacy policy](https://namefi.io/privacy)
- [MIT license](LICENSE)

Maintained by Namefi by D3Serve Labs Inc.
