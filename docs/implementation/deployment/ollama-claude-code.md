# Ollama with Claude Code

!!! info "Last checked: 2026-12-03"
    Update this date whenever you check the page against the current code or setup ([rules](../../process/documentation-rules.md#last-checked-note)).

Ollama already runs on the AI server with an open-weight model (currently Qwen3.8-27B). This page shows how to use it with Claude Code in the terminal, while the Claude panel in VS Code keeps using a frontier model (e.g. Opus) through your Claude subscription.

!!! info "Two different approaches"
    This is the setup the server admin provides. Our own approach with vLLM, LiteLLM and personal API keys was not implemented; the plan is kept in the research: [Own server deployment](../../research/ai-coding-setup/11-own-server-deployment.md) and [Own server connection](../../research/ai-coding-setup/12-own-server-connect.md).

## What you need

- **Claude Code** (VS Code extension and `claude` in the terminal), signed in with your subscription.
- **SSH access to the AI server:** user and host name come from the server admin. Never commit them or write them into this documentation.
- **VPN:** the AI server is only reachable through the VPN.
- **SSH client:** included in macOS, Linux and Windows 11.

Nothing has to be changed on the server. Ollama needs version 0.14 or newer (Claude-compatible API) and a model with tool calls; both are given.

## 1. Connect to the VPN

Do this before all other steps.

## 2. Start the SSH tunnel

Ollama only listens on `localhost:11434` on the server. The SSH tunnel forwards a local port to it, so Ollama stays invisible from outside. In a separate terminal:

```bash
ssh -N -L 11435:localhost:11434 <user>@<ai-server>
```

`-N` only opens the tunnel; the window stays open without output, which is correct. Keep it open while you use the server model. The local port `11435` avoids a conflict with a local Ollama on `11434`.

Optional short form in your SSH configuration, then `ssh -N ai-server` is enough:

=== "macOS / Linux"

    `~/.ssh/config`:

    ```text
    Host ai-server
        HostName <ai-server>
        User <user>
        LocalForward 11435 localhost:11434
    ```

=== "Windows"

    `C:\Users\<name>\.ssh\config`:

    ```text
    Host ai-server
        HostName <ai-server>
        User <user>
        LocalForward 11435 localhost:11434
    ```

On macOS and Linux, `ssh -f -N ai-server` runs the tunnel in the background until you stop it with `pkill -f "ssh -f -N ai-server"` (not tested by the team; not available on Windows).

### Check the tunnel

In a second terminal:

=== "macOS / Linux"

    ```bash
    curl http://localhost:11435/api/tags
    ```

=== "Windows"

    ```powershell
    curl.exe http://localhost:11435/api/tags
    ```

The answer lists the models on the server. An empty list or an error means the tunnel is not running or points to the wrong target.

??? example "Current output (December 2026)"
    ```json
    {
      "models": [
        {
          "name": "orcarouter/Qwen3.8-27B-Uncensored:latest",
          "model": "orcarouter/Qwen3.8-27B-Uncensored:latest",
          "modified_at": "2026-09-26T15:29:01.516885667Z",
          "size": 17741860746,
          "digest": "6fac2f98fdf716f292de04c8554681b1e1f3a0d71445e374afebb3433911f705",
          "details": {
            "parent_model": "",
            "format": "gguf",
            "family": "qwen35",
            "families": [
              "qwen35"
            ],
            "parameter_size": "27.3B",
            "quantization_level": "Q4_K_M",
            "context_length": 262144,
            "embedding_length": 5120
          },
          "capabilities": [
            "completion",
            "tools",
            "thinking",
            "vision"
          ]
        }
      ]
    }
    ```

    `name` is the model name for step 3. `tools` means the model supports tool calls, which Claude Code needs. `context_length` is the maximum of the model, not necessarily the value set on the server.

## 3. Create a settings file

=== "macOS / Linux"

    `~/.claude/ollama.json`

=== "Windows"

    `C:\Users\<name>\.claude\ollama.json`

Content:

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://localhost:11435",
    "ANTHROPIC_AUTH_TOKEN": "ollama",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "<model name>",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "<model name>",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "<model name>"
  },
  "model": "<model name>"
}
```

- **`<model name>`:** exactly as in `/api/tags`, including the tag; currently `orcarouter/Qwen3.8-27B-Uncensored:latest`.
- **`ANTHROPIC_BASE_URL`** sends the requests through the tunnel to Ollama instead of Anthropic. **`ANTHROPIC_AUTH_TOKEN`** is a placeholder that Ollama does not check.
- **`ANTHROPIC_DEFAULT_*_MODEL`** points Opus, Sonnet and Haiku to the server model. Claude Code also uses "Haiku" for background tasks, which would fail otherwise.
- **Optional:** `"CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1"` in `env` also stops telemetry and error reports to Anthropic (not tested by the team).

The file only applies to sessions started with it; all other sessions keep using your subscription.

## 4. Start and check

Start the server model in the integrated terminal of VS Code. For the first test, use an empty folder:

=== "macOS / Linux"

    ```bash
    mkdir -p ~/ollama-test && cd ~/ollama-test
    claude --settings ~/.claude/ollama.json
    ```

=== "Windows"

    ```powershell
    New-Item -ItemType Directory -Force "$HOME\ollama-test" | Out-Null; cd "$HOME\ollama-test"
    claude --settings "$HOME\.claude\ollama.json"
    ```

The note that the model is not in the model catalog is not an error: Claude Code then assumes 200,000 tokens of context and summarizes older parts of the conversation when needed. Then check:

1. **`/status`** shows `http://localhost:11435` as Anthropic base URL.
2. **Tool calls:** ask "Create a file hello.py that prints Hello." If the file is created and runs, the model can read and edit files.

