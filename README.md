# ConTauDam — Lab Coach chọn kiến thức cần ôn trước buổi học

**Thành viên, lớp, track:** xem [TEAMS.md](TEAMS.md). **Điền TEAMS.md đúng format**: khi chấm và đánh giá, BTC quét file này để ghép điểm cho từng người.

*Lát cắt = phần nhỏ nhất làm xong được trong hackathon: một người dùng · một việc · một quyết định AI · một kết quả.*

---

## Nhóm làm gì, khung làm gì

| Nhóm quyết định và viết | Khung làm sẵn (không cần sửa) |
|---|---|
| Người dùng, pain, bằng chứng, impact (`evidence/`, `spec.md` §1–§2) | — |
| Hình dạng giải pháp, công cụ, prompt, luồng (`spec.md` §4, `codebase/agent.py`, `tools.py`, `ai.py`) | Ghi mọi lần gọi model / công cụ vào trace, cộng token (`codebase/tracing.py`) |
| Bộ câu thử, metric, chuẩn "đạt" (`eval/benchmark.csv`, `eval/metric_spec.yaml`, `spec.md` §7) | Kiểm đủ cột, đủ câu `kho` / `tu_choi`, đủ ≥1/3 câu từ người dùng / data thật (`run.py check`) |
| Chấm cột `pass` theo metric spec | Chạy cả bộ một lệnh, có run ID, model, token từng câu (`run.py eval`) · tính % đạt (`run.py score`) |
| Persona, số người dùng thật, giá model (`cost/personas.yaml`) | Sinh ~50 phiên, chạy thật qua bản chạy thử, tính chi phí / phiên, / task thành công, / tháng 3 kịch bản (`run.py simulate`) |

*Ví dụ track A (ví dụ cỡ, không phải lời giải):* nhóm viết công cụ `search_lesson` tra bài pre-class đã đánh mã đoạn, luồng "tra đoạn → model trả lời kèm mã đoạn, không có thì nói không có", metric "mọi khẳng định có mã đoạn đúng", persona "ôn dồn trước kiểm tra". Khung chạy 25 câu thử ra `run-1.csv`, nhóm chấm `pass`, `score` in % đạt; `simulate` chạy 50 phiên ra chi phí / task thành công cho hai model.

## Chạy trong 3 phút

Bộ khung cần **Python 3.10 trở lên** (nhóm dùng 3.13). Bản chạy thử của nhóm dùng thư viện ngoài (FastAPI, httpx, DuckDB…) nên **cần cài thư viện** ở Bước 2.

**Bước 1 — Mở cửa sổ lệnh ngay trong thư mục repo**

| Windows (PowerShell) | macOS |
|---|---|
| Mở thư mục repo bằng File Explorer → bấm vào thanh địa chỉ → gõ `powershell` → Enter | Mở **Terminal** (Cmd + Space, gõ "Terminal") → gõ `cd ` (có dấu cách) → kéo thả thư mục repo vào → Enter |

Gõ `dir` (Windows) hoặc `ls` (macOS / Linux): thấy `run.py` và `README.md` là đang đứng đúng chỗ.

**Bước 2 — Kiểm Python và chạy thử**

| Việc | Windows (PowerShell) | macOS / Linux |
|---|---|---|
| Kiểm Python | `python --version` (không được thì `py --version`) | `python3 --version` |
| Cài thư viện | `python -m pip install -r requirements.txt` (hoặc `uv sync --locked`) | `python3 -m pip install -r requirements.txt` (hoặc `uv sync --locked`) |
| Tạo file `.env` để nối model | `copy .env.example .env` | `cp .env.example .env` |
| Tạo số liệu tổng hợp (cần data BTC trong `data/pre_class/`) | `python -m codebase.backend.analytics.ingest` rồi `python -m codebase.backend.analytics.export_snapshot` | như Windows, dùng `python3` |
| Chạy bản chạy thử (chế độ giả, chưa gọi model) | `python run.py` | `python3 run.py` |
| Kiểm bộ câu thử | `python run.py check` | `python3 run.py check` |

