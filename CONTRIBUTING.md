# Contributing to EventHive Tools

Thank you for wanting to contribute! Here's everything you need to know.

---

## Creating a New Tool

EventHive tools follow a strict pattern to ensure consistency and quality.

### The Pattern

1. **Single HTML file** — all CSS and JS inline, no build step
2. **Under 500KB** — no bundled dependencies
3. **Works offline** — opens in any browser, no server required
4. **Config-driven** — uses `EVENTHIVE_CONFIG` for customisation
5. **localStorage** — uses `eventhive_event_{slug}_{namespace}` key pattern

### Quick Start

1. Fork this repo and create `your-tool-name/`
2. Use the [AI Coding Docs](https://github.com/Visual-Hive/ai-coding-docs) methodology to build your tool
3. Follow the [Tool Template](TOOL-TEMPLATE.md) for repo structure
4. Test with the EventHive config injection pattern
5. Submit a PR to add your tool to `catalogue.json`

### Tool Repo Checklist

Before submitting:

- [ ] `tool.html` works standalone in browser (open the file, not localhost)
- [ ] `manifest.json` follows the schema (see any existing tool for reference)
- [ ] `thumbnail.png` at 600×400px showing the tool in use
- [ ] `.clinerules` provides AI coding context
- [ ] `README.md` follows the canonical template
- [ ] MIT licensed (`LICENSE` file included)
- [ ] No external script dependencies that could break (CDN links acceptable for well-known stable libs)
- [ ] localStorage keys use `eventhive_` prefix
- [ ] Tool is responsive at 375px (mobile)
- [ ] Empty state (no data) is handled gracefully

---

## Config Schema

Every tool's `manifest.json` includes a `config_schema` that EventHive uses to generate the configuration UI.

```json
{
  "slug": "my-tool",
  "config_schema": {
    "sections": [
      {
        "id": "branding",
        "title": "Branding",
        "fields": [
          {
            "id": "companyName",
            "type": "text",
            "label": "Company Name",
            "required": true,
            "default": "My Company"
          }
        ]
      }
    ]
  },
  "default_config": {
    "companyName": "My Company"
  }
}
```

See [tool-registry/README.md](https://github.com/Visual-Hive/eventhive/blob/main/tool-registry/README.md) for the full field type reference.

---

## Hub & Spoke Data Model

Tools can share data via the localStorage namespace pattern:

- **Hub tools** own a namespace (e.g., Ops Tracker owns `_ops`)
- **Spoke tools** read from that namespace (e.g., Supplier Dashboard reads `_ops`)
- Never have two hubs writing to the same namespace

---

## Self-Hosted

To run tools locally with shared data and persistence:

```bash
# Example for Ops Tracker standalone mode
git clone https://github.com/Visual-Hive/eventhive-tool-ops-tracker
cd eventhive-tool-ops-tracker
./standalone/setup.sh
```

---

## Code of Conduct

Be kind and constructive. This is a community project used by real event professionals.

---

*Questions? Open an issue or reach out at [eventhive.io](https://eventhive.io)*
