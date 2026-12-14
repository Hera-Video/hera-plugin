# Hera plugin

The Hera MCP server, with skills that teach an assistant how to use it well.

Hera is an AI canvas: it makes images, editable designs, storyboards and motion-graphics videos as cards on a canvas, on your brand.

## What is in it

| | |
| --- | --- |
| `.mcp.json` | The Hera MCP server, `https://mcp.hera.video/mcp`. You sign in with your Hera account. Claude, ChatGPT and Codex all read this file; the `com.openai` block names the sign-in pages for ChatGPT. |
| `skills/hera-start-here` | Where every task starts: the connection, the order of steps, the money rules, your files, brand kits. |
| `skills/hera-design` | A still visual: the brief, variations, looking at the result, fixing it, the file. |
| `skills/hera-video` | A motion-graphics video: storyboard, animation, changes, the MP4. |
| `skills/hera-batch` | Many items at once: sending them together, following them, reporting the set. |
| `.claude-plugin/` | The manifest Claude reads, and the marketplace file that both Claude and Codex read. |
| `.codex-plugin/plugin.json` | The manifest ChatGPT and Codex read: the same name, version and description, plus the listing (subtitle, category, starter prompts, links, icons). |
| `assets/` | Hera's mark on a square canvas, for that listing. |

No hooks, no commands, no scripts and no telemetry: a server address and four Markdown files, with the manifest each assistant asks for. There is one copy of every skill; no assistant gets its own.

This repository is a copy of the `plugins/hera` folder in Hera's own source repository, updated on every change there. Pull requests here are not merged; write to support@hera.video instead.

## What it sends and where

The plugin runs nothing on your computer. Your assistant talks to one server, `https://mcp.hera.video/mcp`, run by Hera, signed in as you with OAuth.

- What goes to Hera: the requests your assistant makes for you (prompts, card and canvas ids, settings), and the files you ask it to use, uploaded through a signed link the server hands out.
- What Hera sends back: your canvases, cards, pictures of them, run results and download links.
- It spends your Hera plan's allowance or credits when it generates or makes a 4K export. The skills tell your assistant to say what it is about to make and to ask before a batch.
- Hera's [privacy policy](https://hera.video/privacy) and [terms](https://hera.video/terms) apply. Disconnect an assistant in Hera under **Settings → MCP → Connected apps**.

## Install in Claude Code

```
/plugin marketplace add Hera-Video/hera-plugin
/plugin install hera@hera
```

Then run `/mcp`, pick `hera`, and sign in.

If you added the Hera server by hand before (`claude mcp add ... hera`), remove it first, or its tools appear twice:

```
claude mcp remove hera
```

To try the plugin from a checkout without installing it: `claude --plugin-dir plugins/hera`.

## Install in Claude on the web or the desktop app

Add the plugin under **Customize > Plugins**, then open its **Connectors** tab and connect Hera. Adding the plugin does not sign you in; the skills cannot reach Hera until the connector shows Connected.

## Install in Codex

```
codex plugin marketplace add Hera-Video/hera-plugin
codex plugin add hera@hera
codex --enable secret_auth_storage mcp login hera
```

The last command opens Hera's sign-in page; restart Codex afterwards. `codex plugin list` then shows `hera@hera` as installed, and `codex --enable secret_auth_storage mcp list` shows `hera` with `OAuth`.

The Codex app, also called the ChatGPT desktop app, keeps sign-ins in the macOS keychain, which `--enable secret_auth_storage` selects. A plain `codex mcp login hera` signs in only the Codex CLI in your terminal; the app then shows Hera as not signed in.

To try the plugin from a checkout, give the first command the folder instead: `codex plugin marketplace add ./plugins/hera`.

## Install in ChatGPT

Until Hera is in the ChatGPT plugin directory there are two ways in:

- **ChatGPT desktop app.** It is the Codex app: install and sign in as in [Install in Codex](#install-in-codex), then restart it. A workspace admin can then share it with the workspace: **Plugins > Personal**, the plugin's menu, **Publish**.
- **ChatGPT on the web.** Add Hera as a custom MCP server, as the [docs page](https://docs.hera.video/mcp-server) says. That brings the tools and the server's own rules, without the skills.

## Support

Email support@hera.video, or see [docs.hera.video/mcp-server](https://docs.hera.video/mcp-server#support).

## Checking a change

In Hera's source repository:

```
claude plugin validate plugins/hera --strict
yarn test app/mcp/server.test.ts
```

The test holds `.codex-plugin/plugin.json` to the Claude manifest and to the directory's limits. OpenAI has no validator to run locally; its portal checks a package when it is uploaded. To see what Codex makes of the folder, install it into a throwaway home:

```
export CODEX_HOME=$(mktemp -d)
codex plugin marketplace add ./plugins/hera
codex plugin add hera@hera
codex plugin list
codex mcp list
```

## Writing skills

- Frontmatter is `name` and `description` only, so a skill loads on every Claude surface and in ChatGPT and Codex.
- A skill names an assistant only for a step that belongs to it, such as how to connect. Everything else is written for whichever assistant is reading.
- A skill says what to do and names the tools as the server names them (`hera_canvas_generate`).
- Every number in a skill comes from a tool's own description or schema. When a tool changes, change the skill in the same pull request.
- Recipes live here; the server's connect-time instructions stay a short list of rules.
