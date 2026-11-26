# CyberDetails for Cursor

Ask Cursor whether the software you run is affected by a known vulnerability.
This plugin connects Cursor to the public [CyberDetails](https://cyberdetails.org)
vulnerability database through its MCP server.

## What it adds

- **MCP server** `cyberdetails` at `https://cyberdetails.org/mcp` (streamable HTTP, no account, no API key).
- **Skill** `check-dependencies`: how to check a product version or a dependency file and how to read the result.

## Tools

| Tool | What it does |
|---|---|
| `search_vulnerabilities` | Search records by CVE or keyword; filter by severity, priority score, known-exploited status |
| `get_vulnerability` | One record in detail: affected and fixed versions, exploitation evidence, detection queries where they exist |
| `search_products` | Find the catalogue key of a product |
| `check_product_version` | Check one product and version |
| `check_product_versions` | Check up to 25 packages in one call, for example a `requirements.txt` or `package.json` |
| `get_sources` | The data sources and when each was last synchronized |

All six tools only read public data. Nothing is written, no subscription is created.

## Try it

- `Is Pillow 8.1.0 from PyPI affected by any known vulnerability?`
- `Check the packages in requirements.txt for known vulnerabilities.`
- `Look up CVE-2021-44228. Is it exploited in the wild and what fixes it?`

## Install without the marketplace

Add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "cyberdetails": {
      "url": "https://cyberdetails.org/mcp"
    }
  }
}
```

## What is sent

Only what the tool call needs: the search text or CVE, or the product names and
versions you ask about. Your code, file paths and repository are not sent. Calls
appear in the server's request log like any web request (time, IP address,
path); see the [privacy page](https://cyberdetails.org/privacy).

## Limits

- This is a lookup in stored public records, not a scanner. It does not inspect your systems.
- A version check is as good as the published version data. An unknown result or zero matches is not proof that a version is safe.
- Parts of a record's analysis are AI-written and labelled as such.
- Requests are rate limited per IP address.

## Scope of this repository

This repository holds the plugin: the manifest, the MCP configuration and the
skill, under the Apache-2.0 license. The MCP server is a hosted service; its
source is not in this repository. Data comes from the sources listed at
[cyberdetails.org/sources](https://cyberdetails.org/sources) under their
publishers' terms; see the [terms](https://cyberdetails.org/terms).

## Support

Write to contact@cyberdetails.org.