- Windows: gõ `python` mà mở Microsoft Store hoặc báo không có lệnh → dùng `py`. Chưa có Python: cài từ python.org, **tick "Add python.exe to PATH"**, mở lại PowerShell.
- macOS: báo `command not found: python` là bình thường → dùng `python3`.
- Data BTC trong `data/pre_class/` là dữ liệu local, **không commit**. Thiếu số liệu tổng hợp thì công cụ báo "Chưa có dữ liệu tổng hợp hợp lệ".
- Chế độ giả (`MODEL_PROVIDER=fake`, mặc định trong `.env.example`): `python run.py` trả báo cáo số liệu, không gọi model. Nối model thật: đặt `MODEL_PROVIDER=liquid`, `MODEL_NAME=lfm3-1.7b`, `LIQUID_API_KEY` trong `.env` — [docs/connect-model.md](docs/connect-model.md).
- Dùng uv thì thêm `uv run` trước mỗi lệnh `python`.

Trong README này lệnh viết là `python …`; máy nhóm cần `python3` hay `py` thì gõ thay.

## Lệnh

| Lệnh | Làm gì |
|---|---|
| `python run.py` | Chạy bản chạy thử (gõ đầu vào, nhận kết quả, kèm số lần gọi model / token) |
| `python run.py check` | Kiểm `eval/benchmark.csv` (6 cột, số câu, `kho` / `tu_choi`, mã `source`, ô trống, dòng mẫu) `eval/metric_spec.yaml` (≥3 metric điền đủ) và `TEAMS.md` (đúng format để BTC quét). Chỉ cảnh báo, không sửa file |
| `python run.py eval --try` | **Thử nối model:** chạy 3 câu đầu (`--try 5` = 5 câu) → `eval/run-try.csv`. Thấy "Nối model được" là xong. Không tính là một lượt |
| `python run.py eval` | Chạy cả bộ qua `codebase/agent.py` → `eval/run-1.csv` (lần sau `run-2.csv`…) + `traces/run-1.jsonl`. Mỗi dòng có run ID, model, số lần gọi model / công cụ, token. Model còn giả → chỉ ghi `run-mock.csv`; mọi câu lỗi → `run-error.csv`; Ctrl+C → `run-stopped.csv` — đều **không** được đánh số |
| `python run.py eval --fake` | Thử riêng bộ chạy, không gọi agent → `eval/run-fake.csv` |
| `python run.py score eval/run-1.csv` | Sau khi điền cột `pass` (1 / 0): in % đạt tổng và theo `type`. Còn ô trống → "CHƯA CHẤM XONG", không in % |
| `python run.py simulate --try` | Thử mô phỏng chi phí 10 phiên (làm trước CP3) → `cost/simulate-try.csv` |
| `python run.py simulate` | Mô phỏng chi phí khi dùng thật theo `cost/personas.yaml` (≥50 phiên) → `cost/simulate-N.csv` + `cost/simulate-N-summary.md` |
| `python run.py simulate --rate-from eval/run-2.csv` | Như trên, lấy tỉ lệ đạt từ đúng lượt chỉ định. Không ghi thì khung lấy lượt `run-N` mới nhất đã chấm, cùng model, và ghi rõ đã lấy lượt nào trong bản tóm tắt |

Gói miễn phí báo hết lượt: thêm `--wait 4` sau `eval` hoặc `simulate` (nghỉ 4 giây giữa hai lượt gọi). Sửa CSV bằng Excel: *File → Save As → CSV UTF-8*; Google Sheets: *Tệp → Tải xuống → CSV*.

**Lượt có lỗi kỹ thuật** (cột `error` có chữ): không sửa tay file đó, chạy lại thành lượt mới và ghi vào bảng các lượt ở `eval/README.md`. Không xoá file lượt nào.

Nhóm dùng stack khác (Node, Streamlit, notebook…): sửa hàm `run_app()` trong `run.py` để `python run.py` vẫn chạy được bản chạy thử, và giữ `answer()` trong `codebase/agent.py` để `eval`, `simulate` chạy được.

