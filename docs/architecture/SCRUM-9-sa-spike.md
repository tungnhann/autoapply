# SCRUM-9 · SA Spike: Đánh giá nguồn gom tin và giải pháp tổng thể

| | |
|---|---|
| Ticket | SCRUM-9 (EPIC 1 · SCRUM-5) |
| Tác giả | SA |
| Ngày | 2026-11-23, cập nhật 2026-12-07 (thêm Glints) |
| Trạng thái | Đã chốt với stakeholder, chờ PO review thứ tự nguồn (có Glints) |
| Đối tượng đọc | Dev, PO |
| Vị trí tài liệu | Bản chính là file này trong repo (`docs/`). Trang Confluence cũ (SD/99141) ngừng cập nhật từ 2026-12-07. |

---

## 1. Tóm tắt quyết định

| # | Quyết định | Chi tiết |
|---|---|---|
| ADR-001 | Kiến trúc 2 tiến trình + SQLite | Monorepo pnpm gồm `apps/web` (Next.js), `apps/worker` (Node TS), `packages/core`. Dùng chung một file SQLite (WAL). Chưa dùng NestJS. |
| ADR-002 | Lấy dữ liệu từ JSON-LD hoặc API trước, HTML sau cùng | Không dùng headless browser trong MVP |
| ADR-003 | Không đăng nhập vào trang việc làm | Contract vẫn có `session` tùy chọn để mở rộng sau |
| ADR-004 | **Indeed dời sau MVP** | Bị chặn ngay ở request đầu tiên (403, Cloudflare) |
| ADR-005 | Mô hình công ty và watchlist | Công ty có alias và công ty mẹ. Tin trên mọi nguồn đều được gắn với công ty trong watchlist. |
| ADR-006 | Lưu toàn văn JD | Lưu `description_html` (đã sanitize) và `description_text` |
| ADR-007 | Nhật ký gom tin lưu trong DB | Bảng `crawl_runs` / `crawl_source_results`, hiển thị trên website |
| ADR-008 | Tìm kiếm không dấu nằm trong MVP | SQLite FTS5 trên cột đã chuẩn hóa. Công sức nhỏ. |
| ADR-009 | Glints lấy danh sách qua sitemap | Trang tìm kiếm của Glints bị robots.txt cấm. Đọc sitemap tin VN, lọc thô theo slug, chỉ tải chi tiết tin mới. |

Thứ tự làm các nguồn: **ITviec → TopDev → VietnamWorks → TopCV → Glints → Trang career**. Vị trí của Glints là đề xuất của SA, chờ PO chốt.

---

## 2. Đánh giá các trang việc làm

Kiểm tra ngày 2026-11-23, truy cập ẩn danh, mỗi trang 1–3 request. Glints kiểm tra ngày 2026-12-07, 6 request.

| Nguồn | Truy cập ẩn danh | Kênh dữ liệu | Trường lấy được | Lương | Rủi ro bị chặn | Kết luận |
|---|---|---|---|---|---|---|
| **ITviec** | 200, ~20 tin/trang | Danh sách: HTML. Chi tiết: **JSON-LD `JobPosting`** | title, hiringOrganization, jobLocation, skills, datePosted, validThrough, description, experienceRequirements | Giao diện ghi "Sign in to view salary", nhưng **JSON-LD có `baseSalary`** (min/max/currency) | Trung bình (đã cài Cloudflare Turnstile) | ✅ Gom được |
| **TopDev** | 200 | Danh sách: HTML (`/jobs/search`). Chi tiết: **JSON-LD `JobPosting`** có `identifier` | Đủ trường chuẩn, kèm `skills` | Thường là "Negotiable" | Thấp | ✅ Gom được |
| **VietnamWorks** | 200 | **JSON API** mà web của họ gọi: `POST ms.vietnamworks.com/job-search/v1.0/search` | jobId, jobTitle, companyName, companyId, companySize, address, prettySalary, `isSalaryVisible`, approvedOn, expiredOn, jobDescription, industries | Có, kèm cờ hiển thị | Thấp. API nội bộ, **không có tài liệu**, có thể đổi bất cứ lúc nào | ✅ Gom được, dễ nhất |
| **TopCV** | 200, ~46 tin/trang | Danh sách: HTML. Chi tiết: **JSON-LD `JobPosting`** | Đủ trường, **trừ `skills`**. Có `occupationalCategory` và `industry` | Có, min/max VND | Trung bình (có Cloudflare) | ✅ Gom được. **Phải lọc ngành IT** vì kết quả tìm kiếm lẫn tin không thuộc IT |
| **Glints VN** | 200, không gặp challenge | Danh sách: **sitemap `sitemap_job_vn_*.xml`** (46 file, chỉ chứa tin VN). Chi tiết: **JSON-LD `JobPosting`**, kèm `__NEXT_DATA__` | title, hiringOrganization (name, sameAs, logo), jobLocation (addressRegion, addressCountry), skills, datePosted, validThrough, employmentType, occupationalCategory, description | Có khi nhà tuyển dụng bật hiển thị: JSON-LD có `baseSalary` (min/max, VND, theo tháng). Mẫu 30 tin IT: 14 tin có lương | Thấp. Riêng trang tìm kiếm `explore?*` bị robots.txt cấm | ✅ Gom được, qua sitemap (ADR-009) |
| **Indeed VN** | **403** ngay request đầu | Không có | Không có | Không có | Cao | ❌ Dời sau MVP |

**Đối chiếu với các trường chuẩn của EPIC 1:**

| Trường chuẩn | ITviec | TopDev | VNW | TopCV | Glints |
|---|---|---|---|---|---|
| Tên vị trí | ✅ | ✅ | ✅ | ✅ | ✅ |
| Công ty | ✅ | ✅ | ✅ | ✅ | ✅ |
| Địa điểm | ✅ | ✅ | ✅ | ✅ | ✅ (`addressRegion`) |
| Cấp bậc | Suy ra từ tiêu đề và kinh nghiệm | Suy ra | ✅ (jobLevel) | Suy ra từ `experienceRequirements` | Suy ra từ tiêu đề và `min/maxYearsOfExperience` trong `__NEXT_DATA__` |
| Mức lương | ✅ (JSON-LD) | Một phần | ✅ khi `isSalaryVisible` | ✅ | ✅ khi nhà tuyển dụng bật (`shouldShowSalary`) |
| Kỹ năng | ✅ | ✅ | ✅ (skills) | ⚠️ Không có, phải trích từ JD | ✅ (chuỗi, phân tách bằng dấu phẩy) |
| Ngày đăng | ✅ | ✅ | ✅ (approvedOn) | ✅ | ⚠️ `datePosted` là ngày tạo tin. Tin được làm mới vẫn giữ ngày cũ |
| Ngày thu thập đầu, Nguồn, Link gốc | Hệ thống tự sinh | ← | ← | ← | ← |

