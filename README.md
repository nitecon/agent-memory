# agent-memory

> **Deprecated and unsupported:** agent-memory has been superseded by
> [amux](https://github.com/nitecon/amux). All functionality worth retaining has
> migrated to amux. This repository will no longer receive support, maintenance,
> bug fixes, or feature development. Outstanding work and delegated requests are
> closed without further implementation. Use amux for continued development and
> support.
>
> The documentation below is retained for historical reference.

Persistent OKF-native hybrid-search memory for AI coding agents. Durable SQLite
memories are canonical structured concepts; lossless Markdown documents,
indexes, logs, and bundles are virtual handler projections. This provides
selective retrieval, knowledge-graph traversal, cross-project search, and
agent-scoped memories without turning a file tree or Git into the source of
truth.

## Architecture

- **SQLite** -- single-file backing store, portable, zero config
- **OKF-native concepts** -- every durable SQLite memory is canonical structured knowledge; Markdown is a lossless virtual projection, not the source of truth
- **fastembed-rs** -- local embeddings via all-MiniLM-L6-v2 ONNX model (semantic similarity, no API calls)
- **Hybrid ranking** -- BM25 (FTS5) + cosine similarity fused via Reciprocal Rank Fusion (RRF), then re-ordered by a local cross-encoder reranker (fastembed, on by default)
- **MCP server** -- stdio JSON-RPC server for native Claude Code tool integration
- **CLI** -- direct command-line interface for humans, scripts, and AI agents

## OKF-native memory

Every durable memory is an OKF concept stored canonically in SQLite. Its body
is ordinary Markdown-compatible text; normalized metadata, sources,
verification, lifecycle state, typed relationships, extensions, and immutable
revisions live in relational tables. `memory okf` handlers make that state act
like Markdown files and bundles without requiring physical files or Git.

Virtual bundle URIs are `okf+memory://project/<project>`,
`okf+memory://global`, and `okf+memory://unscoped`. They expose writable
`/memories/<uuid>.md` documents plus generated, read-only indexes and a
paginated log. Physical Markdown exists only when explicitly imported or
exported; the database remains canonical.

```bash
# Render and validate a virtual document (no file is created).
memory okf get <uuid> > memory.md
memory okf validate memory.md

# Preview an update, then apply it with compare-and-swap protection.
memory okf put <uuid> --file memory.md --expect-revision 3 --dry-run
memory okf put <uuid> --file memory.md --expect-revision 3

# Browse generated bundle surfaces.
memory okf list 'okf+memory://project/agent-memory' /
memory okf index 'okf+memory://project/agent-memory' --type Reference
memory okf read 'okf+memory://project/agent-memory' /index.md
memory okf log 'okf+memory://project/agent-memory' -k 50

# Audit revisions and traverse typed relationships.
memory okf history <uuid>
memory okf diff <uuid> 2 3
memory okf graph <uuid> --direction both --depth 2 --limit 100

# Optional physical interchange. Dry-run before writing or importing.
memory okf export 'okf+memory://project/agent-memory' ./okf-export --dry-run
memory okf export 'okf+memory://project/agent-memory' ./okf-export
memory okf import ./okf-export --project agent-memory --dry-run
memory okf import ./okf-export --project agent-memory
```

`memory_type` (`user`, `feedback`, `project`, or `reference`) controls
agent-memory behavior and scope conventions. The OKF frontmatter `type` is an
independent, arbitrary concept classification such as `Runbook`, `Decision`,
or `Reference`; changing one does not silently rewrite the other.

Each semantic mutation appends an immutable revision. `--expect-revision`
provides optimistic concurrency: the matching revision updates atomically,
while a stale value fails without mutation. Search indexes title, description,
OKF type, tags, headings, and body, can add bounded one-hop graph neighbors,
downranks stale concepts, and reports verification/trust signals. Deprecated
concepts do not surface in normal search.

Dream reads bounded OKF provenance and graph context. Condensation records a
revision and actor, preserves sources/extensions/relationships, and clears
verification because rewritten content must be re-verified. Contradictions are
kept as review findings rather than silently collapsed.

WorkingContext is deliberately separate transient state. It is never exposed
by OKF documents, bundles, graph traversal, export, Dream candidates, or
gateway envelopes. Attested Computation metadata is parsed and validated only;
agent-memory never executes it or fetches external links.

Recovery is database-first:

- Migrations run atomically. On failure, fix the cause and reopen; the schema
  version and prior data remain unchanged.
- FTS/segment indexes and bundle indexes are derived projections. Reopening an
  older database rebuilds required projections; canonical concepts and
  revisions remain authoritative.
- A stale `--expect-revision` or gateway conflict requires rereading the latest
  document and explicitly reconciling it; no last-writer-wins overwrite occurs.
- Import/export rejects unsafe paths, symlink traversal, oversized/hostile
  documents, secret markers, and an existing export destination. Use
  `--dry-run`, choose a new destination, and treat exports as interchange or
  backup artifacts rather than live state.

## Install

### Linux / macOS

```bash
curl -fsSL https://raw.githubusercontent.com/nitecon/agent-memory/refs/heads/main/install.sh | sudo bash
```

Installs **two** binaries to `/opt/agentic/bin/` (symlinked into `/usr/local/bin/`):

- `memory` — the main CLI + MCP server
- `memory-dream` — offline batch compactor (condense + dedup, see [Dream compactor](#dream-compactor-offline-condensation--dedup) below)

### Windows (PowerShell as Administrator)

```powershell
irm https://raw.githubusercontent.com/nitecon/agent-memory/refs/heads/main/install.ps1 | iex
```

Installs `memory.exe` + `memory-dream.exe` to `%USERPROFILE%\.agentic\bin\` and adds the directory to your PATH.

### From source

This is a Cargo workspace. The default build produces both binaries:

```bash
cargo build --release
# → target/release/memory
# → target/release/memory-dream
```

(Windows adds the `.exe` suffix.)

First `memory` invocation downloads the embedding model (~80MB, cached alongside the database). First `memory-dream --pull` downloads the gemma3 weights (~2GB, same cache directory).

### Release archives

Each release tag produces a single combined archive per platform:

```
agent-memory-linux-x86_64.tar.gz        # memory + memory-dream
agent-memory-linux-aarch64.tar.gz
agent-memory-macos-x86_64.tar.gz
agent-memory-macos-aarch64.tar.gz
agent-memory-windows-x86_64.zip
```

Asset filenames are intentionally tag-less so an older binary can resolve the download URL for any future release — `memory update` works across version jumps without knowing the new tag ahead of time.

Archive size is ~70MB (candle + tokenizers add weight to `memory-dream`). The model weights are **not** shipped in the archive — they're downloaded on demand via `memory-dream --pull`. Users who never run `memory-dream` pay the ~28MB of disk it takes up but incur zero cognitive overhead; `memory update` force-bundles both binaries on every upgrade so install and updater logic stay symmetric.

## Database location

The database path is resolved in this order:

| Priority | Condition | Path |
|----------|-----------|------|
| 1 | `AGENT_MEMORY_DIR` env var is set | `$AGENT_MEMORY_DIR/memory.db` |
| 2 | `~/.agentic/memory.db` exists | `~/.agentic/memory.db` (user-local) |
| 3 | writable `/opt/agentic/memory.db` exists (Linux/macOS) | `/opt/agentic/memory.db` (legacy shared DB) |
| 4 | Default | `~/.agentic/memory.db` |

The model cache and any auxiliary data are stored alongside the database in the same directory.

Fresh installs default to the user-writable `~/.agentic/` directory so first-run model downloads and database writes do not depend on `/opt` permissions. Existing shared Linux/macOS installs that already have a writable `/opt/agentic/memory.db` continue to use that database. Set `AGENT_MEMORY_DIR` when you need an explicit shared or test data directory.

## Recommended usage: CLI-first

Calling the `memory` binary directly is the recommended approach. It is just as fast as MCP mode and avoids the overhead of running a persistent server process. The fastest way to teach your agent to use it is the `memory setup` command, which wires up to three complementary layers:

- **Hooks — automatic per-turn RAG injection (new, recommended).** `memory setup hooks` attaches to each agent CLI's per-turn hook (Claude `UserPromptSubmit`, Gemini `BeforeAgent`, Codex `UserPromptSubmit`) so relevant memory is retrieved and injected into context **automatically, every turn — without the agent deciding to look anything up.** This is the improved successor to asking the model, via a rule, to remember to run `memory context` itself.
- **Rules — the `<memory-rules>` block.** Injected into your agent rule files (CLAUDE.md, GEMINI.md, AGENTS.md). Now that hooks deliver pre-task recall automatically, the block is slimmed down: it no longer carries the "run `memory context` first" rule and instead focuses on post-action saving (scope classification) and the memory quality gate.
- **Skill.** A Claude Code skill (~100-token description) that auto-advertises the CLI to every session.

Run `memory setup` with no arguments for an interactive checklist, or target a single layer (`memory setup hooks`, `memory setup rules`, `memory setup skill`).

### WorkingContext handoff

WorkingContext is transient per-project handoff state. `memory context` renders
the current project's WorkingContext before ranked memories; durable lessons
still belong in `memory store`.

```bash
# Read the current handoff; absent state is present="false".
memory working get

# Replace the handoff. Use "-" for multiline stdin.
memory working set "Current state and exact next step"
memory working set - < handoff.md

# Preserve the handoff and add the next numbered amendment.
memory working append "Tests now pass; next step is release validation"
memory working append - < update.md

# Delete the handoff when the project thread completes.
memory working clear
```

`working append` preserves the existing body and adds `## Ammendment N` plus
the supplied text after a blank-line divider. It starts at 1 and advances from
the highest existing numbered amendment. WorkingContext is project-only,
rejects `__global__`, and is capped at 65,536 characters so every future
`memory context` call stays bounded.
Project-wide `memory move --from X --to Y` transfers the handoff to `Y`;
moving to an empty target clears it. `memory copy` does not duplicate
WorkingContext, and `memory projects` lists durable-memory projects only.

### Project memory gateway exchange

`memory push` and `memory pull` exchange durable memories with the agent
gateway. By default they operate on the current project ident only; scoped mode
still excludes global memories (`__global__`), unscoped memories, and
WorkingContext.

Use `--all` when syncing a whole local store. `memory push --all` walks every
local durable-memory project ident reported by `memory projects`, including the
reserved `__global__` ident. `memory pull --all` asks the gateway for remote
memory project idents before pulling, so it can import projects that do not
exist locally yet; remote `__global__` is included when present. WorkingContext
never participates in scoped or all-scope gateway exchange.

Gateway origin metadata belongs in `GatewayMemory.provenance`
(`source_agent_id`, `source_machine_id`, `source_os`, `source_arch`,
`source_system`, `pushed_at`). Do not add hostnames, OS names, or
client-origin labels to normal memory tags; tags remain content and domain
labels.

Configure the gateway once with either `memory setup gateway` or the equivalent
`agent-tools setup gateway`. Both commands write the shared
`~/.agentic/agent-tools/gateway.conf` file that `memory push` and
`memory pull` read.

When a gateway URL and API key are configured, `memory store` automatically
syncs project-scoped durable memories by pushing pending local changes and then
pulling remote changes. The automatic sync is best-effort: the memory remains
saved locally if the gateway is unavailable, and the command emits a retry hint.
Disable it by setting `AGENT_MEMORY_GATEWAY_AUTO_SYNC=false` in the shared
gateway config; `memory setup gateway` prompts for this setting.

OKF-aware exchange is an additive, explicitly capability-gated contract. Set
`AGENT_MEMORY_GATEWAY_OKF=true` (or `MEMORY_GATEWAY_OKF=true`) only when the
gateway accepts the versioned `okf-markdown` envelope. Capable pushes carry the
canonical text, revision, semantic hash, and unknown envelope extensions while
retaining the legacy body and `content_hash`. With the flag absent or false,
the wire payload and conflict/tombstone behavior are unchanged. New clients
accept legacy records without an envelope, and unknown envelope fields survive
pull/no-op/push cycles.

Environment variables still override the shared file when set:

```bash
export AGENT_MEMORY_GATEWAY_URL="https://gateway.example"
export AGENT_MEMORY_GATEWAY_API_KEY="..."
export AGENT_MEMORY_GATEWAY_AUTO_SYNC="false" # optional opt-out
export AGENT_MEMORY_GATEWAY_OKF="true"         # optional; capable gateways only

# Fallback names also work:
export AGENT_GATEWAY_URL="https://gateway.example"
export AGENT_GATEWAY_API_KEY="..."

# agent-tools-compatible names also work:
export GATEWAY_URL="https://gateway.example"
export GATEWAY_API_KEY="..."
```

```bash
# Local, read-only preview of project memories that would be uploaded.
memory push status

# Local, read-only preview across all local durable-memory project idents.
memory push --all status

# Upload pending project memories. Successful created/updated/linked results
# record gateway IDs and server revisions locally.
memory push

# Upload pending durable memories for every local project ident, including
# __global__. WorkingContext is still excluded.
memory push --all

# Gateway-backed preview of remote project-memory diffs.
memory pull status

# Gateway-backed preview across gateway-discovered remote project idents.
memory pull --all status

# Import/link/update non-conflicting remote project memories. Conflicts are
# reported without overwriting local content.
memory pull

# Import/link/update non-conflicting remote memories for every gateway-discovered
# project ident, including projects not present in the local database.
memory pull --all
```

Push status is local and read-only in both scoped and `--all` modes; with
`--all` it aggregates candidates by local durable-memory project ident. Pull
status contacts the gateway in both modes; with `--all` it first discovers
remote project idents, then prints each per-project plan without writing local
memory rows, sync metadata, or pull cursors.

Sync mappings, pending deletes and pull cursors are bound to the normalized
gateway endpoint on first synchronization. A different endpoint requires a
separate memory database; the client refuses to reuse existing state there.
It does not change the configured gateway URL.

For stale IDs and revision conflicts, the client reads every remote page before
attempting one verified retry. A confirmed absent counterpart can be recreated.
A divergent revision can be rebased when remote content matches the last
acknowledged content or the desired body. An older remote revision can also be
advanced when its body, type and tags exactly match retained local history.
Unseen remote content stays in
conflict; remote tombstones are never resurrected by recovery. With OKF enabled,
semantic hashes must also match before rebasing. Recovery preserves local
content, raw content and immutable history.

A retained local memory can still be read after its gateway identity is
tombstoned (for example after Dream supersedes it). Content edits and OKF
replacements of a known tombstoned identity fail before changing the local
row, even with auto-sync disabled. Push status reports these active local
copies as `blocked_tombstone`, with a separate `blocked` count; they are never
sent as updates or counted as synchronized skips or rejections. They are
normal after a pulled deletion, so `memory push` and `memory push --all` still
exit successfully and continue to the next project. Store auto-sync continues
to push healthy rows and reports `push_blocked` separately.

To recover guidance intentionally, including edits saved locally by an older
client, inspect `memory get <id>`, then use the existing copy command:

```bash
memory copy --id <id> --to <original-project>
# Use the new_id returned by copy, which has a fresh local/gateway identity.
memory update <new_id> --content "recovered guidance"
memory push
```

The original content, raw content, revision history and tombstone mapping stay
intact. Retrying push on the original ID cannot restore it. Pull never relinks
a retained tombstoned row to a live record by content hash or silently clears
its tombstone; conflicting live records require deliberate recovery.

Global memories use the authorized `global` legacy wire type. Local reference
semantics remain intact, including in the optional OKF envelope and existing
local rows reconciled by pull.

Push outcomes are `created`, `updated`, `linked`, `conflict`, or `rejected`.
Pull outcomes are `import`, `update`, `link`, `tombstone`, `conflict`,
`skipped`, or `rejected`. Semantic near-duplicates are not silently merged
during pull; use the dream/consolidation flow after import when memories need
curation.

### Auto-install the agent protocol

`memory setup` is now a small subcommand family:

| Command | Behavior |
|---------|----------|
| `memory setup` | Interactive checklist: shows the install state of each component (gateway, rules, skill, plus the opt-in hooks) and lets you pick which to (re)install |
| `memory setup rules [flags]` | Inject the `<memory-rules>` block into known agent rule files (CLAUDE.md, GEMINI.md, AGENTS.md) |
| `memory setup rules --remove` | Strip the `<memory-rules>` block and reverse every paired native-memory-disable write (Claude `autoMemoryEnabled`, Gemini `excludeTools: save_memory`, Codex `[features] memories`) |
| `memory setup skill [flags]` | Install `SKILL.md` under **every** known agent frontend — `~/.claude/skills/agent-memory/` (Claude Code, tool-native) and `~/.agents/skills/agent-memory/` (cross-agent alias read by Gemini CLI and Codex) — so each session auto-loads a ~100-token description that nudges the model toward the CLI |
| `memory setup skill --remove` | Delete the installed `SKILL.md` from every known target. Missing files are silently skipped — parity with `setup rules --remove` |
| `memory setup hooks [flags]` | **Opt-in (POC).** Wire automatic per-turn RAG injection into each agent CLI's hook system so relevant memory is injected without the agent calling `memory context` itself. Installs a shared bridge script and registers it per agent. NOT part of `setup all` |
| `memory setup hooks --remove` | Strip our hook entries from every detected agent and delete the shared bridge script |
| `memory setup all [-y]` | Run gateway → rules → skill non-interactively (use `-y` / `--yes` to skip confirmation). Rules land before skill so a human reading a freshly-updated CLAUDE.md sees the new rules ahead of the model discovering the skill. Hooks are **not** included — they remain opt-in |

```bash
# Bare invocation: interactive checklist (gateway + rules + skill, plus the
# opt-in hooks component as a 4th choice).
memory setup

# Rules only — detects ~/.claude/CLAUDE.md, ~/.gemini/GEMINI.md,
# ~/.codex/AGENTS.md, ~/.config/codex/AGENTS.md.
memory setup rules               # detect + prompt
memory setup rules --all         # update every detected file
memory setup rules --target ~/.claude/CLAUDE.md
memory setup rules --dry-run     # preview, don't write
memory setup rules --print       # emit just the <memory-rules> block
memory setup rules --all --remove  # uninstall: strip block + reverse every native-memory-disable write

# Skill only — installs SKILL.md to every known frontend:
#   ~/.claude/skills/agent-memory/SKILL.md   (Claude Code, tool-native)
#   ~/.agents/skills/agent-memory/SKILL.md   (cross-agent — Gemini CLI + Codex)
memory setup skill
memory setup skill --dry-run
memory setup skill --print
memory setup skill --remove     # uninstall: delete SKILL.md from every target

# Hooks only — automatic per-turn injection (opt-in POC; not in `setup all`):
memory setup hooks
memory setup hooks --dry-run    # show intended actions, write nothing
memory setup hooks --print      # emit just the bridge script to stdout
memory setup hooks --remove     # uninstall: strip hook entries + delete script

# Everything except hooks, scripted (hooks stay opt-in).
memory setup all --yes
```

`memory setup rules` writes a `<memory-rules>…</memory-rules>` block (loose-XML markers so it is easy to locate and update) and saves a `.bak` sibling before each modification. Re-running replaces the block in place — your agent rule files never accumulate duplicates. If the companion [`agent-tools setup rules`](https://github.com/nitecon/agent-tools) block (`<agent-tools-rules>…</agent-tools-rules>`) is already present in the file, the memory block is inserted directly after it so the two protocols stay grouped at the top; otherwise it is prepended.

**Interaction with native agent memory.** The installed rules block directs the agent to route every memory operation through the `memory` CLI, so leaving each tool's built-in memory system enabled would cause the agent to write into both the tool's native memory surface and this tool's SQLite store simultaneously — silent duplication the rules block is specifically designed to avoid. For every supported frontend, `memory setup rules` also merges the matching native-memory-disable setting; `--remove` reverses each merge by deleting (not forcing) the key so prior state is restored.

| Agent  | Target file                 | Change on install                                         |
|--------|-----------------------------|-----------------------------------------------------------|
| Claude | `~/.claude/settings.json`   | set `"autoMemoryEnabled": false` (also `./.claude/settings.json` for project-scope `CLAUDE.md`) |
| Gemini | `~/.gemini/settings.json`   | append `"save_memory"` to `excludeTools` (disables Gemini's built-in memory tool) |
| Codex  | `$CODEX_HOME/config.toml` (or `~/.codex/`, then `~/.config/codex/`) | set `[features] memories = false` (disables the Chronicle memory feature) |

All three merges are conservative: unrelated keys, tables, and array entries are preserved; corrupt input fails loudly instead of being overwritten; re-runs are no-ops once the target state is reached. Writes are atomic (`.new` + rename) so a crash mid-write cannot leave a half-serialized file behind.

`memory setup skill` writes the same SKILL.md byte-for-byte to every known agent frontend — `~/.claude/skills/agent-memory/SKILL.md` (Claude Code, tool-native) and `~/.agents/skills/agent-memory/SKILL.md` (the cross-agent alias read by both Gemini CLI and Codex). All frontends honor the same YAML frontmatter + Markdown body; Gemini and Codex silently ignore the Claude-specific `allowed-tools` key. The frontmatter `description` is always loaded into sessions (~100 tokens), pulling the model toward `memory context` at task start and `memory store` at task end. The full body only loads on demand when the skill is picked. Install is unconditional — no auto-detection of whether each agent is installed — because running `memory setup skill` is itself the opt-in signal. Re-runs write a `.bak` sidecar then overwrite, so the command is idempotent. The legacy `~/.gemini/skills/agent-memory/SKILL.md` path (written by v1.4.0/v1.4.1) is scrubbed on every install and `--remove` so no stale copy lingers.

### Hooks (automatic per-turn injection)

Running `memory hook --agent claude` directly in a terminal returns the current
project's WorkingContext in a `hookSpecificOutput` JSON envelope without waiting
for stdin. Empty redirected stdin has the same behavior. This path does not load
the embedding model; a detected project without a handoff returns a
`present="false"` WorkingContext marker. Nonempty piped hook JSON continues to
select prompt-based memory retrieval.
Each emitted hook result ends with a hint to use `memory working append "..."`
for follow-up notes, decisions, and next steps for future agents continuing the
current task.

> **Status: opt-in POC.** `memory setup hooks` is deliberately **not** part of `memory setup all`; you must request it explicitly (or pick it as the 4th option in the interactive `memory setup` checklist).

Where `memory setup rules` *tells* the agent to call `memory context` itself, `memory setup hooks` wires each agent CLI's per-turn hook system to inject relevant memory **automatically** — no model-initiated tool call required. It registers the binary hook command once per detected agent:

| Agent  | Hook event         | Config file                                                        | Timeout |
|--------|--------------------|--------------------------------------------------------------------|---------|
| Claude | `UserPromptSubmit` | `~/.claude/settings.json`                                          | 10 s    |
| Gemini | `BeforeAgent`      | `~/.gemini/settings.json`                                          | 10000 ms |
| Codex  | `UserPromptSubmit` | `$CODEX_HOME/config.toml` (or `~/.codex/`, then `~/.config/codex/`) | (none)  |

The installed command is `memory hook --agent <agent>`. On every turn the agent passes its hook JSON payload on stdin; the command extracts the prompt and emits a `hookSpecificOutput` envelope containing the latest WorkingContext (including every appended amendment) followed by prompt-relevant memories and a handoff hint. If prompt retrieval fails, it falls back to WorkingContext. Invalid payloads or missing prompts emit nothing and exit 0. Set `AGENT_MEMORY_HOOK=off` to disable injection; `--limit` controls the memory result count (default 5).

Agent detection reuses the same logic as `memory setup rules`, so both commands agree on which agents are present and where their config lives (including `CODEX_HOME` / XDG precedence). All merges are conservative and idempotent: unrelated keys, events, and the user's own hooks are preserved; corrupt input fails loudly; re-runs replace our entry in place rather than accumulating duplicates; writes are atomic. `memory setup hooks --remove` strips only our marker-matching entries, collapses any emptied parents, and deletes the shared script.

**Relationship to the rules block.** Because hooks deliver pre-task recall automatically, the `<memory-rules>` block no longer carries the mandatory "run `memory context` first" rule — it now just notes that recall is automatic and points at `memory search` / `memory get` for deeper lookups. Post-action saving (the scope-classification rule) stays rule-driven for now: the hook injects, but the agent still decides what is worth storing.

**Gateway-aware save directive.** The `<memory-rules>` block is gateway-aware, decided **programmatically at runtime from config presence** — no env var or manual flag to set. When an agent-tools gateway is configured (`memory setup gateway`), the block omits the post-action save directive (Rule B — scope classification — plus the memory quality gate) because the gateway's `tasks done` reminder owns the save nudge. When no gateway is configured, the block keeps Rule B as the fallback save rule. Re-running `memory setup rules` after configuring (or removing) a gateway updates the block accordingly.

```bash
memory setup hooks --print     # inspect the exact bridge script before installing
```

### Upgrading from an older install

The `<memory-rules>` block evolves with each release — older installs carry the now-removed "run `memory context` first" rule that the per-turn hook has replaced. When you update the `memory` binary, re-run setup so your agent files and hooks pick up the new behavior:

```bash
memory setup rules --all   # replace the old block in place — drops the stale Rule A automatically
memory setup hooks         # enable (or refresh) automatic per-turn injection
```

`memory setup rules` replaces the block between its markers, so re-running it removes the old rules and writes the current slimmed block — your rule files never accumulate stale or duplicate copies (a `.bak` sibling is written first). `memory setup hooks` is idempotent too: it refreshes the bridge script and only rewrites a config entry that actually changed. To back the experiment out entirely, reverse both: `memory setup hooks --remove` then `memory setup rules --all --remove`.

### Manual install (or inspect the live block)

The exact `<memory-rules>` block evolves with the CLI surface, so this README no longer inlines a copy that can drift out of date. To see — or hand-paste — the current block, print it straight from the binary:

```bash
memory setup rules --print     # emit the live <memory-rules> block to stdout
```

Add that output to your global `CLAUDE.md`, `GEMINI.md`, or equivalent agent instructions. Prefer `memory setup rules` over hand-pasting — it injects the same block between locatable markers and re-runs replace it in place, so your rule files never accumulate duplicate or stale copies.

## MCP server (optional)

If you prefer MCP integration, register the server:

```bash
claude mcp add agent-memory -- /opt/agentic/bin/memory serve
```

Or add manually to `~/.claude.json`:

```json
{
  "mcpServers": {
    "agent-memory": {
      "type": "stdio",
      "command": "/opt/agentic/bin/memory",
      "args": ["serve"]
    }
  }
}
```

This gives Claude Code thirteen native tools: `memory_store`, `memory_search`, `memory_recall`, `memory_forget`, `memory_prune`, `memory_context`, `memory_get`, `memory_projects`, `memory_move`, `memory_copy`, `memory_working_get`, `memory_working_set`, `memory_working_clear`.

### Skills (optional)

Copy the skill directories to your Claude Code skills location:

```bash
# Personal skills (available in all projects)
cp -r skills/remember ~/.claude/skills/remember
cp -r skills/recall ~/.claude/skills/recall
```

This enables `/remember` and `/recall` slash commands.

## CLI reference

```bash
# Store a memory (project auto-detected from cwd's git remote)
memory store "User prefers terse responses" --tags "preference" -m feedback

# Store a universal preference (applies across every repo, 1.25× retrieval boost)
memory store "User never wants PRs opened unless explicitly asked" \
  -m feedback --scope global --tags "workflow,pr"

# Hybrid search (BM25 + vector); cwd project is boosted
memory search "how does testing work"

# Fetch full content for specific hits (two-stage retrieval)
# Short 8-char prefix is fine — resolves via `resolve_id_prefix`.
memory get 4c82c482
memory get <uuid> <uuid>

# Filter by project/agent/tags
memory recall --project myapp --memory-type feedback

# Task-relevant context
memory context "refactoring the auth middleware" -k 5

# Hard filter vs boost
memory search "storage" --only "github.com/acme/infra.git"   # only this project
memory search "storage" --no-project-boost                    # flat ranking, no boost

# Delete by ID (short prefix supported) or by search
memory forget --id 4c82c482
memory forget --query "outdated preference"

# Clean up stale memories
memory prune --max-age-days 90 --dry-run
memory prune --max-age-days 90

# List all memories
memory list -k 50 --project myapp

# List distinct project idents (great for spotting alias mismatches)
memory projects

# Exchange durable project memories with the agent gateway
memory push status
memory push --all status
memory push
memory push --all
memory pull status
memory pull --all status
memory pull
memory pull --all

# Migrate memories from a legacy project name to the canonical git-remote ident
memory move --from "trading-platform-sre" --to "github.com/nitecon/SRE.git" --dry-run
memory move --from "trading-platform-sre" --to "github.com/nitecon/SRE.git"

# Reassign a single memory by ID (pass --to "" to clear the project tag)
memory move --id <uuid> --to "github.com/nitecon/SRE.git"
memory move --id <uuid> --to ""

# Duplicate memories under a new project ident (preserves content + embedding)
memory copy --from "github.com/acme/mono.git" --to "github.com/acme/split.git"
memory copy --id <uuid> --to "github.com/acme/mirror.git"

# Check for updates and install the latest version
memory update

# Setup family — interactive checklist + per-component subcommands
memory setup                              # interactive: pick rules and/or skill
memory setup rules                        # rules only: detect + prompt
memory setup rules --all                  # rules: update every detected file
memory setup rules --target ~/.claude/CLAUDE.md
memory setup rules --dry-run              # rules: preview, don't write
memory setup rules --print                # rules: print <memory-rules> block
memory setup rules --all --remove         # rules: strip block + reverse every native-memory-disable write
memory setup skill                        # install SKILL.md under Claude + cross-agent (~/.agents) skill dirs
memory setup skill --dry-run              # skill: preview SKILL.md
memory setup skill --print                # skill: print SKILL.md to stdout
memory setup skill --remove               # skill: delete SKILL.md from every target
memory setup hooks                         # hooks (opt-in POC): wire automatic per-turn injection
memory setup hooks --print                # hooks: print the bridge script to stdout
memory setup hooks --remove               # hooks: strip entries + delete bridge script
memory setup all --yes                    # gateway → rules → skill, non-interactive (hooks excluded)
```

## Project & global scope tiers

`store`, `search`, and `context` derive the current project identifier from the working directory's git remote and reduce it to the repository shortname (e.g. `git@github.com:nitecon/eventic.git` → `eventic`). The resolver reads `.git/config` directly, including worktree metadata and the current branch's configured upstream remote, before falling back to `git remote get-url origin`. SSH and HTTPS for the same repo produce the same ident. Non-git directories fall back to the directory basename. New memories are auto-tagged with this project unless you pass `--project` explicitly, `--no-project`, or `--scope global`.

Shortname is deliberate so auto-derived idents match the hand-written shortnames most agents already use. The trade-off is that two repos with the same basename across different orgs will collide; in that case, tag them explicitly with `--project`.

Retrieval applies two independent score boosts:

| Scope | Boost | Meaning |
|-------|-------|---------|
| Current project (`project == cwd`) | **1.5×** | Local context — highest priority |
| Global (`project == "__global__"`) | **1.25×** | Universal user preferences — surface in every repo |
| Other project | 1.0× | Cross-project prior art; flagged via the `hint` field |

A single `context` or `search` call returns hits from all three tiers; the response's `cross_project_count`, `global_scope_count`, and `hint` fields tell models how to weigh them. Strong cross-project matches can still out-rank weak current-project hits — the boosts tilt ties without hard-filtering prior art.

### Global scope

Global-scoped memories are stored under the reserved sentinel project ident `__global__`. Users opt in with `--scope global` on `memory store`:

```bash
memory store "Never open a PR unless explicitly asked" \
  -m feedback --scope global --tags "workflow,pr"
```

The sentinel is reserved: passing `--project __global__` directly (or `memory move --to __global__`) is rejected with a clear error pointing users to `--scope global`. This keeps the sentinel load-bearing for retrieval behavior rather than a string users can accidentally collide into. When you run `memory projects`, `__global__` shows up as its own row so you can see how many universal preferences are on file.

### Search flags

| Flag | Behavior |
|------|----------|
| (none) | Boost cwd project (1.5×) **and** global sentinel (1.25×); cross-project results still surface |
| `-p <ident>` | Boost this project (1.5×) instead of cwd; global boost unchanged |
| `--only <ident>` | Hard filter: only return memories with this project |
| `--no-project-boost` | Flat ranking; disables **both** boosts |

### Store flags

| Flag | Behavior |
|------|----------|
| (none) | Project scope; `project` auto-detected from cwd |
| `--scope project` | Explicit project scope; suppresses the reflection hint even on `user`/`feedback` stores |
| `--scope global` | Global scope; stores under the `__global__` sentinel |
| `--project <ident>` | Override the project ident (must NOT equal `__global__`) |
| `--no-project` | Store with no project tag (skips cwd auto-detect) |

## Migrating project idents

If memories were stored under a legacy project name (e.g. a logical label like `trading-platform-sre`) but the cwd-resolver now returns the canonical git-remote ident (e.g. `github.com/nitecon/SRE.git`), search will treat them as cross-project and the `hint` field will undersell their relevance. Fix it by consolidating idents:

```bash
# 1. Inspect the distinct project idents in the database
memory projects

# 2. Preview the affected memories before writing
memory move --from "trading-platform-sre" --to "github.com/nitecon/SRE.git" --dry-run

# 3. Apply the rename
memory move --from "trading-platform-sre" --to "github.com/nitecon/SRE.git"
```

Use `memory copy` instead of `memory move` when you want the memory available under *both* idents — for example, when a shared memory applies to two forks of the same codebase. Copies keep the original content, tags, and cached embedding; only the project ident, UUID, and timestamps differ.

## Output format (light-XML)

All commands emit **light-XML** — grouped section tags with numbered content lines. No JSON. The shape is compact on purpose: tags give the agent a structural signal while the payload stays plain lines so token overhead is minimal.

Content bodies are **not** entity-escaped. Angle brackets, ampersands, and quotes pass through raw so guidance text like `` `memory get <id>` `` renders readably instead of as `&lt;id&gt;`. The only escape is `"` → `&quot;` inside attribute values (needed so the `"..."` delimiter isn't broken).

### `context` / `search` / `recall`

```
<project_memories>
1. PRs required by CodingGuidelines.md [git,standards] (ID:4c82c482)
2. Follow docs/CodingGuidelines.md for PRs [git,standards] (ID:772fd580)
</project_memories>
<general_knowledge>
1. User avoids PRs unless required [git,standards] (ID:372bd79d)
</general_knowledge>
<other_projects>
1. colorithmic: k-means Euclidean beats OKLab on OPT [quantization] (ID:23d0142a)
</other_projects>
<hint>2 of 4 results are global-scope preferences (apply across all projects). Treat them as directives, not suggestions.</hint>
<usage>IDs are 8-char prefixes. Use `memory get <id>` for full content. Sections: project_memories=current repo, general_knowledge=user-wide directives, other_projects=prior art.</usage>
```

- `<project_memories>` — hits tagged with the current (cwd-derived) project.
- `<general_knowledge>` — hits tagged with the `__global__` sentinel (universal preferences, 1.25× boost).
- `<other_projects>` — hits from other projects, prefixed with the originating project ident. Treat as prior art.
- `<hint>` — reflection / directive prompt. Only emitted when it has something to say.
- `<usage>` — static legend documenting short-ID semantics and section meanings. Emitted unconditionally on every multi-memory read (`context`, `search`, `recall`, `list`) — including zero-result runs — so cold callers always have the key in reach. Positioned at the bottom so structured data comes first.

Empty sections are elided. A query with zero global-scope hits during a scoped retrieval triggers a reflection-style `<hint>` nudging the agent to confirm no universal preference applies before acting.

### Mutations (`store` / `move` / `copy` / `forget` / `prune`)

Single self-closing `<result>` line:

```
<result status="stored" id="a4936eff" scope="global" project="__global__"/>
<result status="forgot" id="a4936eff"/>
<result status="forgot" count="3"/>
<result status="no_matches"/>
<result status="pruned" count="7"/>
<result status="dry_run" count="7"/>
<result status="moved" id="a4936eff" to_project="github.com/acme/split.git"/>
```

`memory store` with memory type `user` or `feedback` and no explicit `--scope` gets one additional `<hint>…</hint>` line reminding the caller to reclassify to global if the memory applies across repos.

### `memory get`

```
<memory id="a4936eff" project="agent-memory" type="feedback" tags="workflow,pr">
User never wants PRs opened unless they explicitly ask.
</memory>
```

Full content is emitted verbatim as element text (XML-escaped). IDs are shown as 8-char short prefixes everywhere — full UUIDs still work as input.

### Short-ID resolution

Every command that takes an `<id>` accepts any prefix of 4 or more hex characters. `memory get 4c82c482` expands to the full UUID when unique. When two memories share the same prefix, an `<ambiguous>` block lists the candidates:

```
<ambiguous prefix="4c82c482">
1. 4c82c482-c081-4937... [colorithmic,milestone]: colorithmic v1.0.0 milestone 2026-04-20...
2. 4c82c482-d7f2-4a18... [agent-memory,schema]: Schema v3 migration design notes...
Reply with 1..2, or re-run with a longer prefix.
</ambiguous>
```

The fast-path full-UUID lookup still works — prefix resolution is additive.

### `memory list` / `memory projects`

Plain light-XML blocks optimized for readability:

```
<memories count="2">
1.*(feedback) agent-memory [workflow,pr] (ID:a4936eff): User never wants PRs opened unless they explicitly ask.
2. (user) colorithmic [setup] (ID:b12c3d4e): Prefer k-means Euclidean over OKLab for OPT quantization.
</memories>
<usage>IDs are 8-char prefixes. Use `memory get <id>` for full content. Sections: project_memories=current repo, general_knowledge=user-wide directives, other_projects=prior art.</usage>
```

```
<projects count="3">
*agent-memory (42)
 colorithmic (7)
 __global__ (3)
</projects>
```

A leading `*` marks the current cwd-derived project. An empty list collapses to a self-closing `<memories count="0"/>` or `<projects count="0"/>`. `memory list` also emits the `<usage>` legend (it's a multi-memory read); `memory projects` does not (it's a utility listing of idents, not a memory read).

## Auto-update

The binary checks for new releases on GitHub once per hour (at most) during normal CLI usage. If a newer version is found, it downloads and replaces the binary automatically. The update check is non-blocking — failures are logged to stderr and never interrupt normal operation.

To disable auto-updates, set the environment variable:

```bash
export AGENT_MEMORY_NO_UPDATE=1
```

You can also trigger an update manually at any time with `memory update`.

`memory update` fetches the combined release archive and atomically swaps **both** binaries (`memory` + `memory-dream`) in place. If `memory-dream` wasn't previously installed, the updater force-bundles it on the next upgrade — users who never run the compactor pay ~28MB of disk but no cognitive overhead.

Linux release binaries target a maximum of glibc 2.36, covering Debian 12,
Ubuntu 22.04, and newer compatible distributions. The release pipeline checks
both executables' imported GLIBC symbol versions before publishing them.

If an older release installed a binary that cannot start because its GLIBC
requirement is newer than the host, `memory update` cannot repair itself. Use
the shell installer, which does not execute the broken binary and replaces both
executables from the latest compatible release. It validates both downloaded
binaries on the host before replacing either installed executable:

```bash
curl -fsSL https://raw.githubusercontent.com/nitecon/agent-memory/main/install.sh | sudo bash
```

## Dream compactor (offline condensation + dedup)

`memory-dream` is a one-shot batch utility that walks your memory DB. Each pass runs three stages in order:

1. **Stage 0 — project review** (the primary cross-memory consolidation path). Every memory in a project is sent to the model as a single message and the model returns a structured decision per memory: `keep`, `drop` (e.g. reconstructable from `git log`), `merge_into:<id>` (fold this memory's facts into another), `supersede_by:{content, tags?}` (replace a cluster with one canonical entry), or `extract:{content, tags?}` (drop the framing, retain a buried note as a new memory). Because it sees the whole project at once, it catches paraphrased duplicates that share no vocabulary.
2. **Stage A — cosine dedup** over the Stage 0 survivors. Near-identical memories are matched by cosine similarity on the embeddings; the older of a duplicate pair gets a `superseded_by` pointer to the newer one. Default reads filter superseded rows out, so they stay in the DB for audit but never surface in search / context / list. This is a cheap secondary signal that catches byte-identical inserts without a model round-trip.
3. **Stage B — per-memory condense**. Surviving verbose memories are condensed into a shorter factual claim using an in-process gemma3 model (via `candle`). The original text is preserved in a new `content_raw` column so nothing is lost — condensed text replaces `content`, raw text lives alongside.

It's never a daemon. Each invocation loads the model, processes the DB, and exits. A nonblocking lock beside the database guarantees that only one pass runs at a time; a concurrent invocation exits successfully with `<result status="dream_skipped" reason="already_running"/>`. Run it however you like: cron, `launchd`, Windows Task Scheduler, or just manually after a heavy session.

### First-time setup

The default model `gemma3` (`google/gemma-3-1b-it`) is **gated** on HuggingFace — you must accept its license and supply an access token before `--pull` will succeed.

```bash
# 1. Visit https://huggingface.co/google/gemma-3-1b-it and accept the license.
# 2. Create an access token at https://huggingface.co/settings/tokens.
# 3. Export the token (HF_TOKEN or HUGGING_FACE_HUB_TOKEN both work).
export HF_TOKEN=hf_xxx_your_token_xxx

# 4. Download. ~2GB, cached under $AGENT_MEMORY_DIR/models/gemma3/.
#    Resume-safe: interrupt with Ctrl-C and re-run to continue from the
#    same byte offset. Idempotent: subsequent runs with all files present
#    exit with `<result status="pull_skipped"/>` and no network activity.
memory-dream --pull
```

`--pull` verifies the SHA-256 of every downloaded file against the hash HuggingFace advertises (the LFS-pointer digest). On a checksum mismatch — including a previously-cached file that fails verification on a later run — the corrupt file is deleted and re-downloaded. When HuggingFace advertises no usable hash for a file, that file emits `<result status="checksum_skipped"/>` and the pull continues.

Without a token, `memory-dream --pull` emits `<result status="auth_required" .../>` and the three-step remediation above, then exits non-zero.

### Smoke-testing the pull pipeline (no auth required)

For CI and contributors without an HF token, two short-names resolve to ungated repos so the download plumbing can be exercised end-to-end without credentials:

- `smollm` → `HuggingFaceTB/SmolLM-135M-Instruct` (~300MB) — the lightweight laptop-CPU / CI smoke model.
- `tinyllama` → `TinyLlama/TinyLlama-1.1B-Chat-v1.0` (~2GB) — a higher-quality smoke model when 135M is too small.

```bash
export AGENT_MEMORY_DIR=/tmp/dream-smoke
memory-dream --pull --model smollm     # or: --model tinyllama
```

Neither is wired into the condenser — they exist solely to validate the pull flow. Real condensation still requires `gemma3`.

### Regular use

```bash
# Preview: walk the DB and report what would change. No writes.
memory-dream --dry-run

# Apply: full pass. Per-memory BEGIN IMMEDIATE transactions serialize
# with any concurrent `memory store` writes.
memory-dream

# Cap the entire pass (across all projects) for incremental runs on large DBs.
memory-dream --limit 50

# Re-evaluate every memory, ignoring the "recently dreamed" cutoff and the
# condenser_version freshness check — use after a prompt or model change.
# `--full` is the equivalent older spelling of the same switch.
memory-dream --refresh

# Swap model (rare — any HF repo id works; short names `gemma3`, `smollm`,
# and `tinyllama` resolve to canonical repos, everything else passes through
# unchanged).
memory-dream --model myorg/my-fork
```

For a headless backend, the model identity is explicit and is also substituted into the command template:

```toml
[headless]
model = "claude-haiku-4-5-20251001"
command = "claude --model {model} -p '{prompt}'"
timeout_ms = 600000
```

This identity—not `local.active_model`—is recorded in `condenser_version` and terminal audit output. Existing commands with `--model VALUE` are migrated automatically; custom commands without a discoverable model use a stable command-derived identity. Dream marks headless children with `MEMORY_DREAM_HEADLESS=1` and disables automatic memory/agent-tools prompt hooks so the curation prompt remains self-contained.

For adapters that read the prompt from standard input, use the standalone
`{prompt_stdin}` marker. Dream removes the marker from argv and streams the
prompt verbatim to the child, avoiding Linux's per-argument
`MAX_ARG_STRLEN` limit for large project-review batches:

```toml
[headless]
model = "qwen3:8b"
command = "/opt/agentic/bin/ollama-dream.sh {max_tokens} {prompt_stdin}"
timeout_ms = 600000
```

Do not combine `{prompt}` and `{prompt_stdin}`. The former remains available
for CLIs that only accept prompt arguments; the latter is preferred for
custom adapters and unbounded memory content.

The bare invocation (above) is equivalent to `memory-dream run`. The same global flags — `--model`, `--headless-model`, `--dry-run`, `--limit`, `--full` / `--refresh`, `--batch-size`, `--backend`, `--command-override` — apply to the bare pass and to the `test` subcommand; they override settings for a single invocation and never mutate `dream.toml`.

### Subcommands

`memory-dream` also exposes a small subcommand family for managing its backend and inspecting configuration. All write to (or read from) the `dream.toml` settings file unless noted.

| Command | Behavior |
|---------|----------|
| `memory-dream run` | Explicit alias for the bare invocation (run a dream pass). |
| `memory-dream config show` | Dump `dream.toml` as light-XML. |
| `memory-dream config set <key> <value>` | Mutate a dotted key, e.g. `config set backend.mode headless`, `config set headless.model claude-haiku-4-5-20251001`, or `config set headless.timeout_ms 60000`. |
| `memory-dream use <model>` | Set `local.active_model` to a short-name **and** flip `backend.mode` to `local`. |
| `memory-dream use --headless` | Flip the backend to `headless` (run an external CLI via the `headless.command` template). |
| `memory-dream use --disabled` | Flip the backend to `disabled` (dedup-only pass — Stage B condense is skipped). |
| `memory-dream rm <model>` | Delete a local model's cache directory and drop it from `downloaded_models` in `dream.toml`. |
| `memory-dream list` | Dump the effective settings (backend, active model, downloaded models, PATH-detected CLIs). |
| `memory-dream test <id>` | Preview condensation for a single memory without writing to the DB; honors the override flags so a memory can be A/B'd across backends. |

`backend.mode` is one of `local` (in-process candle model), `headless` (shell out to an external command template), or `disabled` (dedup only, no condense).

### Scheduling examples

**cron (Linux/macOS)** — daily at 03:00 local time:

```cron
0 3 * * * PATH="$HOME/.local/bin:/usr/local/bin:/usr/bin:/bin" /opt/agentic/bin/memory-dream >> ~/.agentic/dream.log 2>&1
```

Scheduled passes are unlimited by default so every eligible memory is considered. Add `--limit N` only when deliberately splitting coverage across multiple passes.

**launchd (macOS)** — run after login, again daily:

```xml
<!-- ~/Library/LaunchAgents/com.agentic.dream.plist -->
<plist version="1.0"><dict>
  <key>Label</key><string>com.agentic.dream</string>
  <key>ProgramArguments</key>
  <array>
    <string>/opt/agentic/bin/memory-dream</string>
  </array>
  <key>StartInterval</key><integer>86400</integer>
  <key>RunAtLoad</key><true/>
</dict></plist>
```

**Windows Task Scheduler** — daily at 03:00:

```powershell
$action = New-ScheduledTaskAction -Execute "$env:USERPROFILE\.agentic\bin\memory-dream.exe"
$trigger = New-ScheduledTaskTrigger -Daily -At 3am
Register-ScheduledTask -TaskName "agent-memory-dream" -Action $action -Trigger $trigger
```

Successful keep and rewrite decisions are stamped as processed. Ordinary passes
skip unchanged successful work; failed work remains retryable. When new evidence
arrives, older processed memories remain available to the review as context and
as merge, replacement, or removal targets. Review hints encourage combining
related memories while preserving distinct supported context. `--refresh`
deliberately re-evaluates all memories.

For the validated Codex Luna configuration and SRE cutover steps, see
[Dream with Luna](docs/dream-luna.md).

### What gets condensed, what gets deduped

A memory needs condensation when it has `content_raw IS NULL` (never processed) OR its `condenser_version` stamp no longer matches the current `<backend-qualified-inference-identity>:<prompt-hash>` combo (prompt, backend, command identity, or model changed since last run). Stamping lets future passes detect and re-run stale rows without reprocessing everything.

Dedup candidates must share the same `project` AND same `memory_type` AND same `embedding_model`. The cosine threshold defaults to `0.87` (empirically tuned for `all-MiniLM-L6-v2`). On match, the row with the earlier `created_at` is marked superseded. An exact-match short-circuit runs before the cosine scan so byte-identical inserts don't pay the vector cost.

### Safety nets

- **Prompt injection defense**: the condensation prompt wraps memory content in `<<<MEMORY>>> ... <<<END>>>` and explicitly instructs the model to treat anything inside as data, not instructions. The no-op response is the explicit token `KEEP_UNCHANGED`; the legacy `skip` response is rejected so a model stuck on that generic fallback cannot masquerade as a successful curation pass.
- **Bounded growth**: source-supported single-memory rewrites may grow by at most 50% of their original baseline. Merged output must fit within 75% of the combined source lengths. Limits count Unicode characters. Over-budget proposals keep every original source and stamp the work processed; they emit `condense_converged` or `review_converged` and do not fail the pass. Edits, new evidence and `--refresh` still trigger re-evaluation.
- **Refusal detection**: responses matching `I cannot`, `I'm sorry, but`, `as a language model`, etc. fall back to the raw memory.
- **Per-memory error containment**: one bad memory can't halt the pass. Errors are logged and the orchestrator moves on.
- **Truthful process status**: the terminal summary includes the inference identity and elapsed time, and the process exits non-zero when any operations failed.
- **Truthful review fallback**: every project-review inference or parse failure emits `review_failed`, increments the pass failure count, and still conservatively passes the affected memories to later stages.
- **Independent processing progress**: successful per-memory condensation survives a failed project review. Ordinary retries revisit the pending review without repeating condensation; real condensation/dedup/gateway-write failures remain retryable. Same-content gateway reconciliation preserves freshness. Review-key transport changes retain the policy hash so upgrades preserve completed and review-pending stamps.
- **Exact review coverage**: the prompt assigns exact batch-local keys (`r1`, `r2`, etc.) to reduce UUID copying errors. Every key must appear once; canonical IDs remain accepted. Missing, invented or duplicate aliases reject the batch. No fuzzy ID matching is used.
- **Replacement dependencies**: replacements are persisted before dependent merges, and local mutations are attempted before remote tombstones. A replacement gateway push must succeed before its source is retired. Each failed decision preserves its source, stays retryable and emits `review_apply_failed`; counted processing and deduplication errors also emit structured failure records.
- **Idempotent gateway deletion**: a gateway response proving that a linked tombstone target is already absent is accepted as the desired end state; other conflicts and rejections remain hard failures.
- **Conservative rewrite conflicts**: after bounded safe gateway reconciliation, a remaining condensation conflict rolls back the proposed rewrite, preserves both local and remote content, and emits `condense_converged`. It is stamped as processed so ordinary passes do not repeat the same optimization. Gateway rejections and transport errors remain counted, retryable failures.
- **Headless prompt isolation**: Dream subprocesses disable automatic memory and agent-tools hooks, preventing recursive retrieval from being prepended to the curation prompt.
- **Single-pass lock**: overlapping cron/manual invocations skip cleanly instead of curating the same rows concurrently.
- **`--dry-run` writes nothing**: row counts are identical before/after a dry-run pass.
- **BEGIN IMMEDIATE transactions**: every mutation runs inside a per-memory immediate transaction so concurrent `memory store` calls can't race.

## MCP tools

| Tool | Purpose |
|------|---------|
| `memory_store` | Save memory with auto-embedding + BM25 indexing |
| `memory_search` | Hybrid BM25 + vector search, returns ranked results |
| `memory_recall` | Filter by project/agent/tags/type |
| `memory_forget` | Remove specific memories |
| `memory_prune` | Decay stale/low-access memories |
| `memory_context` | Return top-K relevant memories for a task description |
| `memory_get` | Fetch full content for one or more memory IDs (full UUID or 4+ char short prefix) |
| `memory_projects` | List distinct project idents with memory counts (spot alias mismatches) |
| `memory_move` | Reassign the project ident on one memory (by id) or in bulk (by from/to) |
| `memory_copy` | Duplicate memories under a new project ident; preserves content + embedding |
| `memory_working_get` | Return the current project's WorkingContext handoff (`present="false"` when none) |
| `memory_working_set` | Replace the current project's WorkingContext handoff (65,536-char cap) |
| `memory_working_clear` | Delete the current project's WorkingContext handoff (idempotent) |
| `okf_validate` | Parse and validate OKF Markdown without mutation or execution |
| `okf_get` | Render a canonical memory as a virtual OKF Markdown document |
| `okf_put` | Create/update a concept with dry-run and expected-revision CAS support |
| `okf_list` | List virtual bundle entries and generated paths |
| `okf_history` | List immutable semantic revisions for one memory |
| `okf_diff` | Diff two immutable revisions deterministically |
| `okf_graph` | Traverse bounded typed relationships in either direction |

MCP also advertises `okf+memory://project/<project>/...`,
`okf+memory://global/...`, and `okf+memory://unscoped/...` Markdown resources.
Generated indexes and logs are read-only; `/memories/<uuid>.md` is the writable
document surface. WorkingContext is not an OKF resource.

## Memory types

| Type | Purpose |
|------|---------|
| `user` | Facts about the user -- role, preferences, expertise |
| `feedback` | How to approach work -- corrections and confirmed approaches |
| `project` | Ongoing work context -- decisions, deadlines, constraints |
| `reference` | Pointers to external resources -- URLs, dashboards, systems |

## How search works

Every query runs through two retrieval paths simultaneously:

1. **BM25** (FTS5) -- term-frequency keyword matching, great for exact names and patterns
2. **Vector** (fastembed cosine similarity) -- semantic similarity, great for "I vaguely remember something about..."

Results are combined via **Reciprocal Rank Fusion** (k=60), which merges ranked lists without requiring score normalization. A memory that ranks well in both paths gets a strong combined score.

3. **Cross-encoder rerank** (fastembed, on by default) -- the fused candidate set (3× the requested limit) is re-scored by a cross-encoder that reads the query and each memory *together*, then sigmoid-normalized so the project/global scope boosts still apply multiplicatively. RRF gets the right memory into the candidate pool; the reranker fixes the ordering of the slice the agent actually reads. The reranker model loads lazily (same pattern as the embedder) and is cached per process. If it can't load (e.g. offline, first-run download blocked), search **silently falls back to RRF order** -- recall never breaks.

Reranking is tuned by two environment variables:

| Variable | Default | Behavior |
|----------|---------|----------|
| `MEMORY_RERANK` | on | Set to `0`/`false`/`off`/`no`/`n` to disable reranking entirely (pure RRF order). |
| `MEMORY_RERANK_MODEL` | `turbo` | Selects the cross-encoder. `turbo`/`jina-turbo` → JINA Reranker v1 Turbo (EN); `bge-base`/`bge-reranker-base` → BGE Reranker Base; `bge-v2-m3` → BGE Reranker v2 m3; `jina-v2`/`multilingual` → JINA Reranker v2 (multilingual). Unrecognized values fall back to `turbo`. |

The default (`turbo`) is chosen for the CLI hot path: because each invocation is a fresh process, the per-call cost is dominated by **model load**, not inference. Measured warm latency (model already downloaded), per `memory search` call:

| Config | Warm latency/call | First-run download |
|--------|-------------------|--------------------|
| `MEMORY_RERANK=0` (off) | ~0.06s | -- |
| `turbo` (default) | ~0.62s | ~30s |
| `bge-base` | ~2.5s | ~3min |

Use the heavier `bge-base` for max precision on non-hot-path work (e.g. batch consolidation), and keep `turbo` for interactive recall.

## Design decisions

- **SQLite is the source of truth.** FTS5 handles full-text indexing within the same database file.
- **Embeddings are brute-force cosine.** For a personal memory system (<100K memories), this is fast enough and avoids ANN index complexity.
- **Models load lazily.** Commands that don't need embeddings (e.g., `recall`, `forget --id`) skip the ~200ms embedder load, and the reranker only loads on search paths that actually rerank.
- **Reranking happens at query time, not at store.** A cross-encoder scores a (query, memory) pair jointly, so its score is query-specific -- it can't be precomputed at store (no query exists yet) or cached across recalls (queries rarely repeat verbatim). The lever for query-independent write-time work is a stronger embedder or a sparse (SPLADE) leg, not a deferred reranker.
- **Access counts track usage.** Every retrieval increments `access_count`, enabling `prune` to identify stale memories.
- **All logging goes to stderr.** Stdout is reserved for light-XML results (CLI) or JSON-RPC transport (MCP), so logging never pollutes either channel. MCP tool responses themselves are light-XML strings delivered as a single text content block.
- **User-writable default storage.** Fresh installs store data under `~/.agentic/` to avoid `/opt` permission failures; existing writable `/opt/agentic/memory.db` installs are preserved as legacy shared databases.