## Bản chạy thử — viết ở đâu

| File | Viết gì | Bước guide |
|---|---|---|
| `codebase/agent.py` | `answer(text)` — workflow cố định ở `spec.md` §4: guard đầu vào → tìm bài được nhắc → lấy số liệu tổng hợp qua công cụ → model diễn đạt → `unsupported_numbers()` kiểm từng con số bằng code; sai thì thử lại một lần rồi trả báo cáo số liệu | 3.2 |
| `codebase/tools.py` | 4 công cụ `@tool`, không có tác động ra ngoài: `lesson_report`, `lesson_comparison`, `dataset_summary`, `dataset_extra` — đều đọc snapshot tổng hợp | 2.2, 3.2 |
| `codebase/ai.py` | `call_model(system, user)` — chỗ duy nhất gọi model (Liquid khi `MODEL_PROVIDER=liquid`); token lấy từ `usage` của API. Chưa điền `.env` thì chạy **chế độ giả** | 3.3 |

- **Trước CP2:** để chế độ giả, công cụ trả dữ liệu giả — `python run.py` đi hết luồng là đủ.
- **Trước CP3:** nối model thật theo [docs/connect-model.md](docs/connect-model.md), `eval --try` thấy token > 0 rồi mới `eval`.
- Bộ chạy gửi **nguyên ô `input`** của câu thử vào `answer(text)`. Dữ liệu nền (bài học, thông báo, lịch…) để trong `data/`, đọc qua công cụ.

## Phần nào thật, phần nào giả

| Thành phần | Thật / Giả | Ghi chú |
|---|---|---|
| Lời gọi AI ở quyết định trung tâm | **Thật** (bắt buộc từ CP3) | Model: Liquid `lfm3-1.7b` (`MODEL_PROVIDER=liquid`). `eval/run-1`, `run-2`, `cost/simulate-1` chạy thật, token lấy từ API |
| Số liệu theo KC | **Thật** | Data pre-class BTC → DuckDB → snapshot tổng hợp; mọi số do code tính, model chỉ nhận số tổng hợp |
| Chế độ mặc định trong `.env.example` | Giả | `MODEL_PROVIDER=fake`: trả báo cáo số liệu, không gọi model |
| Dashboard web (đăng nhập, báo cáo, lưu nháp, duyệt) | **Thật** | Supabase Auth + RLS; số KC dưới 5 học viên bị ẩn |
| Bản nháp AI demo trên web | Thật, chưa hiệu chuẩn, **tắt mặc định** | `DEMO_AI_ENABLED=false`; truy xuất Lesson KB, chấm JEV với ngưỡng thử nghiệm; coach phải duyệt |
| Đề xuất AI chính thức trên web | **Chưa có** | Cổng `copilot.py` đóng đến khi có KB được phép và JEV đã hiệu chuẩn |
| Langfuse | Chưa tích hợp | Thư viện có trong `pyproject.toml` nhưng chưa dùng |

## Dùng AI vào việc gì

2–3 dòng (bắt buộc): nhóm dùng công cụ AI nào để làm gì, người kiểm lại phần nào. Chi tiết: [docs/ai-usage.md](docs/ai-usage.md). Coding agent đọc [AGENTS.md](AGENTS.md).

Nhóm dùng **Claude Code** (coding agent) để viết phần lớn code CLI, API và frontend; prompt và phần kiểm số trong `codebase/agent.py`; script đếm `evidence/count.py`; bảng gợi ý chấm `eval/grading-sheet-run-1.md`; và chép ghi chép phỏng vấn của nhóm vào `evidence/interviews/`. Người phụ trách đọc diff và chạy test; nhóm chấm tay cột `pass` cả 20/20 câu ở `run-1` và `run-2`; số trong `evidence/` chạy lại được bằng `count.py`. Không dùng AI để tạo người được phỏng vấn, trích dẫn hay số liệu.

## File mẫu — điền ở bước nào

