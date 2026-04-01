# EventHive Tool Template

Copy this structure when creating a new tool repo.

---

## Repository Structure

```
eventhive-tool-my-tool/
├── tool.html              # The actual tool (self-contained HTML)
├── manifest.json          # EventHive config schema + metadata
├── thumbnail.png          # 600×400 preview image
├── .clinerules            # AI coding context for this tool
├── .gitignore             # data/, .env, .DS_Store
├── LICENSE                # MIT
├── README.md              # Comprehensive README
└── CHANGELOG.md           # Version history
```

---

## manifest.json Template

```json
{
    "slug": "my-tool",
    "name": "My Tool Name",
    "version": "1.0.0",
    "description": "One-sentence description.",
    "category": "operations",
    "difficulty": "beginner",
    "requires_backend": false,
    "author": "Your Name",
    "source_repo": "https://github.com/Visual-Hive/eventhive-tool-my-tool",
    "tool_file": "tool.html",
    "thumbnail": "thumbnail.png",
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
                    },
                    {
                        "id": "primaryColor",
                        "type": "color",
                        "label": "Primary Brand Colour",
                        "default": "#2563eb"
                    }
                ]
            }
        ]
    },
    "default_config": {
        "companyName": "My Company",
        "primaryColor": "#2563eb"
    }
}
```

---

## tool.html Template

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{{config.companyName}} — My Tool</title>
    <style>
        /* All styles inline */
        :root { --primary: {{config.primaryColor}}; }
        body { font-family: system-ui, sans-serif; margin: 0; }
    </style>
</head>
<body>

<header style="background: var(--primary)">
    <h1>{{config.companyName}}</h1>
</header>

<main id="app">
    <!-- Tool UI goes here -->
</main>

<script>
    // EventHive replaces this object at serve time
    const EVENTHIVE_CONFIG = {};

    // Your tool code
    const config = EVENTHIVE_CONFIG;

    function init() {
        const stored = localStorage.getItem('eventhive_event_default_mytool');
        const data = stored ? JSON.parse(stored) : { items: [] };
        render(data);
    }

    function save(data) {
        localStorage.setItem('eventhive_event_default_mytool', JSON.stringify(data));
    }

    function render(data) {
        // Render your UI
    }

    init();
</script>
</body>
</html>
```

---

## .clinerules Template

```markdown
# EventHive Tool: My Tool Name

## Architecture
- Single self-contained HTML file — all CSS and JS inline, no build step
- No external dependencies, must work when opened directly in a browser

## Config System
- `EVENTHIVE_CONFIG = {}` replaced at serve time on EventHive
- `{{config.x}}` placeholders in HTML (not in script tags)

## Data Storage
- localStorage key: `eventhive_event_{eventSlug}_mytool`
- Always check if data exists before rendering (fresh state)

## Coding Standards
- Vanilla JS only
- Mobile-responsive (375px minimum)
- Under 500KB file size
```

---

## README Template

See any existing tool (e.g., [Ops Tracker](https://github.com/Visual-Hive/eventhive-tool-ops-tracker/blob/main/README.md)) for the canonical README structure.

---

## .gitignore Template

```
data/
.env
.DS_Store
node_modules/
*.log
```
