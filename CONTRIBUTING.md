# Maintaining this marketplace

Keep catalog and plugin names, versions, and descriptions consistent. Validate plugin.json and mcp.json against their declared Agent Plugins schemas. Keep Namefi Instant public, read-only, and MCP-only; do not add credentials or full-account tools.

Before release, check the catalog source exists and run the five scenarios in TESTING.md in Copilot. Record actual results and missing verification. Review endpoint, policy, and capability changes explicitly.

Changes should explain their purpose, include verification results, and update both versions when releasing. Report integration problems through https://namefi.io/agent-plugin-support with the client version, installation method, and redacted error message.