**Trả lời câu hỏi mở của ticket:**
- *Nguồn nào bắt buộc đăng nhập?* Không nguồn nào. ITviec và TopDev chỉ ẩn lương trên giao diện.
- *Glints (PO hỏi ngày 27/11):*
  - **Lọc được tin tại Việt Nam.** Glints chia sitemap theo quốc gia (`sitemap_job_vn_*`, `_sg_`, `_my_`...). Đường dẫn tin VN có tiền tố `/vn/`, và JSON-LD có `addressCountry = VN`. Cả 30 tin trong mẫu đều là VN.
  - **Không cần đăng nhập để xem chi tiết tin hay lương.** Lương do nhà tuyển dụng chọn có công khai hay không (`shouldShowSalary`). Khi công khai, lương có trong JSON-LD. Khi không, người đã đăng nhập cũng không thấy. Đăng nhập chỉ cần để nộp đơn và để xem sâu danh sách tìm kiếm, mà adapter không dùng trang tìm kiếm.
- *Có kênh dữ liệu chính thức không?* 5 trang việc làm (kể cả Glints) thì không. Glints chỉ công bố sitemap. API của VietnamWorks là API nội bộ. Nhiều trang career dùng ATS có API công khai (xem mục 3).

**Điều khoản sử dụng:** robots.txt của cả 4 trang đều cho phép các đường dẫn ta cần (VNW không có robots.txt). robots.txt của Glints cấm `*/opportunities/jobs/explore?*` (trang tìm kiếm có tham số), cho phép trang chi tiết tin và công bố sitemap. Vì vậy adapter Glints chỉ dùng sitemap và trang chi tiết. Khi spike, SA đã gọi trang tìm kiếm 1 lần để xem cấu trúc dữ liệu; adapter không được gọi đường dẫn này. SA **chưa đọc toàn văn điều khoản sử dụng**. Các trang việc làm VN thường cấm thu thập tự động. Hệ thống chỉ dùng cá nhân, chạy mỗi ngày một lần với tốc độ chậm, nên rủi ro thấp nhưng vẫn còn. Stakeholder cần chấp nhận rủi ro này.

---

## 3. Trang career: dạng hỗ trợ và watchlist

### 3.1 Dạng trang career (tổng quát)

| Dạng | Cách gom | Công sức | MVP |
|---|---|---|---|
| SmartRecruiters, Greenhouse, Lever, Ashby | API JSON công khai | 0,5 ngày / nền tảng | ✅ |
| Workday | Endpoint CXS `POST /wday/cxs/{tenant}/{site}/jobs` (JSON, không cần đăng nhập) | 1 ngày | ✅ |
| WordPress có custom post type job | `/wp-json/wp/v2/{type}` | 0,5 ngày | ✅ |
| Trang bất kỳ có JSON-LD `JobPosting` | Bộ đọc JSON-LD chung + selector danh sách link | 1 ngày (dùng chung) | ✅ |
| Blog hoặc nền tảng bán hàng có RSS/Atom (Haravan, Shopify) | Đọc feed | 0,5 ngày | ✅ |
| Next.js có dữ liệu trong `__NEXT_DATA__` | Adapter riêng cho từng site | 1 ngày / site | ✅ (chỉ khi trong watchlist) |
| HTML tự làm, không có dữ liệu cấu trúc | Parser riêng cho từng site | 1 ngày / site, dễ hỏng | ⚠️ Từng trường hợp |
| Có Cloudflare challenge hoặc chỉ render bằng JS mà không có API | Cần headless browser hoặc lách chống bot | — | ❌ Ghi "chưa hỗ trợ" |
| SuccessFactors, Taleo | — | — | ❌ |

### 3.2 Watchlist của stakeholder (10 công ty)

| Công ty | Trang | Nền tảng | Cách gom | MVP |
|---|---|---|---|---|
| Bosch | jobs.smartrecruiters.com/BoschGroup | SmartRecruiters | `GET api.smartrecruiters.com/v1/companies/BoschGroup/postings?country=vn` (220 tin, lẫn intern/sản xuất) | ✅ |
| NashTech | careers.nashtechglobal.com | WordPress, post type `job` | `GET /wp-json/wp/v2/job`, có taxonomy `location`, `level`, `department` | ✅ (lọc VN) |
| DXC | careers.dxc.com, bên dưới là Workday | Workday `dxctechnology.wd1.myworkdayjobs.com`, site `DXCJobs` | CXS API, hiện có 37 tin VN. `postedOn` chỉ là thời gian tương đối ("30+ Days Ago"), ngày chính xác lấy ở API chi tiết | ✅ (lọc VN) |
| Base | careers.base.vn | Tự làm | Link `/job/{slug}-{id}` + JSON-LD trên trang chi tiết | ✅ |
| VNG | career.vng.com.vn/job-search | Next.js | `__NEXT_DATA__.props.pageProps.jobs` (68 tin, 7 trang). Có job_id, title, slug, location, job_family, description | ✅ |
| Hilo (Công ty CP Dịch vụ T-VAN HILO) | hilo.com.vn/blogs/tuyen-dung | Haravan blog | **Atom feed** `/blogs/tuyen-dung.atom`. Tin dạng bài blog nên các trường ngoài tiêu đề và nội dung phần lớn phải để trống | ✅ |
| MISA | misa.vn/tuyen-dung | WordPress, HTML render sẵn | Link `/tuyen-dung/{id}/{slug}` (~85 tin), parser HTML riêng, không có JSON-LD | ⚠️ Làm sau cùng |
| FPT (tập đoàn) | career.fpt-software.com | Cloudflare challenge | Không gom trực tiếp | ❌ Lấy qua trang việc làm |
| Viettel (tập đoàn) | tuyendung.viettel.com.vn/RMSPortal | Không kết nối được (timeout); mỗi đơn vị con tuyển riêng | Không gom trực tiếp | ❌ Lấy qua trang việc làm |
| Fujinet | fujinet.net/recruit | Trang giới thiệu tiếng Nhật, không có danh sách tin | — | ❌ Lấy qua trang việc làm |