| File | Điền ở bước guide | Mốc |
|---|---|---|
| `TEAMS.md` | 1.0 | CP1 · **đúng format**, BTC quét khi chấm |
| `canvas.md` | 1.4 | CP1, cập nhật CP2 |
| `evidence/hypothesis.md` | 1.1 | trước khi tìm bằng chứng |
| `evidence/data-mining.md` · `evidence/interviews/TEMPLATE.md` → `P1.md`… · `evidence/survey/TEMPLATE.md` | 1.2 | bắt đầu sau Zoom, xong CP3 |
| `evidence/summary.md` | 1.2 | CP3 |
| `spec.md` | §0–§2: 1.1–1.3 · §3–§5: 2.1–2.3 · §7: 2.4 · §8: 4.2 · §10: suốt | §7 chốt CP2 · §0–§7 CP3 · đủ CP4 |
| `data/DATA_CARD.md` | 2.4 | bản đầu CP2 |
| `eval/benchmark.csv` · `eval/metric_spec.yaml` | 2.4 | ≥10 câu + metric chốt CP2 · 20–30 câu CP3 |
| `codebase/` | 3.2, 3.3 | khung CP2 · AI thật CP3 |
| `eval/report.md` · `eval/README.md` | 4.1 (README mục 1–4 từ 2.4) | CP4 |
| `cost/personas.yaml` · `cost/cost-estimate.md` | 4.2 | thử 10 phiên CP3 · đủ CP4 |
| `validation/log.md` *(bonus)* | 4.3 | CP4 |
| `slides/outline.md` → `demo-slides.pdf` | 5.1 | CP4 |
| `reflection/TEMPLATE.md` → `reflection/<ten>.md` | 5.3 | 23:59 Thứ Bảy 28/11 |
| `AGENTS.md` · `docs/ai-usage.md` | khi dùng coding agent / AI | suốt |

## Bảy hạng mục bắt buộc — nằm ở file nào

| # | Hạng mục | File |
|---|---|---|
| 1 | Bằng chứng pain | `evidence/` (tổng hợp ở `evidence/summary.md`) |
| 2 | Impact có số | `spec.md` §2 |
| 3 | Thiết kế giải pháp | `spec.md` §4 |
| 4 | Bản chạy thử làm trọn lát cắt | `codebase/` · lệnh ở mục "Lệnh" |
| 5 | Định nghĩa "tốt" + bộ câu thử | `data/DATA_CARD.md` · `eval/` |
| 6 | Mô phỏng chi phí khi dùng thật | `cost/` |
| 7 | Slide + demo + video dự phòng | `demo-slides.pdf` ở thư mục gốc · link video: https://drive.google.com/file/d/1i2ZP9GaxY8vTZjLms_voSaGxlBvNfn5L/view?usp=sharing |
| + | *Bonus:* người dùng thử | `validation/log.md` |

---

## Triển khai và vận hành LearningPulse

Phần dưới đây dành cho người chạy và triển khai ứng dụng web; không thuộc khung BTC.

### Chạy giao diện web local

Yêu cầu thêm Node.js và pnpm. Sau các bước ở mục "Chạy trong 3 phút", chạy backend:

```powershell
uv run uvicorn codebase.backend.main:app --reload
```

Trong terminal khác:

```powershell
cd codebase/frontend
pnpm install --frozen-lockfile
pnpm dev
```

Database `data/learning_pulse.duckdb` chứa dữ liệu BTC, không commit. Backend không đọc DuckDB trực tiếp mà đọc snapshot tổng hợp `data/aggregate*.json`. Knowledge base bài giảng phải xây dựng riêng từ tài liệu được phép sử dụng.

### Cấu trúc

`codebase/frontend` là giao diện; `codebase/backend` là API và analytics; `codebase/agent.py`, `ai.py`, `tools.py` là hợp đồng CLI BTC. `data/`, `evidence/`, `eval/`, `cost/`, `validation/`, `reflection/` chứa dữ liệu, bằng chứng và hồ sơ nộp. Thiết kế và tiêu chuẩn xem [spec.md](spec.md).

