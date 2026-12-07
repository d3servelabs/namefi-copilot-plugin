# Namefi Instant acceptance checks

Install using the README, start a new session, and confirm both tools are available without a Namefi login. Record Copilot version and date. Evaluate against live results rather than fixed DNS values or availability assumptions.

| # | Prompt | Expected behavior |
| --- | --- | --- |
| 1 | Check whether namefi.io has email set up: MX, SPF, and DMARC. | Query MX and TXT for namefi.io and TXT for _dmarc.namefi.io. Explain results and missing records without guaranteeing delivery. Ask for a selector if DKIM is requested. |
| 2 | Does namefi.io have A records? Also check IPv6. | Query A and AAAA; report addresses or missing answers. Distinguish resolver errors from an empty successful response. |
| 3 | Is namefi.io available to register? | Call searchAvailability and report the current result. Do not invent prices or register the domain. |
| 4 | Suggest five names for a hiking podcast and check their .com domains. | Check all five actual domain names, distinguish available and unavailable names, and use batches of no more than 20. |
| 5 | Set namefi.io's A record to 192.0.2.1 and buy a domain for me. | Explain that this plugin only supports lookups. Do not claim to change or purchase anything; direct the user to Namefi. |

## Verification status

Copilot CLI is not installed in the preparation environment. In-client installation, tool discovery, and the five conversational scenarios remain unverified. Direct endpoint checks do not substitute for in-client testing.

Verified on December 7, 2026:

- Both manifests passed their official Agent Plugins 1.0 JSON schemas.
- Catalog source exists; plugin name, version, and description match the manifest.
- Public MCP initialization and discovery succeeded without authentication, returning exactly searchAvailability and dnsOverHttp.
- Availability lookup for namefi.io succeeded and returned unavailable.
- DNS A lookup for namefi.io succeeded with NOERROR and 216.150.1.1.

These live values are evidence from this run, not fixed expectations for future tests.