> Công ty không gom được trang career **vẫn không bị sót tin**. Tin họ đăng trên ITviec, TopDev, TopCV hay VNW được gắn vào công ty đó trong watchlist qua alias (ADR-005).

---

## 4. Kiến trúc

### 4.1 Sơ đồ thành phần

```mermaid
flowchart LR
  subgraph Máy người dùng
    subgraph web[apps/web · Next.js]
      UI[Pages / Server Components]
      SA[Server Actions]
    end
    subgraph worker[apps/worker · Node TS]
      SCH[Scheduler node-cron + catch-up]
      RUN[CrawlRunner]
      ADP[Source Adapters]
      NORM[Normalizer + Filter + CompanyMatcher]
      HTTP[PoliteHttpClient]
    end
    CORE[(packages/core<br/>schema · repos · domain)]
    DB[(SQLite WAL<br/>data/autoapply.db)]
    CFG[[autoapply.config.yaml]]
  end
  EXT[(ITviec · TopDev · VNW · TopCV · Glints<br/>SmartRecruiters · Workday · WP · Feeds)]

  UI --> CORE
  SA -->|insert crawl_requests| CORE
  CORE --- DB
  SCH --> RUN
  RUN -->|poll crawl_requests| CORE
  RUN --> ADP --> HTTP --> EXT
  ADP --> NORM --> CORE
  RUN --> CFG
```

### 4.2 Trách nhiệm từng thành phần

| Thành phần | Trách nhiệm | Không làm |
|---|---|---|
| `apps/web` | Hiển thị danh sách, chi tiết, lọc, đánh dấu tin. Hiển thị lần gom gần nhất và nguồn lỗi. Nút "Cập nhật ngay" ghi một dòng vào `crawl_requests`. | Không gọi ra Internet, không tự chạy crawl |
| `apps/worker` | Lập lịch, gom bù, nhận yêu cầu chạy tay, chạy adapter, chuẩn hóa, lọc, ghép công ty, ghi DB và nhật ký | Không phục vụ HTTP |
| `packages/core` | Schema Drizzle, migration, repository, kiểu dữ liệu domain, hàm chuẩn hóa dùng chung (bỏ dấu, chuẩn hóa tên công ty) | Không có I/O mạng |
| Adapters (`packages/core/adapters/*` hoặc `apps/worker/adapters/*`) | Mỗi nguồn một adapter, trả về `JobRecord` | Không tự ghi DB, không tự lọc theo tiêu chí |

### 4.3 Luồng một lần gom tin

```mermaid
sequenceDiagram
  participant S as Scheduler/Request
  participant R as CrawlRunner
  participant A as Adapter (mỗi nguồn)
  participant N as Normalizer/Filter/Matcher
  participant D as SQLite
  S->>R: trigger (schedule | manual | catchup)
  R->>D: INSERT crawl_runs(status=running) — thất bại nếu đã có run đang chạy
  R->>R: đọc + validate config (zod)
  loop từng nguồn đang bật (tuần tự)
    R->>A: listJobs(criteria)
    A-->>R: ListingItem[] (sourceJobId, url)
    R->>D: lọc ra các sourceJobId CHƯA có
    loop chỉ tin mới
      R->>A: fetchDetail(item)
      A-->>R: JobRecord
      R->>N: normalize → filter → matchCompany
      N->>D: UPSERT jobs (insert hoặc cập nhật last_seen_at)
    end
    R->>D: cập nhật last_seen_at cho tin cũ vẫn còn trên nguồn
    R->>D: INSERT crawl_source_results(status, counts, error)
  end
  R->>D: UPDATE crawl_runs(status=success|partial|failed)
```

- Các nguồn chạy **tuần tự** để giữ tải thấp và log dễ đọc. Nếu sau này thời gian chạy quá dài, có thể cho các host khác nhau chạy song song.
- Lỗi ở một nguồn chỉ ghi vào `crawl_source_results` của nguồn đó rồi chạy tiếp nguồn sau (AC4 của mọi story gom tin).

### 4.4 Lập lịch, gom bù, chạy tay (SCRUM-16)

- Giờ gom lấy từ `schedule.dailyAt` trong cấu hình, mặc định `07:00` theo giờ `Asia/Ho_Chi_Minh`.
- **Gom bù:** khi worker khởi động, nếu lần chạy `success|partial` gần nhất đã quá 24 giờ thì chạy ngay với trigger `catchup`.
- **Chạy tay:** web ghi một dòng vào `crawl_requests`, worker kiểm tra bảng này mỗi 5 giây.
- **Chống chạy trùng:** dùng unique partial index `crawl_runs(status) WHERE status='running'`. Khi khởi động, worker đánh dấu các run `running` còn sót (do worker chết giữa chừng) thành `failed`. Yêu cầu chạy tay đến lúc đang có run thì được gộp vào run đó, không tạo run thứ hai.

---

## 5. Contract

### 5.1 Adapter

