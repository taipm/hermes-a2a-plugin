# Changelog

Mọi thay đổi đáng chú ý của bản tùy biến plugin A2A này, so với upstream Hermes.

Định dạng theo [Keep a Changelog](https://keepachangelog.com/), phiên bản theo [SemVer](https://semver.org/).

## [Unreleased] — `feat/stream-p1`

Tổng: **+493 / -23 dòng** trên 4 file, so với baseline upstream `2446c8bb6`.

### Added

- **Token-naming clarification** (`README.md`, `.env.example`, `__init__.py`, `plugin.yaml`)
  - Phân biệt rõ **inbound** vs **outbound** token ngay đầu bảng env vars.
  - Cảnh báo đóng khung: **không có** biến môi trường nào cho outbound token —
    chỉ `a2a_agents.<peer>.auth.token` trong `~/.hermes/config.yaml` được đọc.
  - Tên sai phổ biến `A2A_PEER_OUTBOUND_TOKEN` (và các biến họ `A2A_*_OUTBOUND_TOKEN`,
    `A2A_PEER_TOKEN` đơn lẻ) bị plugin **bỏ qua hoàn toàn** — trước đây im lặng,
    giờ `__init__.py` phát `logger.warning` ngay khi load nếu thấy đặt, trỏ
    thẳng tới config.yaml để người dùng sửa.
  - `plugin.yaml → optional_env` đã thêm chú thích INBOUND rõ ràng cho
    `A2A_PEER_TOKENS` và `A2A_BEARER_TOKEN`.
  - **Tương thích ngược:** không đổi tên biến nào, không đổi hành vi đọc —
    chỉ thêm cảnh báo và làm rõ tài liệu. Triển khai hiện tại (kể cả mấy bản
    có `A2A_PEER_OUTBOUND_TOKEN` dead-key trong `.env`) chạy đúng như cũ.

- **Reader scope — credential chỉ-đọc** (`security.py`)
  - `A2A_READER_TOKENS` dạng `"watch:tok1,ops:tok2"` → identity `reader:<tên>`.
  - Reader token khớp **trước** peer token, nên một token lỡ cấu hình ở cả hai
    map sẽ rơi về scope **hẹp hơn** thay vì rộng hơn.
  - Hai scope là ảnh gương của nhau: reader đọc được archive nhưng không chạy
    được task; peer chạy được task nhưng không đọc được archive.
  - So sánh token vẫn constant-time (`hmac.compare_digest`).
  - Không scope nào nới rộng bind host — quy tắc "không token ⇒ localhost-only"
    giữ nguyên.

- **Method archive `conversations/list` + `conversations/get`** (`adapter.py`, `protocol.py`)
  - Kèm alias kiểu gRPC: `ListConversations`, `GetConversation`.
  - `protocol.conversation_summaries()` và `protocol.read_conversation()` đọc
    trực tiếp từ file archive đã persist (ngoài pipeline context-compaction).
  - Chống lạm dụng: `valid_context_id()` (regex allow-list, tối đa 128 ký tự),
    `clamp_limit()` (mặc định 50, trần 200), lọc `updated_since`.
  - Chỉ trả về hội thoại của **chính agent này**, không bao giờ của peer.
  - Công bố qua extension URI `https://hermes-agent.dev/a2a/ext/conversations/v1`
    trên Agent Card (`build_agent_card(conversations=True)`).
  - Vi phạm scope trả mã lỗi mới `ERR_FORBIDDEN = -32003`.

- **SSE delta streaming — P1** (`adapter.py`)
  - `message/stream` phát artifact-update event ngay khi có nội dung dở dang,
    thay vì im lặng tới lúc xong.
  - Cơ chế: đăng ký/hủy subscriber theo `task_id`, hàng đợi FIFO, drain trong
    vòng lặp `_await_reply()`.
  - Poll nhanh (`_DELTA_POLL_INTERVAL`) khi có subscriber delta, nhưng keepalive
    comment vẫn giữ đúng nhịp `_SSE_KEEPALIVE = 5s` — không spam.
  - `on_stream_delta()` là **seam cho P2**: P1 nối vào nguồn progress-preview
    sẵn có; P2 (token/chunk streaming thật) sẽ gọi thẳng chính method này mà
    không phải sửa lớp SSE.

### Changed

- `protocol.persist_message()` nhận thêm tham số `peer=` để bản ghi archive biết
  hội thoại thuộc về peer nào; `tools._send_task()` truyền `agent_label` vào cả
  hai chiều (outbound + reply).

### Known gaps

- **P2 chưa làm**: hiện chỉ stream progress-preview (nội dung tích lũy), chưa
  phải token thật từ model. Seam đã sẵn (`on_stream_delta`).
- `A2A_READER_TOKENS` **chưa** được khai báo trong `plugin.yaml → optional_env`,
  nên chưa hiện trong UI `hermes config` — phải set thủ công qua môi trường.
- Chưa có test tự động cho reader scope và SSE delta.

## Baseline

- `bc973cf` — `baseline: upstream a2a plugin @ 2446c8bb6`. Bản 8 file nguyên gốc
  từ Hermes upstream, chưa sửa gì. Mọi diff phải đo từ mốc này.
