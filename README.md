
# The Holy Quran — Quran.is MCP Server

[![Website](https://img.shields.io/badge/Website-Quran.is-062343)](https://www.quran.is)
[![MCP](https://img.shields.io/badge/MCP-Streamable_HTTP-blue)](https://www.quran.is/mcp)
[![Authentication](https://img.shields.io/badge/Authentication-None-green)](https://www.quran.is/mcp)
[![Access](https://img.shields.io/badge/Access-Free-green)](https://www.quran.is)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-Registered-blue)](https://registry.modelcontextprotocol.io)

The official Model Context Protocol (MCP) server for **[Quran.is](https://www.quran.is)**, providing structured access to the Holy Quran in Arabic and multiple languages, including translations, transliteration, Tafsir (Quranic commentary), search, and direct verse citations.

The Quran.is MCP server enables AI assistants, applications, researchers, developers, and educational platforms to retrieve Quranic content directly from Quran.is through a standardized, remotely hosted interface.

## Server Information

<!-- BEGIN QURAN.IS MANAGED METADATA -->

| Property | Value |
| --- | --- |
| Name | The Holy Quran by Quran.is |
| Registry Identifier | `is.quran/the-holy-quran` |
| Metadata Version | `1.0.3` |
| MCP Endpoint | `https://www.quran.is/mcp` |
| Transport | Streamable HTTP |
| Supported MCP Protocols | 2025-03-26, 2025-06-18, 2025-11-25 |
| Available MCP Tools | 9 |
| Authentication | None |
| Access | Free, public, read-only |
| Website | https://www.quran.is |
| Hosting | Remotely hosted by Quran.is |
| Registry Metadata | [server.json](server.json) |

<!-- END QURAN.IS MANAGED METADATA -->

## Features

- Retrieve the original Arabic text of the Holy Quran.
- Access Quran translations in multiple languages.
- Retrieve individual Ayahs (verses) and verse ranges.
- Access Surah (chapter) information.
- Search Quranic content.
- Access Tafsir in supported languages.
- Discover available languages and content dynamically.
- Retrieve direct Quran.is source URLs for accurate citations.
- Connect through the standardized Model Context Protocol.
- No API key, account, or authentication required.
- No local server installation required.

Content availability varies by language and resource type.

## Supported Languages

Quran.is provides Quranic content in Arabic and a broad range of languages, including:

- Albanian
- Bengali
- Bosnian
- Chinese
- Dutch
- English
- French
- German
- Hebrew
- Hindi
- Indonesian
- Italian
- Japanese
- Korean
- Malay
- Malayalam
- Pashto
- Persian
- Polish
- Portuguese
- Russian
- Spanish
- Tagalog
- Tamil
- Telugu
- Turkish
- Ukrainian
- Urdu
- Uzbek

Additional English translations and transliteration are also available on Quran.is.

Clients should use the MCP server's language discovery tools to determine current language availability rather than relying on a hard-coded list.

## Connecting to the MCP Server

Use the following configuration when adding Quran.is to an MCP-compatible application:

- **Name:** The Holy Quran
- **URL:** `https://www.quran.is/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** None

The server is remotely hosted. No repository cloning, package installation, or local runtime is required.

### ChatGPT

In ChatGPT environments that support custom remote MCP connections:

1. Open the applicable app, connector, or developer settings.
2. Add a custom MCP server.
3. Enter `The Holy Quran` as the name.
4. Enter `https://www.quran.is/mcp` as the server URL.
5. Select no authentication, if prompted.
6. Connect and allow the client to discover the available tools.

Availability depends on the ChatGPT plan, workspace settings, and supported features.

### Claude

In Claude environments that support custom remote connectors:

1. Open the connector settings.
2. Add a custom connector.
3. Enter `The Holy Quran` as the name.
4. Enter `https://www.quran.is/mcp` as the remote MCP URL.
5. Complete the connection.

### Cursor

Add the following configuration to your `mcp.json`:

```json
{
  "mcpServers": {
    "quran-is": {
      "url": "https://www.quran.is/mcp"
    }
  }
}
```

### Visual Studio Code

Add the following configuration to your MCP configuration file:

```json
{
  "servers": {
    "quran-is": {
      "type": "http",
      "url": "https://www.quran.is/mcp"
    }
  }
}
```

### Other MCP Clients

Any compatible client supporting remote MCP servers over Streamable HTTP may connect directly to:

```text
https://www.quran.is/mcp
```

## MCP Protocol and Tool Discovery

The server uses JSON-RPC 2.0 over Streamable HTTP.

Clients should:

1. Initialize the MCP connection.
2. Negotiate a supported MCP protocol version.
3. Discover available tools using `tools/list`.
4. Execute tools using `tools/call` and the returned input schemas.

Do not assume tool names, parameters, supported languages, or content availability. Discover these dynamically from the server.

### Connection Test

The following command sends an MCP initialization request:

```bash
curl -fsS https://www.quran.is/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-11-25",
      "capabilities": {},
      "clientInfo": {
        "name": "Quran.is MCP Client",
        "version": "1.0.0"
      }
    }
  }'
```

Clients should use the protocol version negotiated in the server response for subsequent requests.

## Example Use Cases

The Quran.is MCP server can support requests such as:

- Retrieve Surah Al-Fatihah in Arabic and English.
- Show Ayat al-Kursi (Surah 2, Ayah 255) with its translation.
- Find Quranic verses related to mercy, patience, or forgiveness.
- Compare translations of a Quranic verse.
- Retrieve Tafsir for a specific Ayah.
- Explain a Quranic passage using retrieved source material.
- Provide direct links to the referenced Quranic verses.
- Discover available Quran translations and languages.

## Citation and Attribution Guidelines

Applications and AI assistants using Quran.is should:

- Preserve the original Arabic Quranic text.
- Retrieve exact translations rather than inventing or reconstructing them.
- Clearly distinguish Quranic text, translation, Tafsir, and AI-generated explanation.
- Identify the Surah and Ayah numbers when citing Quranic passages.
- Include the corresponding Quran.is source URL returned by the server.
- Preserve translator and commentary attribution when available.
- Treat unavailable or null content as unavailable.
- Avoid presenting AI-generated interpretations as Quranic text or authoritative Tafsir.

### Example Citation

> Surah Al-Baqarah (2:255) — Ayat al-Kursi  
> Source: [Quran.is](https://www.quran.is/2/255)

## Official Discovery Resources

| Resource | URL |
| --- | --- |
| MCP Endpoint | https://www.quran.is/mcp |
| MCP Server Card | https://www.quran.is/mcp/server-card |
| Well-Known MCP Server Card | https://www.quran.is/.well-known/mcp/server-card.json |
| AI Catalog | https://www.quran.is/.well-known/ai-catalog.json |
| LLM Instructions | https://www.quran.is/llms.txt |
| Search Discovery | https://www.quran.is/.well-known/search |
| AI Sitemap | https://www.quran.is/sitemap_ai.xml |
| Sitemap Index | https://www.quran.is/sitemap_index.xml |
| MCP Registry | https://registry.modelcontextprotocol.io |

The official MCP Registry identifier is:

```text
is.quran/the-holy-quran
```

## About Quran.is

[Quran.is](https://www.quran.is) is a multilingual digital Quran platform dedicated to making the Holy Quran accessible to readers, listeners, students, researchers, and communities worldwide.

The platform provides:

- Complete Arabic Quranic text.
- Multilingual Quran translations.
- Transliteration.
- Quranic commentary (Tafsir).
- Audio recitations by multiple Qaris.
- Audio narration of translations in supported languages.
- Surah and Ayah video presentations.
- Juz-based reading and video resources.
- Quranic topics and thematic exploration.
- Quran search.
- Progressive Web App (PWA) functionality.
- Structured resources for AI and MCP-compatible applications.

The availability of audio, video, narration, and Tafsir varies by language. Not all website features are exposed through the MCP server.

## Privacy and Security

The Quran.is MCP endpoint provides public, read-only access to Quranic resources without requiring user authentication or API credentials.

Connections are encrypted using HTTPS.

Users should avoid submitting passwords, confidential information, or other sensitive personal data in MCP requests.

Third-party AI assistants and MCP clients may have their own privacy policies and data-handling practices.

For additional information, visit:

- [About Quran.is](https://www.quran.is/about_us)
- [Frequently Asked Questions](https://www.quran.is/faq)

## Responsible Use

Quran.is is intended to support Quranic reading, learning, research, reflection, and educational use.

AI-generated explanations may contain errors and should not be treated as a substitute for qualified Islamic scholarship. Users are encouraged to consult the original Quranic text, recognized Tafsir, and qualified scholars when seeking detailed religious guidance.

Automated applications should use the service responsibly and avoid excessive requests, abusive traffic, or unauthorized bulk extraction.

## Repository Scope

This repository serves as the official public documentation, integration reference, and metadata repository for the Quran.is MCP server.

The production MCP service is independently hosted and maintained by Quran.is.

The repository does not contain the complete production backend, private infrastructure configuration, or underlying content databases.

## Feedback and Issues

Developers and users are welcome to report MCP integration issues, documentation errors, and suggestions through the GitHub Issues section of this repository.

When reporting an issue, please include:

- MCP client name and version.
- Relevant protocol version.
- A description of the issue.
- Steps to reproduce the issue.
- Relevant error messages with sensitive information removed.

## Official Social Media

Follow Quran.is for Quran recitations, translations, Tafsir, and other Quranic content:

- [YouTube](https://www.youtube.com/@QuranisOfficial)
- [Facebook](https://www.facebook.com/QuranisOfficial)
- [Instagram](https://www.instagram.com/QuranisOfficial)
- [X](https://x.com/QuranisOfficial)
- [Rumble](https://rumble.com/c/QuranisOfficial)
- [Odysee](https://odysee.com/@QuranisOfficial)

## Copyright and Content Rights

Copyright © Quran.is. All rights reserved where applicable.

Quran translations, Tafsir, recitations, and other third-party materials remain subject to their respective copyrights, licenses, and attribution requirements.

Public access to the MCP service does not constitute a blanket license to redistribute copyrighted translations, commentary, recordings, or other protected materials.

## Official Website

**[www.Quran.is](https://www.quran.is)**

Read, listen, explore, and understand the Holy Quran.

---

**The Holy Quran — Quran.is**

Connecting the timeless message of the Quran with modern technology.