```ts
// packages/core/src/sources/types.ts
export type SourceId =
  | 'itviec' | 'topdev' | 'vietnamworks' | 'topcv' | 'glints'
  | `career:${string}`;               // career:bosch, career:vng ...

export interface SourceAdapter {
  readonly id: SourceId;
  readonly kind: 'job_board' | 'career';
  /** Duyệt danh sách. Chỉ cần sourceJobId + url; partial nếu listing có sẵn dữ liệu (VNW, SmartRecruiters). */
  listJobs(ctx: CrawlContext, query: SourceQuery): AsyncIterable<ListingItem>;
  /** Lấy chi tiết một tin. Adapter có thể trả về luôn từ item.partial mà không gửi request. */
  fetchDetail(ctx: CrawlContext, item: ListingItem): Promise<JobRecord>;
}

export interface CrawlContext {
  http: PoliteHttpClient;             // bắt buộc dùng, không gọi fetch trực tiếp
  log: Logger;
  signal: AbortSignal;
  now: Date;
  session?: SourceSession;            // MVP luôn undefined (ADR-003)
}

export interface SourceQuery {
  keywords: string[];                 // từ khóa rộng để gọi trang tìm kiếm của nguồn
  maxPages: number;
}

export interface ListingItem {
  sourceJobId: string;                // ID ổn định của nguồn, KHÔNG phải URL
  url: string;                        // link gốc, đã bỏ tracking param
  partial?: Partial<JobRecord>;
}

export interface JobRecord {
  source: SourceId;
  sourceJobId: string;
  url: string;
  title: string;
  company: CompanyRef;
  locations: JobLocation[];           // có thể nhiều
  isRemote: boolean | null;
  levelRaw: string | null;            // nguyên văn từ nguồn
  salary: Salary | null;              // null = nguồn không công bố
  skills: string[];                   // rỗng nếu nguồn không có
  postedAt: string | null;            // ISO date
  expiresAt: string | null;
  descriptionHtml: string | null;     // CHƯA sanitize: core sẽ sanitize trước khi lưu
  raw: unknown;                       // JSON-LD / API payload gốc
}

export interface CompanyRef {
  name: string;                       // tên nguyên văn
  sourceCompanyId?: string;           // VNW companyId, slug trang công ty...
  profileUrl?: string;                // JSON-LD hiringOrganization.sameAs
  logoUrl?: string;
  website?: string;
  description?: string;
  size?: string;                      // nguyên văn, ví dụ "100-499"
  address?: string;
}

export interface JobLocation { raw: string; city: string | null; countryCode: string | null; }

export interface Salary {
  min: number | null; max: number | null;
  currency: 'VND' | 'USD' | string;
  period: 'MONTH' | 'YEAR' | 'HOUR' | null;
  negotiable: boolean;                // "Thương lượng"/"Negotiable"
  raw: string;
}
```

**Lỗi adapter:** adapter ném `SourceError` với một trong các `code` sau:

| code | Khi nào | Runner xử lý |
|---|---|---|
| `BLOCKED` | 403/429, trang challenge, captcha | **Dừng nguồn ngay, không thử lại.** Ghi `status=blocked`. |
| `NETWORK` | timeout, 5xx, DNS | Thử lại tối đa 2 lần, backoff 10s → 30s, rồi `failed` |
| `LAYOUT_CHANGED` | Không tìm thấy JSON-LD hoặc selector bắt buộc trên trang danh sách | `failed`, giữ nguyên dữ liệu cũ |
| `PARSE` | Một tin lỗi | Bỏ qua tin đó, tăng `parse_errors`. Nếu hơn 50% tin lỗi thì nâng thành `LAYOUT_CHANGED`. |
| `UNSUPPORTED` | Trang career thuộc dạng chưa hỗ trợ | `status=unsupported` (SCRUM-15 AC3) |

### 5.2 PoliteHttpClient (ràng buộc bắt buộc)

- Mỗi host chỉ 1 request đồng thời. Giữa hai request cách nhau tối thiểu `2–3s` (có jitter). Timeout 20s.
- Dùng một User-Agent cố định, chỉnh được trong cấu hình.
- **Không** giải captcha, **không** xoay vòng proxy/IP, **không** giả lập trình duyệt để vượt Cloudflare. Gặp challenge thì ném `BLOCKED`.
- Không gọi các đường dẫn robots.txt cấm.
- `maxPages` mỗi nguồn mỗi lần gom mặc định là 5.

---

## 6. Schema dữ liệu (SQLite)

```sql
-- Công ty (ADR-005)
CREATE TABLE companies (
  id              INTEGER PRIMARY KEY,
  canonical_name  TEXT NOT NULL,
  name_key        TEXT NOT NULL UNIQUE,       -- normalizeCompanyName(canonical_name)
  parent_id       INTEGER REFERENCES companies(id),  -- FPT IS → FPT
  is_watchlist    INTEGER NOT NULL DEFAULT 0,
  website_domain  TEXT,
  logo_url        TEXT,
  description     TEXT,
  size            TEXT,
  address         TEXT,
  created_at      TEXT NOT NULL,
  updated_at      TEXT NOT NULL
);
CREATE TABLE company_aliases (
  id          INTEGER PRIMARY KEY,
  company_id  INTEGER NOT NULL REFERENCES companies(id),
  alias       TEXT NOT NULL,
  alias_key   TEXT NOT NULL UNIQUE,           -- normalizeCompanyName(alias)
  origin      TEXT NOT NULL CHECK (origin IN ('config','auto'))
);
CREATE TABLE company_source_profiles (
  id                 INTEGER PRIMARY KEY,
  company_id         INTEGER NOT NULL REFERENCES companies(id),
  source             TEXT NOT NULL,
  source_company_key TEXT NOT NULL,           -- sourceCompanyId ?? profileUrl ?? name_key
  profile_url        TEXT,
  raw_json           TEXT NOT NULL,
  fetched_at         TEXT NOT NULL,
  UNIQUE (source, source_company_key)
);

-- Tin tuyển dụng. KHÔNG có thao tác DELETE trong code ứng dụng.
CREATE TABLE jobs (
  id                 INTEGER PRIMARY KEY,
  source             TEXT NOT NULL,
  source_job_id      TEXT NOT NULL,
  url                TEXT NOT NULL,
  title              TEXT NOT NULL,
  company_id         INTEGER REFERENCES companies(id),
  company_name_raw   TEXT NOT NULL,
  locations_json     TEXT NOT NULL,           -- JobLocation[]
  city               TEXT,                    -- thành phố chính, dùng cho bộ lọc
  is_remote          INTEGER,
  level              TEXT CHECK (level IN ('intern','fresher','junior','mid','senior','lead','manager')),
  level_raw          TEXT,
  salary_min         INTEGER, salary_max INTEGER,
  salary_currency    TEXT, salary_period TEXT,
  salary_negotiable  INTEGER NOT NULL DEFAULT 0,
  salary_raw         TEXT,
  skills_json        TEXT NOT NULL DEFAULT '[]',
  posted_at          TEXT,
  expires_at         TEXT,
  description_html   TEXT,                    -- đã sanitize (ADR-006)
  description_text   TEXT,
  raw_json           TEXT NOT NULL,
  search_text        TEXT NOT NULL,           -- normalizeSearch(title+company+skills)
  first_seen_at      TEXT NOT NULL,           -- "Ngày hệ thống thu thập lần đầu"
  first_seen_run_id  INTEGER NOT NULL REFERENCES crawl_runs(id),
  last_seen_at       TEXT NOT NULL,
  UNIQUE (source, source_job_id)              -- chống trùng trong cùng nguồn
);
CREATE INDEX jobs_first_seen ON jobs(first_seen_at DESC);
CREATE VIRTUAL TABLE jobs_fts USING fts5(search_text, content='jobs', content_rowid='id', tokenize='unicode61');

CREATE TABLE job_marks (
  job_id      INTEGER PRIMARY KEY REFERENCES jobs(id),
  status      TEXT NOT NULL CHECK (status IN ('seen','interested','applied','skipped')),
  applied_at  TEXT,
  updated_at  TEXT NOT NULL
);  -- không có dòng = "Chưa xem". 'skipped' chờ stakeholder chốt (SCRUM-22)

-- Nhật ký (ADR-007)
CREATE TABLE crawl_runs (
  id           INTEGER PRIMARY KEY,
  trigger      TEXT NOT NULL CHECK (trigger IN ('schedule','manual','catchup')),
  status       TEXT NOT NULL CHECK (status IN ('running','success','partial','failed')),
  started_at   TEXT NOT NULL,
  finished_at  TEXT,
  error        TEXT
);
CREATE UNIQUE INDEX one_running_run ON crawl_runs(status) WHERE status = 'running';
CREATE TABLE crawl_source_results (
  id            INTEGER PRIMARY KEY,
  run_id        INTEGER NOT NULL REFERENCES crawl_runs(id),
  source        TEXT NOT NULL,
  status        TEXT NOT NULL CHECK (status IN ('ok','failed','blocked','unsupported','skipped')),
  listed_count  INTEGER NOT NULL DEFAULT 0,
  new_count     INTEGER NOT NULL DEFAULT 0,
  filtered_out  INTEGER NOT NULL DEFAULT 0,
  parse_errors  INTEGER NOT NULL DEFAULT 0,
  error_code    TEXT,
  error_message TEXT,
  started_at    TEXT NOT NULL,
  finished_at   TEXT
);
CREATE TABLE crawl_requests (
  id            INTEGER PRIMARY KEY,
  requested_at  TEXT NOT NULL,
  picked_at     TEXT,
  run_id        INTEGER REFERENCES crawl_runs(id)
);
```

