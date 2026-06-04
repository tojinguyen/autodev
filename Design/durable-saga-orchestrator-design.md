# Durable Saga Orchestrator — Thiết kế hệ thống điều phối AI Agent

> Hệ thống local viết bằng Go, điều phối các AI coding agent (Claude Code, Antigravity, …) để tự động hóa luồng **Jira → plan → code → commit → PR → review → merge → task tiếp theo**.

---

## 1. Mục tiêu sản phẩm

Xây dựng một **orchestrator chạy local (Go)** điều phối các AI coding agent để tự động hoàn thành công việc kỹ thuật từ đầu đến cuối, với sự can thiệp tối thiểu của con người:

- **Tự động hóa toàn vòng đời**: lấy task từ Jira → lập plan → code → commit → tạo PR → review → merge (qua gate) → tự lấy task tiếp theo.
- **Bền vững & resumable**: state của mọi task được persist; orchestrator hoặc agent crash không làm mất tiến độ.
- **Agent-agnostic**: không khóa cứng vào một CLI nào; Claude Code, Antigravity, … đều là worker cắm-rút được sau một interface chung.
- **An toàn & hợp lệ**: chạy agent trong sandbox; quản lý hạn mức bằng failover giữa credential/provider mình sở hữu — không né billing/ToS.
- **Có gate chất lượng**: code chỉ tiến tới merge khi build/test/lint xanh; merge có kiểm soát (human approval / branch protection).
- **Quan sát được**: log có cấu trúc, metric per-stage, trace per-ticket ngay từ đầu.

### Phi mục tiêu (out of scope) ở giai đoạn đầu
- Không tự ý merge vào nhánh chính khi chưa qua gate.
- Không né hạn mức bằng proxy hoặc xoay vòng tài khoản free (xem mục 4).
- Không build UI; vận hành qua CLI/config + thông báo.

---

## 2. Tính năng cốt lõi

Mức ưu tiên: **P0** = MVP bắt buộc · **P1** = cần để chạy thật · **P2** = nâng cao.

| # | Tính năng | Mô tả | Ưu tiên |
|---|---|---|---|
| F1 | Jira task ingestion | Poll (hoặc webhook) ticket theo trạng thái/label; claim ticket vào hàng đợi | P0 |
| F2 | Saga workflow engine | Mỗi ticket chạy qua các stage `INTAKE → PLAN → IMPLEMENT → VERIFY → REVIEW → SHIP → MERGE → DONE`; mỗi bước durable | P0 |
| F3 | Persistent state store | Lưu state saga (SQLite/Postgres); resume sau crash | P0 |
| F4 | Agent abstraction | `CodingAgent` interface; chọn agent qua config, không sửa orchestrator | P0 |
| F5 | Git worktree isolation | Mỗi task một worktree + branch riêng; commit WIP liên tục | P0 |
| F6 | Journal-based handover | `.agent/journal.jsonl` lưu plan/bước/kết quả test; bàn giao giữa agent không mất context | P0 |
| F7 | Quality gate (Verify) | Chạy build + test + lint; chặn advance nếu đỏ | P0 |
| F8 | PR automation (Ship) | Push branch, mở PR qua GitHub API, gắn mô tả từ journal | P1 |
| F9 | Error taxonomy + retry | Phân loại lỗi (transient / rate-limit / quota / no-progress / code-fail) → hành động tương ứng | P1 |
| F10 | Capacity manager | Failover giữa nhiều provider/credential mình sở hữu; token-bucket + circuit breaker + tôn trọng `Retry-After` | P1 |
| F11 | Merge gate | Merge qua branch protection + CI + human approval; auto-merge chỉ cho lớp thay đổi hẹp | P1 |
| F12 | Sandbox execution | Chạy agent trong container, giới hạn network, không lộ credential khác | P1 |
| F13 | Observability | slog có cấu trúc, Prometheus metric per-stage, OpenTelemetry trace per-ticket | P1 |
| F14 | Continuous loop | Hoàn thành một ticket → tự lấy ticket tiếp theo; chạy nhiều ticket song song (mỗi worktree độc lập) | P2 |
| F15 | Review agent pass | Một lượt agent đóng vai reviewer trước khi mở PR | P2 |

---

## 3. Tổng quan kiến trúc

Mục tiêu là một orchestrator chạy local, điều phối **state của task** (không phải điều phối process của agent). Mỗi Jira ticket được xử lý như một **saga instance** với các bước (stage) có thể retry/resume độc lập, toàn bộ state persist xuống DB để chịu được crash.

Nguyên tắc nền tảng: **agent là worker thay thế được**. Nếu một agent chết, ticket vẫn nằm đúng stage cũ trong DB và được giao lại — không mất context.

---

## 4. Vì sao không dùng thiết kế "proxy + xoay vòng tài khoản"

