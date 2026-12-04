# Locally Running Model Notes

Claude Code runs against a local Ollama model through the `claude-local` PowerShell function.

## Setup

1. Install Ollama and Claude Code (`ollama` and `claude` on PATH).
2. The function lives in the Windows PowerShell profile:
   `C:\Users\cbrid\OneDrive\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1`
   PowerShell 7 (`pwsh`) reads a different profile (`Documents\PowerShell\Microsoft.PowerShell_profile.ps1`); copy the function there to use it in `pwsh`.
3. Open a new PowerShell window, `cd` to the repo (repos live in `\Documents`), and run `claude-local`.

## Usage

```powershell
claude-local                                   # bonsai-2, 127.0.0.1:11434, 32K context
claude-local -Model qwen3.8
claude-local -OllamaHost 127.0.0.1:11500
claude-local -ContextTokens 65536
claude-local -p "prompt"                       # unknown args pass through to claude
```

## What claude-local does

1. Starts `ollama serve` on the target host if nothing answers there (with `OLLAMA_CONTEXT_LENGTH` set to `-ContextTokens`).
2. If the model is missing, asks before running `ollama pull`.
3. Launches `claude` with:
   - `CLAUDE_CONFIG_DIR=%USERPROFILE%\.claude-local` (separate config, settings, login and plugins)
   - `ANTHROPIC_BASE_URL` = the Ollama host, `ANTHROPIC_AUTH_TOKEN=ollama`
   - `ANTHROPIC_DEFAULT_OPUS/SONNET/HAIKU_MODEL` = the local model, so background requests don't go to Claude
   - `CLAUDE_CODE_MAX_CONTEXT_TOKENS` = `-ContextTokens`, `CLAUDE_CODE_MAX_OUTPUT_TOKENS=8192`
   - `--strict-mcp-config --mcp-config ~/.claude-local/mcp.json` (only the MCP servers in that file; created empty on first run)
4. Restores all environment variables on exit.

## Gotchas

- If Ollama is already running, it keeps its own context length; quit it first for `-ContextTokens` to reach Ollama.
- `[claude-code:unrecognized_model]` on stderr is harmless.
- The MCP config is a file rather than inline JSON because Windows PowerShell strips the double quotes from JSON passed to programs.
- The function is a simple (non-advanced) function so flags like `-p` reach `claude` instead of PowerShell's common parameters.

## CLAUDE.md per profile

Each profile has its own user-level CLAUDE.md: the user-level file is read from the profile's config folder.
- Default profile: `%USERPROFILE%\.claude\CLAUDE.md`
- claude-local: `%USERPROFILE%\.claude-local\CLAUDE.md`

Project-level files (`CLAUDE.md` / `.claude\` inside a repo) are shared: every profile reads them when run in that repo.

## Adding tools to a profile

- MCP servers: add them under `mcpServers` in `~\.claude-local\mcp.json`. The file is never overwritten, and other MCP sources (user/project `.mcp.json`) are ignored. Example:
  ```json
  {"mcpServers": {"fs": {"command": "npx", "args": ["-y", "@modelcontextprotocol/server-filesystem", "C:\\Users\\cbrid\\OneDrive\\Documents"]}}}
  ```
- Settings, permissions, skills, plugins: put them in `~\.claude-local\` (e.g. `settings.json`, `skills\`).

## Adding another profile

Copy `claude-local` to a new function name and change:
- `CLAUDE_CONFIG_DIR` to a new folder (e.g. `.claude-<name>`)
- default `-Model` and `-ContextTokens`
Each profile then gets its own `mcp.json` in its config folder.

## Useful Ollama commands

- `ollama list` - installed models
- `ollama pull <model>` / `ollama rm <model>`
- `ollama show <model>` - model details, including context length
- `ollama ps` - loaded models
- `ollama launch claude --model <model>` - Ollama's built-in launcher (uses the default Claude config)
