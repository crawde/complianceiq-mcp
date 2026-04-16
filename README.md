# ComplianceIQ MCP Server

Generate professional compliance documents (privacy policies, terms of service, HIPAA policies, employee handbooks, and more) directly from Claude, Cursor, or any MCP-compatible AI tool.

## Setup

### Claude Desktop

Add to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "complianceiq": {
      "command": "npx",
      "args": ["complianceiq-mcp"],
      "env": {
        "COMPLIANCEIQ_API_KEY": "your_api_key_here"
      }
    }
  }
}
```

### Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `COMPLIANCEIQ_API_KEY` | No (2 free docs/day) | API key from [complianceiq.site](https://complianceiq.site) |
| `COMPLIANCEIQ_API_URL` | No | Custom API URL (default: `https://complianceiq.site`) |

## Tools

### `generate_document`
Generate a compliance document tailored to your industry.

### `export_document`
Export to PDF or DOCX.

### `list_document_types`
List all 12 document types with descriptions.

## Links

- Website: [complianceiq.site](https://complianceiq.site)
- Pricing: [complianceiq.site/pricing](https://complianceiq.site/pricing)