Later, start it the same way in your project folder. Optional short command:

=== "macOS / Linux"

    In `~/.zshrc` or `~/.bashrc`:

    ```bash
    alias claude-local='claude --settings ~/.claude/ollama.json'
    ```

=== "Windows"

    In the PowerShell profile (`notepad $PROFILE`); profile scripts need `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`:

    ```powershell
    function claude-local { claude --settings "$HOME\.claude\ollama.json" @args }
    ```

## 5. Both models in the same project

The two sessions only share the files, not the conversation or the plan.

- **Split the tasks:** different files per model; changes to the same file at the same time can overwrite each other.
- **Use Git:** commit often; for stronger separation, one Git worktree per session.
- **Hand over through files:** e.g. Opus writes `PLAN.md`, the server model implements it, Opus reviews the diff.

## Notes

- **Speed:** Claude Code sends about 35,000 tokens of instructions and tool descriptions per step, so the server model is much slower than Opus. The first request also loads the model.
- **Costs:** `API Usage Billing` at the start and the costs shown are Claude Code's estimate with Claude prices. Requests to the AI server cost nothing.
- **No claude.ai connectors** (e.g. Google Drive) in sessions with the server model.
- **Context size:** check the value on the server with `curl http://localhost:11435/api/ps` right after a request (an empty list means the model is unloaded). Currently it is `262144`, more than the 200,000 Claude Code assumes, so nothing needs to be changed. If the admin reduces it (e.g. `OLLAMA_CONTEXT_LENGTH=65536`), Ollama silently cuts longer requests; according to the admin, add `"CLAUDE_CODE_MAX_CONTEXT_TOKENS": "65536"` to `env` (not tested by the team).
- **Whole project on the server model:** `.claude/settings.local.json` in the project folder with the content of `ollama.json` also switches the Claude panel in this workspace. Never commit it, or everyone's panel switches; check that it is in `.gitignore`.

## Problems

| Problem | Solution |
|---|---|
| Connection error in the session | VPN disconnected or tunnel closed: reconnect and start the tunnel again; the Claude panel is not affected |
| `/api/tags` returns an empty list or an error | tunnel not running or wrong target: check the `ssh` command or `~/.ssh/config` |
| Model not found | `<model name>` does not match `/api/tags` exactly, including the tag |
| `/status` does not show `http://localhost:11435` | started without `--settings`, or wrong path to `ollama.json` |
| `bind: Address already in use` | local port taken, e.g. by a local Ollama: use another port and change `ANTHROPIC_BASE_URL` |
| Answers are very slow | expected with about 35,000 tokens per step; the first request also loads the model |

For other problems, contact the server admin.