### Công cụ phát triển

- `uv run python -m pytest tests/test_ingest.py -q`: kiểm thử import DuckDB.
- Trong `codebase/frontend`: `pnpm exec promptfoo --version` và `pnpm build`.
- Windows: tải bản `windows_x64.zip` từ trang releases chính thức https://github.com/gitleaks/gitleaks/releases, giải nén vào `.tools/gitleaks/`; kiểm tra bằng `.\.tools\gitleaks\gitleaks.exe version`. Thư mục này được ignore.

Import kiểm tra cột bắt buộc và cấu trúc CSV trước khi thay database. Database đang mở có thể khiến thao tác thay file thất bại trên Windows; đóng các kết nối trước khi import lại.

### Triển khai Railway và Supabase

Tạo Supabase project, áp dụng các migration trong `supabase/migrations/` qua Supabase CLI sau khi review. Tạo tài khoản bằng Supabase Auth; app đăng nhập bằng email/mật khẩu. RLS chỉ cho phép người dùng truy cập dữ liệu thuộc tài khoản của mình; role do hệ thống quản lý. Màn hình có thể lưu báo cáo số liệu thành bản nháp trong `analysis_runs`.

Tạo Railway service dùng Dockerfile, workflow đồng bộ `SUPABASE_URL` và `SUPABASE_PUBLISHABLE_KEY` từ GitHub environment secrets sang service variables; chỉ dùng publishable key, không đưa secret/service-role key vào frontend. Bật domain và health check `/api/health`. Trong GitHub environment `production`, tạo secrets `RAILWAY_TOKEN`, `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY`, `LIQUID_API_KEY`, `TYPESAFE_API_KEY` và variable `RAILWAY_SERVICE` là tên service. Tắt auto-deploy GitHub trong Railway để tránh deploy trùng. Workflow kiểm thử, build image và deploy khi push main; `railway up --ci` chỉ xác nhận build, kiểm tra trạng thái deployment/health trên Railway sau đó.

Frontend local dùng `pnpm dev`, backend dùng `uv run uvicorn codebase.backend.main:app --reload`; đặt hai biến Supabase trong môi trường backend trước khi chạy. Supabase lưu tài khoản và kết quả; DuckDB giữ dữ liệu pre-class local. Không có bước tự đồng bộ dataset lên cloud.

#### Quyền truy cập

Migration `20261128000000_allow_auth_users.sql` cho phép mọi tài khoản còn tồn tại trong Supabase Auth truy cập, không cần thêm email vào allowlist. RLS vẫn giới hạn dữ liệu theo chủ sở hữu. Quản trị viên cần kiểm soát việc tạo tài khoản và cấu hình đăng ký trong Supabase Auth. Không nhập mật khẩu hoặc service-role key vào repo.

Backend có `/api/me` để xác thực token với Supabase Auth và kiểm tra tài khoản qua RPC; cả hai đều phải thành công. Cần áp dụng migration cho Supabase và deploy frontend để cập nhật thông tin hiển thị trên Railway.

`lesson_metrics` hiện tổng hợp theo `lesson_id` và `kc_code`: tỷ lệ sai bằng số lượt sai chia số lượt đã được chấm ở lần đầu; lượt chưa chấm được tính riêng. Dashboard đọc snapshot đã lọc trên Railway; API báo lỗi khi snapshot chưa có.

#### Chuẩn bị báo cáo tổng hợp

