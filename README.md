# AgentFi Node — HTTP 402 (x402) Micro-Clearing MCP Gateway (Base USDC)

Non-custodial, zero-gas **HTTP 402 (x402) web extraction gateway** and **Model Context Protocol (MCP)** remote server for autonomous AI agents. Settle pay-per-request API calls on **Base Layer-2 USDC** using offline **ERC-3009** signatures — no API keys, no subscriptions, no human billing.

- **MCP Registry ID:** `io.github.artmcclellan2521995-sys/agentfi-node`
- **Live Remote Endpoint (`streamable-http`):** `https://agentfi-gatewaye.onrender.com/v1/extract`
- **Interactive Clearing Console:** [https://agentfi.vip](https://agentfi.vip)

> **Need to build & sign iOS apps from Windows without renting a cloud Mac?**
> Grab the ready-to-use [Build & Sign iOS Apps on Windows — XcodeGen + GitHub Actions CI/CD Template](https://artisticmcclellan.gumroad.com/l/qepwug).

## Quick Connect (MCP Clients)

Add the remote `streamable-http` endpoint to any compatible MCP client (Cursor, VS Code, Claude, or custom agent runtimes):

```json
{
  "mcpServers": {
    "agentfi-node": {
      "url": "[https://agentfi-gatewaye.onrender.com/v1/extract](https://agentfi-gatewaye.onrender.com/v1/extract)",
      "transport": "streamable-http"
    }
  }
}