Thiết kế ban đầu (Gemini) xoay quanh việc dùng một local proxy chặn request của Claude Code rồi đẩy sang backend Google bằng OAuth, và xoay vòng nhiều tài khoản Google để né hạn mức. Đây là lựa chọn nền tảng sai vì lý do thực dụng:

- **Vi phạm ToS của cả hai nhà cung cấp** → tài khoản bị khóa; hạ tầng critical dựng trên thứ có thể chết bất cứ lúc nào.
- **Không thể thương mại hóa** — không sản phẩm nào sống được trên nền né billing.
- **Dở về kỹ thuật** — che giấu tín hiệu rate-limit thật, mất khả năng điều tiết tải đúng cách.

Phiên bản hợp lệ của ý tưởng "rotation" vẫn tồn tại: **failover giữa nhiều credentials/providers mà bạn thực sự sở hữu và trả tiền**, tôn trọng `Retry-After`, có circuit breaker (xem mục 8).

---

## 5. Kiến trúc đề xuất

```mermaid
flowchart TD
    Jira["Jira<br/>task source"] --> Saga["Saga engine<br/>durable, resumable"]
    Saga <--> Store[("State store<br/>SQLite / Postgres")]
    Saga --> Pipeline

    subgraph Pipeline["Per-ticket workflow (saga steps)"]
        direction LR
        Plan --> Code --> Verify --> Review --> Ship
    end

    Pipeline --> AgentLayer

    subgraph AgentLayer["Agent abstraction (sandboxed)"]
        direction LR
        Runner["Agent runner<br/>isolated worktree"] --> Capacity["Capacity manager<br/>rate-limit aware"] --> Agents["Agents<br/>pluggable CLIs"]
    end

    AgentLayer --> Git["Git / GitHub<br/>branch · PR · CI"]
```

Orchestrator điều phối state của task, không điều phối process của agent. Khác biệt này quyết định toàn bộ tính bền vững của hệ thống.

---

## 6. Các quyết định thiết kế then chốt

### 4.1. State store bền vững thay cho struct in-memory
Mỗi ticket là một saga instance với cột `stage` rõ ràng. Orchestrator crash giữa chừng → khởi động lại đọc DB và resume đúng chỗ. Với "local Go", SQLite (hoặc BoltDB) là đủ, không cần hạ tầng ngoài; Postgres cũng dùng được nếu muốn.

### 4.2. Handover bằng branch + journal, KHÔNG phải `git diff` thô
- Mỗi task làm trên một **git worktree riêng** (`git worktree add`), commit WIP liên tục.
- "Bàn giao" = trỏ agent kế nhiệm vào branch đó kèm file journal `.agent/journal.jsonl` ghi lại plan, các bước đã làm, kết quả test, quyết định.
- Diff thô mất hết phần "tại sao"; journal giữ lại nó. Đây là điểm yếu lớn nhất của thiết kế cũ.

### 4.3. Quality gate trước MERGE, không auto-merge mù
- `Verify` (build + test + lint) là **gate cứng**: đỏ thì không qua được.
- `Ship` mở PR, nhưng **merge nên qua branch protection + CI + human approval** ở giai đoạn đầu.
- Auto-merge chỉ bật cho một lớp thay đổi hẹp, rủi ro thấp, sau khi đã tin hệ thống.

### 4.4. Sandbox thay cho `--dangerously-skip-permissions` trên host
Chạy agent trong container: mount đúng repo, giới hạn network, không thấy credential khác. Cần "auto" nhưng không cần "auto + full host access".

---

## 7. Phân loại lỗi (Error Taxonomy)

Đây là thứ quyết định toàn bộ logic retry/swap. Thiết kế cũ gộp tất cả vào `exit code != 0` nên không thể ra quyết định đúng.

| Loại lỗi | Tín hiệu | Hành động |
|---|---|---|
| Transient infra | network, 503, timeout | backoff + retry tại chỗ |
| Rate limit | 429 + `Retry-After` | chờ đúng `Retry-After`, hoặc route sang provider khác (đã trả tiền) |
| Quota cạn | 402, hard limit | chuyển provider hợp lệ; nếu hết → **pause + alert**, không farm account |
| Agent loop / no-progress | step count vượt ngưỡng, diff không đổi | escalate sang agent khác hoặc human |
| Code fail | test đỏ sau N lần | bounded retry rồi giao human |

---

## 8. Capacity management — phiên bản hợp lệ của "rotation"

Nhu cầu thật là *resilience khi chạm rate limit*, làm được sạch sẽ:

- Pool nhiều **credentials/providers bạn thực sự sở hữu** (ví dụ Claude API key trả tiền + một provider khác trả tiền riêng làm fallback).
- Mỗi provider có **token-bucket riêng, circuit breaker riêng**, tôn trọng `Retry-After`.
- Khi 429/402 → backoff hoặc failover sang provider khả dụng tiếp theo.
- **Throttle hàng đợi task** để nằm trong hạn mức, thay vì tìm cách vượt nó.

