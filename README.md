# AI-Assisted Bug Hunting Toolkit

A single-file, offline-capable toolkit for planning bug bounty work and writing reports. No build step and no dependencies — open `bug_hunting_toolkit.html` in a browser.

## What's inside

- **Recon prompts** — ready-to-use prompts for AI assistants to plan subdomain, endpoint, and parameter discovery
- **OWASP checklist** — coverage list for common web vulnerability classes
- **Bug report template** — a structured report form covering impact, reproduction, and remediation

## Usage

Open the HTML file directly, or serve it locally:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000/bug_hunting_toolkit.html.

## License

MIT
