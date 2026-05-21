# ServiceNow CSS Workshop

Style ServiceNow Service Portal widgets using Figma designs and Claude Code.

## Prerequisites

- [Claude Code](https://claude.ai/code) installed
- Google Chrome installed
- A Figma account with access to the workshop Figma file

## Setup (do this before the workshop)

### 1. Clone and open the repo

```bash
git clone <repo-url>
cd Workshop
```

Then open the folder in Claude Code:
```bash
claude .
```

The Figma and Chrome DevTools plugins will activate automatically when you open the project.

### 2. Connect Figma

On first use, Claude will ask you to authenticate with Figma. Follow the prompt, or set your Figma personal access token manually:

1. Go to [figma.com → Account Settings → Personal access tokens](https://www.figma.com/settings)
2. Generate a new token
3. Set it as an environment variable:

**Mac/Linux:**
```bash
export FIGMA_API_KEY=your_token_here
```

**Windows (PowerShell):**
```powershell
$env:FIGMA_API_KEY = "your_token_here"
```

### 3. Launch Chrome with remote debugging

Chrome DevTools MCP connects to a running Chrome instance. Launch Chrome like this **before** starting the workshop:

**Mac:**
```bash
open -a "Google Chrome" --args --remote-debugging-port=9222
```

**Windows:**
```powershell
& "C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222
```

**Windows (if Chrome is already open):** Close it first, then run the command above.

## Workshop exercises

Once set up, use the `/figma-to-servicenow-css` command in Claude Code:

```
/figma-to-servicenow-css
```

You will be prompted for:
- A Figma URL pointing to the widget design
- The `.css.scss` file to write the output to

Claude will fetch the design, inspect the live portal, inject a CSS preview in the browser for you to confirm, then write the final CSS to file.

## Troubleshooting

| Issue | Fix |
|---|---|
| Chrome DevTools not connecting | Make sure Chrome was launched with `--remote-debugging-port=9222` |
| Figma returns 403 | Re-check your `FIGMA_API_KEY` — token may have expired |
| Plugin not activating | Close and reopen the project folder in Claude Code |
| Permission prompts on every tool call | They should be pre-approved — check `.claude/settings.json` |