**Quy tắc dữ liệu:**
- **Tin "Mới"** là tin có `first_seen_run_id` bằng run `success|partial` gần nhất (SCRUM-19 AC2).
- **Tin trùng:** UPSERT theo `(source, source_job_id)`. Tin đã có thì chỉ cập nhật `last_seen_at`. Không ghi đè dữ liệu đã lưu, để giữ đúng nội dung lúc thu thập. Tin trùng giữa các nguồn khác nhau nằm ngoài phạm vi MVP.
- **Không xóa:** code ứng dụng không có câu `DELETE` nào trên `jobs` và `job_marks`. Tắt nguồn, thu hẹp tiêu chí hay tin gốc hết hạn đều không làm mất tin.
- **Sao lưu:** worker chạy `VACUUM INTO data/backup/autoapply-YYYYMMDD.db` sau mỗi lần gom thành công, giữ 7 bản. Đây là bảo hiểm cho quy tắc "không xóa".

---

## 7. Chuẩn hóa và lọc

| Việc | Quy tắc |
|---|---|
| `normalizeSearch` | NFD, bỏ dấu, đổi `đ/Đ` thành `d`, chuyển chữ thường, gộp khoảng trắng. Dùng cho cả `search_text` lẫn câu truy vấn, nên tìm không dấu hay có dấu đều ra kết quả (SCRUM-20). |
| `normalizeCompanyName` | Chạy `normalizeSearch`, rồi bỏ các tiền tố/hậu tố pháp lý (`cong ty`, `tnhh`, `co phan`, `cp`, `mtv`, `jsc`, `co., ltd`, `ltd`, `inc`, `corp`, `vietnam`, `viet nam`, `group`, `tap doan`) và dấu câu |
| Ghép công ty | Thứ tự ưu tiên: (1) `company_source_profiles(source, source_company_key)` đã có → (2) `alias_key` khớp chính xác → (3) `name_key` khớp chính xác → (4) không khớp thì tạo công ty mới với alias `auto`. **Không ghép theo tên gần giống.** |
| Công ty mẹ | Alias trong cấu hình watchlist (ví dụ `FPT IS`, `FPT Software`) tạo công ty con có `parent_id` trỏ về FPT. Một tin được coi là thuộc watchlist khi công ty của tin hoặc công ty mẹ có `is_watchlist = 1`. |
| Cấp bậc | Ưu tiên trường cấp bậc của nguồn. Không có thì suy từ tiêu đề: `intern/thực tập/học việc`, `fresher`, `junior`, `middle/mid`, `senior/sr`, `lead/leader/principal`, `manager/head`. Không suy được thì để `null`, không đoán. |
| Lương | `negotiable = true` khi nguồn ghi "Thương lượng"/"Negotiable"/"Cạnh tranh". Không có số thì `min/max = null`, website hiển thị "Không công bố". **Không quy đổi tiền tệ.** |
| Lọc Việt Nam | Trang việc làm VN: giữ lại, trừ khi `countryCode` khác `VN`. Career toàn cầu (Bosch, DXC, NashTech): lọc ngay ở API, và chỉ giữ tin có `countryCode = VN`. Glints: chỉ đọc sitemap `sitemap_job_vn_*`, rồi giữ tin có `addressCountry = VN`. |
| Lọc tiêu chí (SCRUM-17) | Trong cùng một mục: thỏa **một trong** các từ. Giữa các mục: thỏa **tất cả**. Từ khóa loại trừ áp vào tiêu đề. **Tin thiếu dữ liệu của một mục thì không bị loại vì mục đó**, ví dụ tin không có cấp bậc vẫn qua bộ lọc cấp bậc. Riêng mục kỹ năng được so trên `skills + title + description_text`. |
| Lọc ngành IT (VNW, TopCV, Glints) | Dùng trường ngành của nguồn (VNW `industries`/`jobFunction`, TopCV `occupationalCategory`/`industry`, Glints `occupationalCategory`) cộng với bộ lọc tiêu chí ở trên. Với Glints, `industry` là ngành của công ty, không phải của tin, nên không dùng để lọc. |
| Sanitize JD | Dùng `sanitize-html` với allowlist thẻ định dạng cơ bản, bỏ `script/style/iframe/on*`. **Bắt buộc**, vì đây là nội dung lấy từ bên ngoài rồi render trong web. |

