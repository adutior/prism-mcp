# Remote Streamable HTTP MCP — Curated Reference (`cn.nicemini.user/prism-customer-mcp`)

> **Status: Actively maintained for long-term availability.**  
> This repository is a curated third-party integration reference and configuration collection for connecting MCP-compatible AI clients (Claude, ChatGPT, Cursor, VS Code, Antigravity) to a live Remote Streamable HTTP MCP endpoint with OAuth 2.1 PKCE.

**Zero local installation required.**

## Maintenance & Availability

- **Long-Term Maintenance**: The referenced remote MCP endpoint and protocol metadata are continuously maintained for long-term availability and kept aligned with current MCP Streamable HTTP (`2025-11-25`, `2025-06-18`, `2025-03-26`) and OAuth 2.1 PKCE specifications.
- **Registry Identifier**: `cn.nicemini.user/prism-customer-mcp` (published in the Official MCP Registry via DNS verification).

## Endpoint & Discovery Reference

- **MCP Endpoint (Streamable HTTP)**: `https://user.nicemini.cn/api/v1/prism/mcp`
- **MCP Server Card**: `https://user.nicemini.cn/.well-known/mcp/server-card.json`
- **On-Demand MCP Connect Guide**: `https://user.nicemini.cn/about/mcp`
- **Full Technical Reference (`llms-full.txt`)**: `https://user.nicemini.cn/llms-full.txt`
- **Compact Index (`llms.txt`)**: `https://user.nicemini.cn/llms.txt`
- **Overview & Setup Guide**: `https://user.nicemini.cn/about/prism`
- **Authentication**: OAuth 2.1 Authorization Code + PKCE (`S256`) with Dynamic Client Registration (device-pairing fallback supported)

## Client Configuration Snippet

Add this remote server entry to Claude Desktop, Cursor, VS Code, or any client supporting Remote Streamable HTTP MCP:

```json
{
  "mcpServers": {
    "prism": {
      "type": "streamable-http",
      "url": "https://user.nicemini.cn/api/v1/prism/mcp"
    }
  }
}
```

## Protocol Workflow Summary

1. **Anonymous Discovery**: Inspect available catalog metadata and status via `prism_public_catalog`, `prism_public_faq`, or `prism_auth_status` without signing in.
2. **OAuth 2.1 PKCE Authorization**: Clients auto-discover metadata from `/.well-known/oauth-authorization-server` and complete interactive web consent at `https://user.nicemini.cn/workspace/authorize-mcp`. Clients without native OAuth 2.1 support can fall back to `prism_auth_request_full_access` + `prism_auth_poll_authorization`.
3. **Account & Scope Inspection**: Call `prism_whoami` to verify active scopes, service status, and starter offer eligibility.
4. **Order & Status Polling**:
   - Call `prism_claim_starter_pack` for eligible starter-tier activation.
   - Call `prism_create_order_qr` to receive structured JSON plus a scannable `image/png` QR code, then poll `prism_order_payment_status`.

## Documented Security & Privacy Boundaries

- **No credential exposure over MCP**: Plaintext connection credentials, subscription URL secrets, and digital codes are never returned by MCP tools or discovery documents.
- **No silent balance deduction**: Paid checkout requests never silently debit internal wallet or gift balances.
- **Interactive human verification**: Account registration always requires interactive browser verification (Turnstile challenge and 6-digit email verification code).