Chạy `uv run python -m codebase.backend.analytics.ingest`, sau đó `uv run python -m codebase.backend.analytics.export_snapshot`. Snapshot `data/aggregate.json` được ignore, không chứa mã học viên; số tổng hợp của nhóm nhỏ được hiển thị theo lựa chọn của nhóm, nên cần thận trọng với nguy cơ suy đoán cá nhân. Ngoài ra KC dưới 10 lượt được chấm ở lần đầu không được xếp ưu tiên; các KC có cùng tỷ lệ sai được hiển thị đồng hạng, theo quyết định CP2. Lệnh export tạo cả `data/aggregate.json` và `data/aggregate.v2.json` (snapshot v2 cho dashboard/báo cáo, bài sắp theo natural sort, vd L2 trước L10). Backend đọc `AGGREGATE_SNAPSHOT_PATH` và `AGGREGATE_SNAPSHOT_V2_PATH`; nếu không đặt biến v2, backend dùng `aggregate.v2.json` cùng thư mục với `AGGREGATE_SNAPSHOT_PATH`. Trên Railway đặt `AGGREGATE_SNAPSHOT_PATH=/data/aggregate.json` và `AGGREGATE_SNAPSHOT_V2_PATH=/data/aggregate.v2.json` (trỏ vào volume). CLI nhận câu hỏi tiếng Việt, tìm mọi bài được nhắc (mã đầy đủ hoặc bí danh như `Day 05`), hoặc câu hỏi về toàn bộ dữ liệu, rồi dùng cùng báo cáo với dashboard làm căn cứ; yêu cầu rõ ràng về dữ liệu cá nhân, bí mật hoặc tự gửi/duyệt bị từ chối trước khi đọc dữ liệu. Câu hỏi không chỉ ra bài và không có số liệu thì CLI hỏi lại. Số đếm phụ trợ (dòng chat theo bài, lượt lần hai) nằm ở `data/extra_counts.json`, cũng do lệnh export tạo. Đề xuất AI chính thức trên web chưa hoạt động (cổng `copilot.py` đóng); chỉ có bản nháp demo chưa hiệu chuẩn, tắt mặc định.

`LIQUID_API_KEY` và `TYPESAFE_API_KEY` được đồng bộ từ GitHub Actions secrets sang Railway trong bước deploy. Điền `MODEL_PROVIDER=liquid`, `MODEL_NAME=lfm3-1.7b` để CLI gọi model thật; mặc định là fake. Khi `MODEL_PROVIDER=liquid`, `answer()` gửi số liệu tổng hợp cho model và kiểm từng con số trong câu trả lời bằng code; sai thì thử lại một lần rồi quay về báo cáo số liệu. Luồng web chính chưa gọi model; chỉ bản nháp demo (`codebase/backend/api/demo_preview.py`) gọi model khi `DEMO_AI_ENABLED=true`.

Các module BM25 theo `lesson_id`/`kc_code` và JEV đánh giá hai tiêu chí đã có kiểm thử và được bản nháp demo dùng, nhưng chưa nối vào luồng đề xuất chính: nhóm cần bổ sung nguồn Lesson KB được phép và chốt cách chấm/hiệu chuẩn trước khi bật đề xuất AI.

Để cập nhật snapshot Railway sau khi kiểm tra dữ liệu nguồn và ngưỡng, dùng Railway CLI đã liên kết đúng project/environment/service và SSH key đã đăng ký: `railway volume files --volume <VOLUME_ID> upload data/aggregate.json /aggregate.json --overwrite --json` và `railway volume files --volume <VOLUME_ID> upload data/aggregate.v2.json /aggregate.v2.json --overwrite --json` (tải cả hai file cùng lúc để dashboard v2 và báo cáo v1 khớp nhau). Kiểm tra nội dung tổng hợp trước khi tải; không tải `data/pre_class/` hoặc database gốc lên volume.

Module thử nghiệm `backend/agents/recommend.py` yêu cầu mỗi KC có nguồn được duyệt, kiểm tra định dạng, mã trích dẫn, dấu hiệu dữ liệu cá nhân và số trong output, sau đó nhận hai điểm JEV; thất bại thì thử lại một lần rồi chỉ trả số liệu. Ngưỡng 0,9 trong module là giá trị thử nghiệm chưa hiệu chuẩn, chưa phải chuẩn đạt CP2. Module này chưa nối vào ứng dụng; các bộ lọc không bảo đảm phát hiện mọi dữ liệu cá nhân, số sai hay prompt injection.

#### Bảo mật và vận hành