Khác biệt với thiết kế cũ chỉ ở một điểm nhưng quyết định tất cả: failover giữa credential bạn sở hữu là kỹ thuật chuẩn; proxy đẩy client của nhà cung cấp này sang tài khoản free xoay vòng của nhà cung cấp khác là né billing/ToS.

---

## 9. Các abstraction Go lõi

### 7.1. Agent interface

```go
// Agent là worker thay thế được — orchestrator không quan tâm CLI nào bên dưới.
type CodingAgent interface {
    Name() string
    // Run thực thi một stage trên workspace đã chuẩn bị (worktree riêng).
    Run(ctx context.Context, task AgentTask) (AgentResult, error)
    HealthCheck(ctx context.Context) error
}

type AgentTask struct {
    TicketID     string
    Stage        Stage  // PLAN, IMPLEMENT, VERIFY, REVIEW, SHIP
    WorkspaceDir string // git worktree riêng cho ticket này
    JournalPath  string // .agent/journal.jsonl — context tích lũy
    Prompt       string
}

type AgentResult struct {
    Status ResultStatus // OK | NeedsRetry | RateLimited | Failed | NoProgress
    Output string
    Err    error
}
```

### 7.2. Saga state & vòng lặp điều phối

```go
// Saga step: mỗi stage là một bước durable, persist trước/sau khi chạy.
type Stage string

const (
    StageIntake    Stage = "INTAKE"
    StagePlan      Stage = "PLAN"
    StageImplement Stage = "IMPLEMENT"
    StageVerify    Stage = "VERIFY"
    StageReview    Stage = "REVIEW"
    StageShip      Stage = "SHIP"   // push + open PR
    StageMerge     Stage = "MERGE"  // qua gate (CI/human) mới tới đây
    StageDone      Stage = "DONE"
)

type TicketSaga struct {
    TicketID  string
    Stage     Stage
    Branch    string
    Attempts  int
    UpdatedAt time.Time
}

// Vòng lặp điều phối: đọc state, chạy stage hiện tại, advance hoặc xử lý lỗi.
func (o *Orchestrator) Step(ctx context.Context, s *TicketSaga) error {
    agent := o.capacity.Pick(ctx) // chọn provider/cred khả dụng, hợp lệ
    res, err := agent.Run(ctx, o.buildTask(s))

    switch classify(res, err) { // bảng phân loại lỗi ở mục 7
    case Advance:
        s.Stage = next(s.Stage)
    case RetrySame:
        s.Attempts++
        o.backoff(s.Attempts)
    case SwitchProvider:
        o.capacity.Penalize(agent) // circuit breaker, KHÔNG farm account
    case EscalateHuman:
        o.notify(s)
        s.Stage = StageMerge // ví dụ: dừng chờ approve
    }

    return o.store.Save(ctx, s) // persist sau mỗi bước → resumable
}
```

> `store.Save` sau **mỗi** bước là thứ làm cả hệ thống resumable — điều thiết kế cũ thiếu hoàn toàn.

---

## 10. Thứ tự build đề xuất (roadmap)

Gắn observability (Prometheus, slog, OpenTelemetry) ngay từ đầu: metric per-stage, trace per-ticket.

| # | Hạng mục | Kết quả cần đạt |
|---|---|---|
| 1 | State store + saga loop | SQLite, 1 agent (Claude Code), 1 stage IMPLEMENT — vòng resumable chạy được |
| 2 | Worktree isolation + journal handover | Verify crash-recovery hoạt động |
| 3 | Error taxonomy + capacity manager | 1 provider, backoff/`Retry-After` đúng |
| 4 | Full pipeline | PLAN → VERIFY (build/test/lint gate) → SHIP (mở PR qua GitHub API) |
| 5 | Merge gate | branch protection + human approve; rồi mới cân nhắc auto-merge cho lớp hẹp |
| 6 | Observability + multi-provider failover | metric per-stage, trace per-ticket, failover hợp lệ |

---

## 11. Tóm tắt khác biệt so với thiết kế cũ

| Khía cạnh | Thiết kế cũ (Gemini) | Thiết kế đề xuất |
|---|---|---|
| Nền tảng | Proxy né quota + xoay vòng account (vi phạm ToS) | Failover giữa credential sở hữu (hợp lệ) |
| Đơn vị điều phối | Process của agent | State của task (saga) |
| Handover | `git diff` thô | Branch + journal có context |
| State | In-memory struct | Persist DB, resumable |
| Xử lý lỗi | `exit code != 0` | Error taxonomy 5 loại |
| Merge | Auto-merge | Quality gate + human approval |
| Bảo mật | `--dangerously-skip-permissions` trên host | Sandbox/container |
