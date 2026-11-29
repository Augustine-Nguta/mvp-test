# TOOLS: Jarvis

*Updated 29 November 2026. Windows. Nothing here has been installed or tested for Jarvis. The builder verifies every version and absolute path on this computer; never invent one.*

## MCP servers
| MCP | What it does | Official repo | Data it can reach | Key needed? |
|---|---|---|---|---|
| `my-curator` (**optional, off by default**) | Reads the second brain | github.com/talirezun/the-curator | By default, every domain in the configured knowledge folder | No key for the MCP. The Curator's own Gemini key stays in The Curator |

No other MCP. The three must-haves work with local files and the model alone.

## Access boundary gate: connect only if all pass
The permission system can block tools by name, but not by which domain a tool is asked for. So:
1. Create `jarvis-synthetic` in a **separate knowledge folder that holds only that domain**.
2. Point this agent's MCP entry at that folder (`--domains-path`). The Curator guide documents this for source installs; whether the Windows app accepts it is **untested**.
3. Prove it: `list_domains` returns `jarvis-synthetic` and nothing else (not `chasing-jarvis`).
4. Allow only the read tools below. Prove a write is blocked.

If any step fails: **do not connect.** Demonstrate local Markdown memory and say why.

Allowed read tools: `list_domains`, `get_index`, `search_wiki`, `get_node`, `get_summary`. Everything else is denied, including all writing tools, cross-domain search and project/working-state tools. Do not install the Curator skills for this MVP (one of them is for saving).

Candidate entry for the Windows app (untested; paths to be verified):
```jsonc
"mcp": { "my-curator": {
  "type": "local",
  "command": ["<verified path>\\The Curator.exe",
              "<verified path>\\resources\\app\\mcp\\server.js",
              "--domains-path", "<verified path to the separate folder>"],
  "environment": { "ELECTRON_RUN_AS_NODE": "1" },
  "enabled": true } }
```
Compare with the text from The Curator → Settings → MCP bridge → opencode → "Copy the setup text".

## Permissions (project `opencode.jsonc`, required)
| Action | Setting |
|---|---|
| Read, search and list inside the agent folder | allow |
| Edit/write: `memory.md`, `tasks.md`, `notes/decisions.md`, `notes/ideas.md`, `briefs/*.md` | allow |
| Edit/write anything else, including `AGENTS.md`, `opencode.jsonc`, `.agents/` | deny |
| Shell, web fetch, web search, outside folder, subagents | deny |
| `my-curator` read tools listed above (only after the gate) | allow |
| All other tools | deny |

Illustration in the current documented format. **Check the installed OpenCode version first**; older versions use different names. Later rules win.
```jsonc
"permissions": [
  { "action": "*",    "resource": "*", "effect": "deny" },
  { "action": "read", "resource": "*", "effect": "allow" },
  { "action": "glob", "resource": "*", "effect": "allow" },
  { "action": "grep", "resource": "*", "effect": "allow" },
  { "action": "edit", "resource": "memory.md", "effect": "allow" },
  { "action": "edit", "resource": "tasks.md", "effect": "allow" },
  { "action": "edit", "resource": "notes/decisions.md", "effect": "allow" },
  { "action": "edit", "resource": "notes/ideas.md", "effect": "allow" },
  { "action": "edit", "resource": "briefs/*.md", "effect": "allow" }
]
```
Also check:
- Global OpenCode config and global instruction files add no extra MCPs, instructions or permissions to this agent.
- Built-in or alternative agents cannot override these rules.
- No "always allow" approvals are saved that widen access.
- The permission rules cannot stop overwriting an old briefing; that is a written rule and is tested.

## Model
- **Gemini preferred.** Connect it in OpenCode with `/connect`, choose the model with `/models`. The owner types the key; it is never put in a project file or chat.
- Verify the model is available and can call tools. If it cannot, stop and ask the owner. Ask before anything that costs money.
- Free-tier Gemini content is used to improve Google's products, so synthetic data only.

## Not installed
Email, calendar, messaging, payments, AgentLink, web search, documents, Excel, website tools.

## Atlas elements used and left out
Used: AGENTS.md mandate, `memory.md`, `tasks.md`, startup status check, refusal record, project-level config. Left out: setup scan (reads outside the folder), AgentLink, extra tool modules.
