# StableDomains for Gemini CLI

[![StableDomains MCP connector](https://glama.ai/mcp/connectors/net.stabledomains/registrar/badges/score.svg)](https://glama.ai/mcp/connectors/net.stabledomains/registrar)

Public Gemini CLI extension for the StableDomains discover MCP. Built for AI agents and developers.

This authless remote Streamable HTTP server exposes 11 public domain tools with no purchases: search domain availability, live price quotes, name suggestions, drop radar, valuation, WHOIS/RDAP, DNS and email checks, and domain history. It cannot buy, renew, transfer, or change DNS or forwarding.

## Install

`gemini extensions install https://github.com/ethancain5530/stabledomains-mcp`

Endpoint: https://stabledomains.net/api/mcp/discover
Docs: https://stabledomains.net

## Add to Kiro

[Add to Kiro](kiro://kiro.mcp/add?name=stabledomains&config=%7B%22url%22%3A%22https%3A//stabledomains.net/api/mcp/discover%22%7D)

Or add this to `~/.kiro/settings/mcp.json` (or `.kiro/settings/mcp.json` in your workspace):

```json
{
  "mcpServers": {
    "stabledomains": {
      "url": "https://stabledomains.net/api/mcp/discover"
    }
  }
}
```

## Privacy Policy
https://stabledomains.net/privacy

## Support
support@stabledomains.net

## Tools
- search_domains
- quote_domain
- suggest_domains
- find_dropping_domains
- drop_radar
- is_domain_dropping
- domain_history
- estimate_domain_value
- whois_lookup
- domain_report
- dns_email_check

## License
MIT