---

## 8. File cấu hình mẫu

```yaml
# autoapply.config.yaml: sửa xong không cần khởi động lại, lần gom sau tự áp dụng
schedule:
  dailyAt: "07:00"            # giờ gom tin hằng ngày (giờ Việt Nam)

criteria:                     # cùng một mục: HOẶC; giữa các mục: VÀ
  titleKeywords: ["Software Engineer", "Backend", "Fullstack", "Developer"]
  skills: ["Java", "Node.js", "TypeScript", "React"]
  levels: ["junior", "mid", "senior"]
  locations: ["Hà Nội", "Hồ Chí Minh", "Remote"]
  excludeTitleKeywords: ["Tester", "Sales", "QC"]

sources:                      # bật/tắt từng nguồn (SCRUM-18)
  itviec:        { enabled: true,  maxPages: 5 }
  topdev:        { enabled: true,  maxPages: 5 }
  vietnamworks:  { enabled: true,  maxPages: 5 }
  topcv:         { enabled: true,  maxPages: 5 }
  glints:        { enabled: true }   # đọc toàn bộ sitemap tin VN (~46 file), maxPages không áp dụng (ADR-009)

watchlist:                    # công ty theo dõi (ADR-005)
  - name: FPT
    aliases: ["FPT Software", "FPT IS", "FPT Telecom", "FPT Digital", "FPT Smart Cloud"]
  - name: Viettel
    aliases: ["Viettel AI", "Viettel High Tech", "VHT", "Viettel IDC", "Viettel Software Services", "Viettel Solutions"]
  - name: VNG
    aliases: ["VNG Corporation", "Zalo", "ZaloPay", "GreenNode", "VNGGames"]
    career: { type: vng_next, url: "https://career.vng.com.vn/job-search" }
  - name: Bosch
    aliases: ["Bosch Global Software Technologies", "BGSV", "Robert Bosch Engineering and Business Solutions Vietnam"]
    career: { type: smartrecruiters, companyId: "BoschGroup", country: "vn" }
  - name: NashTech
    career: { type: wordpress_job, url: "https://careers.nashtechglobal.com", postType: "job" }
  - name: DXC
    aliases: ["DXC Technology", "DXC Vietnam"]
    career: { type: workday, host: "dxctechnology.wd1.myworkdayjobs.com", tenant: "dxctechnology", site: "DXCJobs", searchText: "Vietnam" }
  - name: Base
    aliases: ["Base Enterprise", "Base.vn"]
    career: { type: jsonld_links, url: "https://careers.base.vn/careers", linkPattern: "/job/" }
  - name: Hilo
    aliases: ["T-VAN HILO", "Công ty Cổ phần Dịch vụ T-VAN HILO"]
    career: { type: atom_feed, url: "https://hilo.com.vn/blogs/tuyen-dung.atom" }
  - name: MISA
    career: { type: misa_html, url: "https://www.misa.vn/tuyen-dung/" }
  - name: Fujinet
    aliases: ["FUJINET SYSTEMS JSC", "Fujinet Systems"]

http:
  minDelayMs: 2500
  userAgent: "<cấu hình được>"
```

- Validate bằng `zod`, đọc file bằng thư viện `yaml` (có vị trí dòng). Lỗi thì báo đúng dòng và mục bị sai, **không chạy lần gom** (SCRUM-17 AC4).
- Repo kèm `autoapply.config.example.yaml` có chú thích tiếng Việt (SCRUM-17 AC5).
- `career.type` là khóa để chọn adapter. Công ty có `type` không nằm trong danh sách hỗ trợ thì ghi `unsupported`. Công ty không có `career` thì chỉ dùng để ghép alias.

---

## 9. Công nghệ

| Lớp | Lựa chọn | Lý do |
|---|---|---|
| Ngôn ngữ / runtime | TypeScript, Node 22 LTS | Stakeholder ưu tiên TS |
| Web | Next.js (App Router), Server Components + Server Actions | Đủ cho 1 người dùng. Không cần API riêng |
| Worker | Node TS (`tsx` khi dev, build bằng `tsup`), `node-cron` | Nhẹ. Sau này nâng lên NestJS được (xem ADR-001) |
| DB | SQLite qua `better-sqlite3`, ORM/migration bằng `drizzle-orm` + `drizzle-kit`, bật WAL | Một file, không cần server. FTS5 có sẵn |
| HTTP / parse | `undici` fetch, `cheerio`, `fast-xml-parser` (Atom) | Không cần headless browser |
| Validate | `zod`, `yaml` | |
| Sanitize | `sanitize-html` | |
| Log kỹ thuật | `pino` ghi vào `data/logs/` (xoay vòng) | Nhật ký cho người dùng nằm trong DB |
| Monorepo | pnpm workspaces. `pnpm start` = migrate → web + worker (`concurrently`) | Một lệnh khởi động |

**Bảo mật:** web chỉ bind `127.0.0.1` vì không có đăng nhập. JD phải sanitize. MVP không lưu secret nào.

**Triển khai và rollback:** chạy trên máy cá nhân. Migration chỉ đi tiến; trước mỗi lần migrate tự backup DB. Rollback = checkout bản cũ + khôi phục file backup.

---

## 10. Rủi ro kỹ thuật

