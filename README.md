# A2A — Agent-to-Agent protocol for Hermes

> **Repo này là bản install mirror.** Source + development ở Gitea private
> `MicroAI.Club/hermes-a2a-plugin`. Mirror này chỉ tồn tại để `hermes plugins install`
> clone được (installer không prompt credential nên repo private cài không được).
> Issue/PR xin mở ở Gitea, không mở ở đây.
>
> Cài đặt:
>
> ```bash
> hermes plugins install https://github.com/taipm/hermes-a2a-plugin.git
> ```

Talk to other agents, and let other agents talk to you, over the open
[A2A protocol](https://a2a-protocol.org) **v1.0**. Works with any A2A-compliant
peer (another Hermes, LangChain, CrewAI, Google ADK, OpenClaw, …). Stdlib only —
no `a2a-sdk` dependency.

## Enable

```bash
hermes gateway setup      # pick A2A, or:
```

```yaml
# ~/.hermes/config.yaml
gateway:
  platforms:
    a2a:
      enabled: true
      extra:
        port: 9900

# peers you want to call (outbound):
a2a_agents:
  researcher:
    url: "http://localhost:9999"
    auth: { type: bearer, token: "sk-..." }
    timeout: 120
    capabilities: [web_search, research]
```

## Outbound — call other agents

The agent gets five tools:

- `a2a_discover(url)` — what can this agent do?
- `a2a_call(agent, message, context_id?)` — send it a task, get the reply.
- `a2a_list()` — configured peers, saved conversations, metrics.
- `a2a_history(context_id)` — recall a saved A2A conversation.
- `a2a_orchestrate(capability, message, mode?)` — fan-out a task to every
  peer advertising a capability (`all` / `first` / `best`).

## Inbound — be callable

When the `a2a` platform is enabled, Hermes serves a v1.0 Agent Card at
`http://<host>:<port>/.well-known/agent-card.json` (the legacy
`/.well-known/agent.json` path is also answered for pre-1.0 clients) and
accepts JSON-RPC
`message/send`, `message/stream` (SSE), `tasks/get|list|cancel|subscribe`,
and push notification configs (inline or via
`tasks/pushNotificationConfig/create`). Incoming tasks are injected into your
**live** agent session — the same agent that's talking to you, with full
memory — and the reply is returned over A2A. Completed tasks stay queryable
via `tasks/get`.

## Security

- **No token ⇒ localhost only.** The server binds `127.0.0.1` and refuses to
  widen unless you configure a token *and* set `A2A_HOST`.
- **Per-peer tokens**: `A2A_PEER_TOKENS="alice:tok1,bob:tok2"` gives each
  remote agent its own credential; that authenticated name (never anything
  in the request body) drives rate limiting, trust, and audit.
- Inbound text — including `/`-prefixed text — is run through
  prompt-injection filters and framed as untrusted peer input; remote peers
  cannot invoke operator slash commands.
- Outbound text is scrubbed of credential-shaped strings.
- Push callbacks are SSRF-guarded and HMAC-SHA256 signed (`X-A2A-Signature`).
- Every exchange is logged to `~/.hermes/a2a_audit.jsonl`.
- Conversations persist to `~/.hermes/a2a_conversations/` — they survive context
  compaction and restarts (`a2a_history` recalls them).

## Token naming — read this first

A2A has **two** unrelated token concepts that look similar but mean different
things. Mixing them up causes silent 401s on outbound calls (the agent tries
to authenticate as a peer with a token it actually hands out to *callers*).

| Direction | Where it lives | Purpose |
|---|---|---|
| **Inbound** — peers use this to call **me** | `A2A_BEARER_TOKEN`, `A2A_PEER_TOKENS`, `A2A_READER_TOKENS` (env) | Server-side auth on the A2A HTTP listener. |
| **Outbound** — I use this to call **peers** | `a2a_agents.<peer>.auth.token` in `~/.hermes/config.yaml` | Client-side `Authorization: Bearer …` on outbound JSON-RPC. |

**There is no `A2A_PEER_OUTBOUND_TOKEN` (or any other outbound-token env var).**
If you set one in your shell or `.env`, the plugin silently ignores it. The
plugin only reads outbound tokens from `a2a_agents.<peer>.auth.token` in
`config.yaml`. Common failure mode: a peer URL is configured but `auth.token`
is missing or empty, so every outbound call goes out with no `Authorization`
header and gets a 401 from the peer. Check `a2a_list()` — it shows the resolved
auth for each configured peer.

## Env vars

### Inbound tokens (server-side — peers present these to call me)

| Var | Default | Meaning |
|---|---|---|
| `A2A_PEER_TOKENS` | _(unset)_ | Per-peer credentials `name:token,…` (preferred). |
| `A2A_BEARER_TOKEN` | _(unset)_ | Shared token; identity falls back to caller IP. |
| `A2A_READER_TOKENS` | _(unset)_ | Read-only scope — `conversations/*` only, no task execution. (Fork addition.) |

### Inbound server (bind + protocol)

| Var | Default | Meaning |
|---|---|---|
| `A2A_HOST` | `127.0.0.1` | Bind host. Only widens with a token set. |
| `A2A_PORT` | `9900` | Inbound port. |
| `A2A_AGENT_NAME` | hostname-derived | Name on the Agent Card. |
| `A2A_PUBLIC_URL` | _(unset)_ | Routable URL advertised on the card (reverse proxies). |
| `A2A_TRUSTED_PEERS` | _(unset)_ | Allow-list of authenticated identities. |
| `A2A_ALLOW_ALL_USERS` | `false` | Allow any authed peer (dev only). |
| `A2A_RATE_LIMIT` | `60` | Requests/minute per identity. |
| `A2A_MAX_PINGPONG_TURNS` | `5` | Anti-loop turn cap per context (max 20). |
| `A2A_REPLY_TIMEOUT` | `300` | Seconds to wait for the agent's reply. |
| `A2A_PUSH_SECRET` | bearer token | HMAC secret for push signing. |
| `A2A_ADVERTISED_TOOLSETS` | all registered | Restrict skills on the Agent Card. |

### Outbound tokens (client-side — I present these to call peers)

| Where | Format | Meaning |
|---|---|---|
| `a2a_agents.<peer>.auth.token` in `~/.hermes/config.yaml` | plain string | Bearer token for outbound `Authorization` header to peer `<peer>`. |
| `a2a_agents.<peer>.auth.type` | `bearer` | Auth scheme. Only `bearer` is supported today. |

If you want to add a peer, edit `~/.hermes/config.yaml` directly — there is no
env-var shortcut. Example:

```yaml
a2a_agents:
  researcher:
    url: "http://localhost:9999"
    auth: { type: bearer, token: "sk-..." }   # <-- outbound token lives here
    timeout: 120
    capabilities: [web_search, research]
```

See `DESIGN.md` for architecture and the requirement-tracing table.

---

# Bản tùy biến riêng (fork)

Repo này (`MicroAI.Club/hermes-a2a-plugin`) là bản tùy biến của plugin A2A, tách
khỏi cây nguồn Hermes để thay đổi không bị `hermes update` (auto-stash + reset)
xóa mất. Chi tiết từng thay đổi: xem `CHANGELOG.md`.

Nhánh:

- `main` — baseline upstream nguyên gốc tại `2446c8bb6`. **Không sửa trực tiếp.**
- `feat/stream-p1` — reader scope + `conversations/*` + SSE delta streaming (P1).

## Cài đặt

### Cách A — copy thủ công (không cần đổi repo sang public)

```bash
git clone https://git.microai.club/MicroAI.Club/hermes-a2a-plugin.git
cd hermes-a2a-plugin && git checkout feat/stream-p1

# Sao lưu bản đang chạy rồi ghi đè
cp -r ~/.hermes/hermes-agent/plugins/platforms/a2a{,.bak}
cp *.py *.yaml *.md ~/.hermes/hermes-agent/plugins/platforms/a2a/
```

Lưu ý: `hermes update` sẽ reset lại thư mục plugin trong cây nguồn — sau mỗi lần
update phải copy lại (hoặc dùng cách B).

### Cách B — `hermes plugins install`

```bash
hermes plugins install https://git.microai.club/MicroAI.Club/hermes-a2a-plugin
```

Installer **không prompt credential**, nên cách này chỉ chạy khi repo ở chế độ
**public**, hoặc khi dùng URL SSH với key đã cấu hình sẵn:

```bash
hermes plugins install git@git.microai.club:MicroAI.Club/hermes-a2a-plugin.git
```

Repo hiện đang là **private** — quyết định chuyển public hay không thuộc về chủ
repo. Code không chứa secret (mọi credential nằm ở biến môi trường / `.env`).

## Biến môi trường bổ sung

Ngoài bảng env vars của upstream ở trên, bản này thêm:

| Biến | Mặc định | Mô tả |
|---|---|---|
| `A2A_READER_TOKENS` | _(unset)_ | Token **chỉ-đọc**, dạng `watch:tok1,ops:tok2`. Identity thành `reader:<tên>`. Chỉ gọi được `conversations/*`; bị từ chối (`-32003`) ở mọi method ghi/chạy task. Khớp trước `A2A_PEER_TOKENS` để token trùng rơi về scope hẹp hơn. |

Chưa có trong `optional_env` của `plugin.yaml`, nên **chưa hiện trong UI
`hermes config`** — set thủ công qua môi trường. Xem `.env.example`.

Ma trận scope:

| Credential | `message/send`, `message/stream`, push | `conversations/*` |
|---|---|---|
| Không token (localhost-only) | ✅ | ✅ |
| `A2A_BEARER_TOKEN` / `A2A_PEER_TOKENS` | ✅ | ❌ `-32003` |
| `A2A_READER_TOKENS` | ❌ `-32003` | ✅ |

## Ma trận tương thích

| Thành phần | Đã kiểm | Ghi chú |
|---|---|---|
| Hermes upstream | `2446c8bb6` (2026-08-09) | Baseline. Commit khác chưa đối chiếu. |
| Python | 3.14.6 | Thuần stdlib (`http.server` + `urllib`), không cần `a2a-sdk`. |
| Giao thức A2A | v1.0 | Cộng extension `.../a2a/ext/conversations/v1` (không chuẩn). |
| Hệ điều hành | macOS ARM64 | Không có ràng buộc riêng theo nền tảng. |

Peer chỉ nói A2A v1.0 chuẩn vẫn hoạt động bình thường: `conversations/*` là
extension, có công bố trên Agent Card, peer không hỗ trợ thì đơn giản là không
gọi tới.