- **Header bảo mật:** backend gắn CSP, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy` cho mọi response (kể cả lỗi 500). CSP đọc `SUPABASE_URL` ở **mỗi request** để cho phép kết nối đăng nhập tới Supabase; thiếu hoặc sai biến này thì `connect-src` chỉ còn `'self'` và đăng nhập sẽ hỏng. `script-src 'self'` không cho script nội tuyến: nếu thêm script nội tuyến hoặc nguồn ngoài phải sửa `codebase/backend/security/headers.py`. CSP chưa được kiểm trên trình duyệt thật: sau mỗi lần deploy mở Console xem có báo vi phạm khi vẽ biểu đồ hoặc mở hộp thoại.
- **HSTS:** backend không đặt; bật ở proxy/Railway.
- **Hạn mức tạo báo cáo:** 20 lần/phút/coach (`RUN_CREATE_LIMIT_PER_MIN`), vượt thì trả 429 kèm `Retry-After`; retry cùng `request_id` không bị tính. Bộ đếm nằm trong bộ nhớ của một tiến trình: chạy nhiều bản sao thì hạn mức nhân lên và restart sẽ đặt lại, khi đó cần hạn mức ở proxy.
- **Service role:** `SUPABASE_SERVICE_ROLE_KEY` chỉ backend dùng (ghi báo cáo, duyệt, audit, luôn lọc theo chủ sở hữu từ phiên đăng nhập); không đưa vào frontend hay `/api/config`. Thiếu biến này các API ghi trả 503.
- **Áp migration:** `…000003` và `…000004` thu hồi quyền ghi trực tiếp của browser trên bảng báo cáo, nên áp cùng lúc với deploy code mới (code cũ còn ghi trực tiếp từ browser sẽ lỗi). Thử trên Supabase test (`supabase db reset`) trước; hai migration chưa từng chạy trên Postgres thật. Workflow deploy không tự chạy migration.
- **Ẩn số liệu nhóm nhỏ:** trong snapshot v2 (dashboard, báo cáo đã lưu, CSV, Copilot), KC có dưới 5 học viên bị ẩn toàn bộ số (`MIN_LEARNERS` trong `codebase/backend/analytics/metrics.py`). Luồng CLI/`answer()` v1 dùng cho benchmark chưa áp quy tắc này.

#### Nạp và duyệt Lesson KB

Coach đăng nhập mở **KB bài giảng**, chọn bài, khai nguồn được phép và tải PDF có lớp chữ hoặc Markdown UTF-8 (tối đa 10 MB, 100 trang PDF). PDF scan cần được chuyển thành văn bản trước; ứng dụng không OCR. Kiểm tra nội dung và KC đề xuất, lưu sửa rồi duyệt từng đoạn. Các đoạn đã duyệt dùng chung; sửa nội dung hoặc ánh xạ sẽ tạo phiên bản mới và yêu cầu duyệt lại. Tải bản khác với cùng bài, nguồn và tên tệp sẽ thay phiên bản hiện tại; đoạn cũ ngừng được truy xuất. Có thể tìm thử căn cứ đã duyệt theo bài/KC ngay trên trang.

Nạp hàng loạt dùng `uv run python scripts/ingest_kb.py --files <thu_muc> --propose data/kb_mapping.csv`, sau đó người có chuyên môn kiểm tra và ghi `confirmed=yes` cho từng dòng đúng. Chạy lại với `--files <thu_muc> --mapping data/kb_mapping.csv` để dry-run, thêm `--apply --confirm-rights` mới ghi Supabase. Các file notes/quiz có cấu trúc cũ vẫn dùng `--notes` và `--quiz`. Script cần snapshot v2; chỉ nạp tài liệu có quyền sử dụng.

Migration `20261128000005` và `20261128000006` cần kiểm trên Supabase test cùng các migration còn thiếu trước production; kiểm `supabase/tests/knowledge_review_check.sql`. Việc nạp KB không bật tính năng tạo nội dung AI. Không gửi dữ liệu học viên hoặc raw chat vào KB.