| # | Rủi ro | Khả năng | Ảnh hưởng | Giảm thiểu |
|---|---|---|---|---|
| R1 | **IP nhà người dùng bị Cloudflare chặn** (ITviec, TopCV). Khi đó người dùng cũng không vào được trang bằng trình duyệt. | TB | Cao | Mỗi ngày gom 1 lần, giãn 2,5s giữa các request, chỉ tải chi tiết của tin mới, gặp challenge thì dừng ngay. Không lách chống bot. |
| R2 | Trang đổi giao diện, adapter hỏng | Cao (theo thời gian) | TB | Ưu tiên JSON-LD và API vì ít đổi. Mã lỗi `LAYOUT_CHANGED` hiện cảnh báo trên web. Mỗi adapter có test với fixture HTML/JSON đã lưu. |
| R3 | API nội bộ VNW đổi hoặc bị khóa | TB | TB | Phương án dự phòng: trang chi tiết VNW (phải kiểm tra JSON-LD) |
| R4 | ITviec bỏ `baseSalary` khỏi JSON-LD | TB | Thấp | Để trống lương, đúng quy tắc của EPIC 1 |
| R5 | Rủi ro điều khoản sử dụng | Thấp–TB | TB | Dùng cá nhân, tần suất thấp, không phân phối lại dữ liệu. Stakeholder chấp nhận rủi ro. |
| R6 | Ghép nhầm công ty (hai công ty khác nhau trùng `name_key`) | Thấp | Thấp | Chỉ khớp chính xác. Alias chỉnh được trong cấu hình. Giữ `company_name_raw`. |
| R7 | XSS từ JD lấy về | Thấp | Cao | Sanitize trước khi lưu, render bằng allowlist |
| R8 | Hai tiến trình ghi SQLite cùng lúc | Thấp | Thấp | Bật WAL + `busy_timeout=5000`. Web chỉ ghi `job_marks` và `crawl_requests`. |
| R9 | Máy ngủ hoặc tắt vào giờ gom | Cao | Thấp | Gom bù khi khởi động (SCRUM-16 AC2) |
| R10 | Glints: sitemap không có `lastmod`, không sắp theo ngày, nên mỗi lần gom phải đọc cả ~46 file (~2 phút). Lọc theo slug có thể sót tin mà tiêu đề không chứa từ khóa nào | Chắc chắn | Thấp | Chỉ tải chi tiết tin mới. Slug là tiêu đề đã bỏ dấu, nên khớp được với `normalizeSearch`. Nếu sót nhiều, cân nhắc tải hết rồi lọc theo `occupationalCategory`, nhưng như vậy phải tải ~4.600 tin, chi phí cao hơn nhiều. |
| R11 | Glints đổi robots.txt hoặc bỏ sitemap | Thấp | TB | PoliteHttpClient kiểm tra robots.txt. Không đọc được sitemap thì ném `LAYOUT_CHANGED`. |

---

## 11. Thứ tự làm và ước lượng sơ bộ

Đơn vị: ngày công Dev. Chưa tính phần web của EPIC 3.

| Bước | Hạng mục | Ước lượng | Story |
|---|---|---|---|
| 0 | Khung monorepo, schema + migration, config + validate, PoliteHttpClient, CrawlRunner, nhật ký | 3–4 | SCRUM-16, 17, 18 |
| 1 | ITviec, đồng thời chốt `JobRecord` chuẩn và bộ test fixture | 2 | SCRUM-10 |
| 2 | TopDev | 1 | SCRUM-11 |
| 3 | VietnamWorks | 1 | SCRUM-12 |
| 4 | TopCV, gồm lọc ngành và trích kỹ năng từ JD | 2 | SCRUM-13 |
| 5 | Glints: đọc sitemap, lọc theo slug, đọc JSON-LD trang chi tiết | 1,5 | SCRUM-23 |
| 6 | Mô hình công ty + watchlist + ghép alias | 2 | *Story mới (đề xuất)* |
| 7 | Career: SmartRecruiters (Bosch), WP (NashTech), Atom (Hilo) | 1,5 | SCRUM-15 |
| 8 | Career: Workday (DXC), JSON-LD links (Base), VNG | 3 | SCRUM-15 |
| 9 | Career: MISA (HTML riêng) | 1 | SCRUM-15 |
| — | Indeed | Dời sau MVP | SCRUM-14 |

---

## 12. ADR chi tiết

### ADR-001: Next.js + worker riêng, dùng chung SQLite
- **Bối cảnh:** một người dùng, chạy trên máy cá nhân, vài trăm tin mỗi ngày. Mỗi lần gom mất vài phút đến 15 phút. Stakeholder ưu tiên TypeScript (Next.js/NestJS).
- **Phương án:**
  - (A) Chỉ Next.js, cron chạy qua `instrumentation.ts`.
  - (B) Next.js + worker Node riêng.
  - (C) Next.js + NestJS.
- **Chọn B.** Crawl tách khỏi web: crawl lỗi không kéo web chết theo, và không bị chạy trùng khi `next dev` hot-reload. Chi phí thêm chỉ là một tiến trình. C quá nặng so với nhu cầu hiện tại.
- **Hệ quả:** hai tiến trình giao tiếp qua DB (`crawl_requests`), không có IPC riêng. **Điều kiện nâng lên NestJS:** cần nhiều người dùng hoặc đăng nhập, EPIC 4 cần job dài chạy qua queue (BullMQ + Redis), hoặc đưa lên server. Khi đó `packages/core` dùng lại nguyên vẹn.

### ADR-002: Lấy dữ liệu từ JSON-LD hoặc API trước, không dùng headless browser
- **Bối cảnh:** ITviec, TopDev, TopCV, Glints và Base có JSON-LD `JobPosting`. VNW, Bosch, DXC, NashTech có JSON API. Hilo có Atom feed.
- **Chọn:** thứ tự ưu tiên là API, rồi JSON-LD, rồi HTML selector. Không dùng Playwright trong MVP.
- **Hệ quả:** bộ cài nhẹ, ít bị gãy khi trang đổi giao diện. Không gom được trang chỉ render bằng JS mà không có API (FPT, Viettel), nhưng đã có watchlist bù lại.

### ADR-003: Không đăng nhập
- **Bối cảnh:** không nguồn nào bắt buộc đăng nhập. Lương ITviec đã có trong JSON-LD khi truy cập ẩn danh. Đăng nhập kéo theo rủi ro khóa tài khoản tìm việc thật của stakeholder, và ràng buộc điều khoản sử dụng chặt hơn.
- **Chọn:** không đăng nhập. `CrawlContext.session` để sẵn, luôn `undefined`.
- **Hệ quả:** sau 1 tuần chạy, đo tỉ lệ tin có lương theo từng nguồn. Nếu quá thấp thì cân nhắc cách nhập cookie: người dùng tự đăng nhập trên trình duyệt rồi xuất cookie, file cookie đặt quyền 600, không commit.

### ADR-004: Dời Indeed sau MVP
- **Bối cảnh:** request đầu tiên đã bị trả 403 kèm Cloudflare challenge. Indeed đã ngừng Publisher API.
- **Chọn:** dời sau MVP (stakeholder đã đồng ý 2026-11-23).
- **Hệ quả:** SCRUM-14 chuyển ra khỏi MVP. Tin của công ty nước ngoài tuyển tại VN phần lớn vẫn có trên ITviec, TopDev và VNW.

### ADR-005: Mô hình công ty và watchlist
- **Bối cảnh:** stakeholder muốn theo dõi 10 công ty, trong đó FPT và Viettel là tập đoàn. Một số trang career không gom được. Stakeholder muốn làm giàu dữ liệu công ty từ các nền tảng.
- **Chọn:** dùng 3 bảng `companies`, `company_aliases`, `company_source_profiles`, có quan hệ công ty mẹ–con. Giai đoạn 1 chỉ dùng dữ liệu công ty có sẵn trong tin (JSON-LD `hiringOrganization`, các trường công ty trong API VNW), **không gửi thêm request**. Giai đoạn 2 mới tải trang hồ sơ công ty trên từng nền tảng.
- **Hệ quả:** công ty không có trang career vẫn được theo dõi qua các trang việc làm. Yêu cầu này **chưa có story**, đề xuất PO tạo.

### ADR-006: Lưu toàn văn JD
- **Chọn:** lưu `description_html` (đã sanitize) và `description_text`. Mỗi tin khoảng 2–6 KB, 10.000 tin chưa tới 60 MB.
- **Hệ quả:** EPIC 4 dùng được dữ liệu này. Tin gốc bị gỡ thì JD vẫn còn.

### ADR-007: Nhật ký gom tin lưu trong DB
- **Chọn:** bảng `crawl_runs` / `crawl_source_results` là nhật ký cho người dùng, website đọc thẳng. `pino` ghi file chỉ để debug.
- **Hệ quả:** SCRUM-19 AC3 và AC6 lấy dữ liệu trực tiếp từ hai bảng này.

### ADR-008: Tìm kiếm không dấu nằm trong MVP
- **Chọn:** FTS5 trên cột `search_text` đã chuẩn hóa. Câu truy vấn cũng chuẩn hóa theo cùng cách.
- **Hệ quả:** khoảng 0,5 ngày công. SCRUM-20 giữ nguyên AC1.

### ADR-009: Glints lấy danh sách qua sitemap, không qua trang tìm kiếm

- **Bối cảnh:** PO bổ sung Glints ngày 2026-11-27 (SCRUM-23). Trang tìm kiếm `/vn/opportunities/jobs/explore?...` có sẵn dữ liệu đầy đủ trong `__NEXT_DATA__` (30 tin/trang, lọc được `CountryCode=VN`), nhưng robots.txt cấm `*/opportunities/jobs/explore?*`. Trang chi tiết tin được phép và có JSON-LD `JobPosting`. Glints công bố sitemap tin theo từng quốc gia.
- **Phương án:**
    - (A) Gọi trang tìm kiếm. Trái robots.txt và ràng buộc ở mục 5.2. Loại.
    - (B) Gọi GraphQL API mà trang tìm kiếm dùng. SA chưa kiểm tra. robots.txt không cấm đường dẫn API, nhưng dùng API để làm đúng việc robots.txt cấm là lách luật. Loại.
    - (C) Đọc sitemap `sitemap_job_vn_*.xml` rồi tải trang chi tiết.
- **Chọn C.** Luồng của adapter:
    1. Đọc `https://glints.com/sitemap_index.xml`, lấy các file `sitemap_job_vn_*.xml`.
    2. Lấy URL tin từ từng file. Bỏ bản `/vn/en/` vì trùng bản tiếng Việt. `sourceJobId` là UUID ở cuối URL. Không dùng `identifier.value` trong JSON-LD, vì đó không phải ID của tin.
    3. Lọc thô theo slug: đổi `-` thành khoảng trắng, so với `normalizeSearch` của `titleKeywords` và `excludeTitleKeywords`.
    4. Chỉ tải trang chi tiết của tin chưa có trong DB. Đọc JSON-LD. Cần cấp bậc thì đọc thêm `minYearsOfExperience`/`maxYearsOfExperience` trong `__NEXT_DATA__` của cùng trang, không gửi thêm request.
- **Hệ quả:**
    - Mỗi lần gom thêm ~46 request sitemap (~2 phút). Đây là ngoại lệ của `maxPages`.
    - Sitemap không có ngày, nên không dừng sớm được khi gặp tin cũ.
    - Nếu `titleKeywords` rỗng thì adapter ghi `skipped` kèm lý do, để tránh tải chi tiết ~4.600 tin.
    - Spike thấy nhiều tin thực tập và tin không thuộc IT có chữ "Engineer" (Sales Engineer, Mechanical Engineer). Bộ lọc `excludeTitleKeywords` và `occupationalCategory` xử lý được.

---

## 13. Câu hỏi còn mở

| # | Câu hỏi | Ai trả lời |
|---|---|---|
| Q1 | Thêm trạng thái "Bỏ qua" (SCRUM-22)? Schema đã có sẵn giá trị `skipped`. | Stakeholder |
| Q2 | Nhiều từ khóa trong cùng một mục là "HOẶC" (SCRUM-17)? Tài liệu này đang giả định là có. | Stakeholder |
| Q3 | Chấp nhận rủi ro điều khoản sử dụng của các trang việc làm (mục 2, R5)? | Stakeholder / PO |
| Q4 | Tạo story "Làm giàu dữ liệu công ty và watchlist" (ADR-005)? | PO |
| Q5 | Alias trong watchlist của FPT và Viettel đã đủ chưa? Danh sách hiện tại là bản đầu do SA đề xuất. | Stakeholder |
| Q6 | Glints nằm ở đâu trong thứ tự làm? SA đề xuất sau TopCV, trước trang career (mục 11). | PO |

---

## 14. Lịch sử thay đổi

| Ngày | Thay đổi |
|---|---|
| 2026-11-23 | Bản đầu: đánh giá 5 nguồn, trang career, kiến trúc, ADR-001 đến ADR-008 |
| 2026-12-07 | Thêm Glints theo yêu cầu PO (SCRUM-23): bảng đánh giá, ADR-009, R10–R11, bước 5 của thứ tự làm, Q6. Chuyển bản chính từ Confluence về repo. |
