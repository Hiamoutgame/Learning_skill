---
name: "Hệ Điều Hành Học Tập — Code & Tư Duy Hệ Thống"
description: "Skill tái sử dụng để học code hiểu sâu, đọc code người khác, debug, nắm thuật ngữ, và xây dựng tư duy hệ thống. Áp dụng cho mọi dự án, mọi ngôn ngữ."
---

# 🧠 HỆ ĐIỀU HÀNH HỌC TẬP — Code & Tư Duy Hệ Thống

> **Triết lý**: Không học để biết. Học để **hiểu tại sao**, **biết khi nào dùng**, và **biết cái gì sẽ sụp nếu thay đổi**.

---

## MỤC LỤC

1. [📖 Bảng Thuật Ngữ Theo Loại Dự Án](#phan-1--bang-thuat-ngu-theo-loai-du-an)
2. [🔍 Quy Trình Đọc & Phân Tích Code](#phan-2--quy-trinh-doc--phan-tich-code-code-reading-protocol)
3. [🧠 Hệ Thống Câu Hỏi Tự Vấn](#phan-3--he-thong-cau-hoi-tu-van-self-questioning-framework)
4. [🛠️ Quy Trình Debug & Giải Quyết Vấn Đề](#phan-4--quy-trinh-debug--giai-quyet-van-de)
5. [🤖 Prompt Templates — AI Tutor](#phan-5--prompt-templates--dung-ai-nhu-tutor)
6. [📅 Lịch Trình Học 3-4h/ngày](#phan-6--lich-trinh-hoc-3-4hngay)
7. [🗺️ Roadmap Cá Nhân 12 Tháng](#phan-7--roadmap-ca-nhan-12-thang)

---

# PHẦN 1 — 📖 BẢNG THUẬT NGỮ THEO LOẠI DỰ ÁN

> **Vấn đề giải quyết**: _"Thấy `string<T>` không biết đó là Generic. Thấy `Promise` không biết khác gì `fetch`. Muốn hỏi mà không biết gọi tên."_
>
> **Cách dùng**: Khi bắt đầu dự án mới hoặc gặp code lạ → xác định loại dự án → tra bảng tương ứng → học tên gọi chính xác.

## 1.1 Cách Phân Loại: Dự Án Nào → Cần Nhóm Thuật Ngữ Nào?

```
┌─────────────────────────────────────────────────────────────────────┐
│ Khi bạn quét code / bắt đầu dự án, hãy hỏi:                      │
│                                                                     │
│ "Dự án này CẦN gì nhất?"                                           │
│                                                                     │
│ ├─ Cần cấu trúc dữ liệu rõ ràng?    → Nhóm A: OOP & Type System  │
│ ├─ Dự án lớn, nhiều người?            → Nhóm B: Design Patterns    │
│ ├─ Có xử lý bất đồng bộ?             → Nhóm C: Async/Concurrency  │
│ ├─ Cần scale / chia module?           → Nhóm D: Architecture       │
│ ├─ Cần deploy / vận hành?             → Nhóm E: DevOps             │
│ └─ Cần bảo mật?                       → Nhóm F: Security           │
└─────────────────────────────────────────────────────────────────────┘
```

> **Quy tắc vàng**: Một dự án thực tế LUÔN cần nhiều nhóm. Dự án nhỏ cần A+C. Dự án lớn cần A+B+C+D+E+F.

---

## 1.2 Nhóm A: OOP & Type System

> Dùng khi: Cần cấu trúc code rõ ràng, tái sử dụng, dễ mở rộng.

| Thuật ngữ            | Tên tiếng Anh             | Giải thích 1 dòng                                        | Ví dụ nhanh                                                                                       | Khi nào dùng / Không dùng                              |
| -------------------- | ------------------------- | -------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| **Đóng gói**         | Encapsulation             | Giấu chi tiết bên trong, chỉ lộ interface                | `private _balance; get Balance()`                                                                 | Dùng: luôn luôn. Không dùng: data class đơn giản       |
| **Kế thừa**          | Inheritance               | Lớp con thừa hưởng hành vi lớp cha                       | `class Dog extends Animal`                                                                        | Dùng: quan hệ IS-A thật sự. Tránh: kế thừa sâu > 2 cấp |
| **Đa hình**          | Polymorphism              | Cùng method, hành vi khác nhau tùy object                | `animal.speak()` → "Gâu" hoặc "Meo"                                                               | Dùng: khi cần xử lý nhiều loại object giống nhau       |
| **Trừu tượng**       | Abstraction               | Ẩn complexity, chỉ lộ cái cần thiết                      | `interface IPayment { process() }`                                                                | Dùng: khi muốn tách "cái gì" khỏi "làm thế nào"        |
| **Kiểu tổng quát**   | Generic / Generic Type    | Code hoạt động với nhiều kiểu dữ liệu                    | `List<T>`, `function identity<T>(arg: T): T`                                                      | Dùng: khi logic giống nhau cho nhiều type              |
| **Interface**        | Interface                 | Hợp đồng — định nghĩa "phải có gì"                       | `interface ILogger { log(msg: string): void }`                                                    | Dùng: khi muốn swap implementation dễ dàng             |
| **Lớp trừu tượng**   | Abstract Class            | Class không thể tạo instance, chứa logic mặc định        | `abstract class Shape { abstract area(): number }`                                                | Dùng: khi muốn chia sẻ code + ép implement             |
| **Tiêm phụ thuộc**   | Dependency Injection (DI) | Truyền dependency từ bên ngoài vào thay vì tạo bên trong | `constructor(private logger: ILogger)`                                                            | Dùng: luôn cho service. Tránh: class util đơn giản     |
| **Nguyên tắc SOLID** | SOLID Principles          | 5 nguyên tắc thiết kế OOP                                | S-Single Responsibility, O-Open/Closed, L-Liskov, I-Interface Segregation, D-Dependency Inversion | Dùng: khi thiết kế class/module                        |

### ⚠️ Các cặp hay nhầm lẫn

| Cặp so sánh                     | Khác nhau ở đâu                                                                     | Nếu chọn sai thì sao?                                                          |
| ------------------------------- | ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| `Interface` vs `Abstract Class` | Interface = hợp đồng thuần túy (không logic). Abstract = có thể chứa logic mặc định | Dùng Abstract khi không cần → bị khóa vào 1 cây kế thừa, mất linh hoạt         |
| `Generic<T>` vs `any`           | Generic giữ type safety, `any` vứt type safety                                      | Dùng `any` → mất IntelliSense, bug runtime khó debug                           |
| `Composition` vs `Inheritance`  | Composition = HAS-A (chứa), Inheritance = IS-A (là)                                 | Kế thừa sai → Gorilla-Banana Problem (muốn chuối nhưng phải ôm cả con gorilla) |

---

## 1.3 Nhóm B: Design Patterns

> Dùng khi: Dự án lớn, nhiều người, cần giải pháp đã được chứng minh.

| Pattern            | Loại                | Giải thích 1 dòng                             | Khi nào dùng                                    | Nếu không dùng thì sao?                                               |
| ------------------ | ------------------- | --------------------------------------------- | ----------------------------------------------- | --------------------------------------------------------------------- |
| **Singleton**      | Creational          | Chỉ cho phép 1 instance duy nhất              | Database connection, Config manager             | Nhiều instance → xung đột data, tốn resource                          |
| **Factory Method** | Creational          | Tạo object mà không cần biết class cụ thể     | Khi type của object phụ thuộc điều kiện runtime | Hard-code `new ClassA()` khắp nơi → sửa 1 chỗ phải sửa n chỗ          |
| **Observer**       | Behavioral          | Object A thay đổi → tự thông báo cho B, C, D  | Event system, state management                  | Polling liên tục → tốn performance                                    |
| **Strategy**       | Behavioral          | Thay đổi thuật toán/logic tại runtime         | Payment methods, sorting algorithms             | if-else chồng chất, thêm case mới = sửa code cũ (vi phạm Open/Closed) |
| **Decorator**      | Structural          | Thêm chức năng mà không sửa class gốc         | Logging, caching, validation wrapping           | Sửa class gốc → phá vỡ Single Responsibility                          |
| **Repository**     | Structural (Domain) | Tách logic truy xuất data khỏi business logic | Data access layer                               | Business logic lẫn SQL → khó test, khó đổi database                   |
| **Middleware**     | Behavioral (Arch)   | Chain of handlers xử lý request tuần tự       | HTTP pipeline, Express middleware               | Logic auth/logging/error nằm rải rác → khó maintain                   |

### 💡 Quy tắc chọn Pattern

```
Hỏi: "Tui đang gặp vấn đề gì?"

├─ "Tạo object phức tạp/nhiều loại"       → Factory / Builder
├─ "Cần 1 instance duy nhất"              → Singleton
├─ "Thay đổi behavior runtime"            → Strategy
├─ "Thêm feature mà không sửa code cũ"   → Decorator
├─ "Thông báo khi state thay đổi"         → Observer
├─ "Tách data access khỏi logic"          → Repository
└─ "Xử lý chuỗi bước tuần tự"            → Middleware / Chain of Responsibility
```

---

## 1.4 Nhóm C: Async & Concurrency

> Dùng khi: Có I/O (API call, đọc file, database query), hoặc xử lý song song.

| Thuật ngữ          | Giải thích 1 dòng                                                  | Ví dụ                                       | Hay nhầm với               |
| ------------------ | ------------------------------------------------------------------ | ------------------------------------------- | -------------------------- |
| **Callback**       | Truyền function vào function khác, gọi khi xong                    | `fs.readFile('x', (err, data) => {})`       | Promise                    |
| **Promise**        | Object đại diện cho giá trị tương lai (pending/fulfilled/rejected) | `fetch('/api').then(res => res.json())`     | Observable                 |
| **Async/Await**    | Syntax sugar của Promise, viết code async nhìn như sync            | `const data = await fetch('/api')`          | Nó KHÔNG chạy sync thật    |
| **Event Loop**     | Cơ chế JS xử lý async — liên tục check call stack + callback queue | —                                           | Không phải multi-threading |
| **Race Condition** | 2+ process truy cập shared resource cùng lúc → kết quả sai         | 2 request cùng update balance               | —                          |
| **Debounce**       | Chỉ thực thi sau khi user ngừng trigger 1 khoảng thời gian         | Search input — chờ user gõ xong mới gọi API | Throttle                   |
| **Throttle**       | Giới hạn số lần thực thi trong 1 khoảng thời gian                  | Scroll event — tối đa 1 lần/100ms           | Debounce                   |

### ⚠️ Case kinh điển: Promise vs Fetch

```
❌ SAI khi hỏi: "Dùng Promise hay Fetch?"
✅ ĐÚNG: Promise là CƠ CHẾ (cách xử lý async). Fetch là API (cách gọi HTTP).
         Fetch TRẢ VỀ Promise. Chúng không phải 2 lựa chọn thay thế nhau.

Tương tự: "Dùng async/await hay axios?"
         → async/await là SYNTAX. axios là LIBRARY. axios trả về Promise, dùng với await.
```

---

## 1.5 Nhóm D: Architecture

> Dùng khi: Dự án cần scale, chia module, hoặc có nhiều team làm việc.

| Thuật ngữ                      | Giải thích 1 dòng                                    | Khi nào dùng                            | Trade-off                                          |
| ------------------------------ | ---------------------------------------------------- | --------------------------------------- | -------------------------------------------------- |
| **MVC**                        | Model-View-Controller. Tách data, UI, logic          | Web app truyền thống                    | Đơn giản nhưng Controller hay bị phình to          |
| **Clean Architecture**         | Tách business logic ra khỏi framework/DB             | Dự án cần thay đổi DB/framework dễ dàng | Nhiều layer → boilerplate ban đầu                  |
| **Microservices**              | Chia app thành nhiều service nhỏ, chạy độc lập       | Team lớn, cần deploy riêng từng phần    | Phức tạp: networking, data consistency, monitoring |
| **Monolith**                   | Toàn bộ app trong 1 codebase, 1 deployment           | Dự án nhỏ-vừa, team nhỏ, prototype      | Khó scale theo từng module riêng                   |
| **API Gateway**                | Điểm vào duy nhất cho tất cả client request          | Microservices                           | Single point of failure nếu không redundant        |
| **Event-Driven**               | Components giao tiếp qua events, không gọi trực tiếp | Realtime, loosely coupled systems       | Debug khó, flow không tuyến tính                   |
| **Domain-Driven Design (DDD)** | Thiết kế software xoay quanh business domain         | Domain phức tạp (banking, healthcare)   | Overkill cho CRUD app đơn giản                     |

---

## 1.6 Nhóm E: DevOps

> Dùng khi: Cần deploy, vận hành, tự động hóa pipeline.

| Thuật ngữ                               | Giải thích 1 dòng                                        | Tool phổ biến             | Bạn đã biết?       |
| --------------------------------------- | -------------------------------------------------------- | ------------------------- | ------------------ |
| **CI (Continuous Integration)**         | Tự động build + test mỗi khi push code                   | GitHub Actions, GitLab CI | ✅ Đã biết         |
| **CD (Continuous Delivery/Deployment)** | Tự động deploy lên staging/production                    | ArgoCD, GitHub Actions    | ❌ Chưa biết       |
| **Container**                           | Đóng gói app + dependencies vào 1 unit chạy được mọi nơi | Docker                    | ✅ Cơ bản          |
| **Orchestration**                       | Quản lý nhiều container: scale, healing, networking      | Kubernetes (K8s)          | ❌ Chưa biết       |
| **IaC (Infrastructure as Code)**        | Quản lý infra bằng code thay vì click UI                 | Terraform, Pulumi         | ❌ Chưa biết       |
| **Monitoring**                          | Theo dõi health, performance, log của hệ thống           | Prometheus, Grafana, ELK  | ❌ Chưa biết       |
| **Reverse Proxy**                       | Server trung gian nhận request rồi chuyển tới backend    | Nginx, Traefik            | 🟡 Có dùng khi VPS |
| **Load Balancer**                       | Phân tải request ra nhiều server                         | Nginx, HAProxy, Cloud LB  | ❌ Chưa biết       |

---

## 1.7 Nhóm F: Security (DevSecOps)

> Dùng khi: Cần bảo mật (mọi dự án production đều cần).

| Thuật ngữ                             | Giải thích 1 dòng                                      | Ví dụ tấn công / phòng thủ                        |
| ------------------------------------- | ------------------------------------------------------ | ------------------------------------------------- |
| **Authentication (AuthN)**            | Xác minh "bạn là ai"                                   | Login, JWT, OAuth                                 |
| **Authorization (AuthZ)**             | Xác minh "bạn được phép làm gì"                        | RBAC, ABAC, Policy                                |
| **OWASP Top 10**                      | 10 lỗ hổng bảo mật web phổ biến nhất                   | SQL Injection, XSS, CSRF...                       |
| **SQL Injection**                     | Chèn SQL qua input để hack database                    | `' OR 1=1 --` → Dùng parameterized queries        |
| **XSS (Cross-Site Scripting)**        | Chèn JS độc vào trang web                              | `<script>steal(cookie)</script>` → Sanitize input |
| **CSRF (Cross-Site Request Forgery)** | Lừa user gửi request không mong muốn                   | Token CSRF, SameSite cookie                       |
| **Secret Management**                 | Quản lý API keys, passwords an toàn                    | Vault, AWS Secrets Manager. KHÔNG hardcode        |
| **SAST / DAST**                       | Quét code (SAST) hoặc app đang chạy (DAST) tìm lỗ hổng | SonarQube, OWASP ZAP                              |

---

---

# PHẦN 2 — 🔍 QUY TRÌNH ĐỌC & PHÂN TÍCH CODE (Code Reading Protocol)

> **Vấn đề giải quyết**: _"Đọc code người khác bị confused, không hiểu tại sao họ viết vậy."_
>
> **Khi nào dùng**: Mỗi khi mở repo mới, review PR, hoặc đọc code open source.

## Quy Trình 5 Bước: S-T-N-W-R

### Bước 1: SCAN — Nhìn Tổng Thể

```
Mục tiêu: Hiểu "con voi" trước khi sờ từng phần.

Checklist:
□ Đọc README.md — dự án này làm gì?
□ Nhìn cấu trúc folder — họ tổ chức code kiểu gì?
    ├── Theo feature? (feature-based: /auth, /payment, /user)
    ├── Theo layer? (layer-based: /controllers, /services, /models)
    └── Theo domain? (DDD: /bounded-contexts/...)
□ Tìm entry point — code bắt đầu chạy từ đâu?
    ├── Frontend: main.ts / index.tsx / App.vue
    ├── Backend: server.ts / Program.cs / app.ts
    └── Xem package.json scripts hoặc Dockerfile CMD
□ Đọc config files — dùng công nghệ gì?
    ├── package.json → dependencies
    ├── tsconfig.json → TypeScript config
    ├── docker-compose.yml → services
    └── .env.example → biến môi trường
```

### Bước 2: TRACE — Theo Dấu Luồng Dữ Liệu

```
Mục tiêu: Hiểu DATA chảy từ đâu tới đâu.

Cách làm:
1. Chọn 1 feature cụ thể (VD: "User login")
2. Bắt đầu từ điểm vào (route/endpoint/button click)
3. Đi theo call chain:
   Request → Controller/Handler → Service → Repository → Database
   → Response ← Controller ← Service ← Repository ← Database
4. Ghi chú: data bị biến đổi (transform) ở đâu? Validate ở đâu?

Câu hỏi cần trả lời:
- Input từ đâu vào?
- Qua bao nhiêu layer?
- Output ra ở đâu?
- Error được xử lý ở layer nào?
```

### Bước 3: NAME — Gọi Tên Pattern/Concept

```
Mục tiêu: Đặt TÊN cho thứ bạn đang nhìn thấy.

Khi thấy:                           Gọi tên là:
─────────────────────────────────────────────────────
class chỉ có 1 instance             → Singleton Pattern
function nhận function làm param    → Higher-Order Function
class nhận dependency qua constructor → Dependency Injection
object bọc object khác, thêm logic  → Decorator Pattern
file tách riêng xử lý DB            → Repository Pattern
middleware chain xử lý tuần tự      → Chain of Responsibility
<T> trong khai báo                   → Generic Type
interface + nhiều class implement   → Polymorphism / Strategy
.pipe() chain nhiều operator         → Pipeline Pattern
```

> **Nếu không biết tên**: dùng Prompt Template ở Phần 5 để hỏi AI.

### Bước 4: WHY — Hỏi "Tại Sao" + "Nếu Thay Đổi Thì Sao"

```
Đây là bước QUAN TRỌNG NHẤT. Hỏi 3 câu:

❓ Câu 1: "TẠI SAO dùng cách này?"
   → Tìm vấn đề mà pattern/approach này giải quyết
   → VD: "Tại sao dùng Repository Pattern?"
   → Trả lời: Để tách DB logic ra, dễ test (mock DB), dễ đổi DB.

❓ Câu 2: "NẾU THAY ĐỔI thì cái gì sụp?"
   → VD: "Nếu bỏ Repository, gọi DB trực tiếp trong Controller?"
   → Trả lời: Controller phình to, không test được, đổi DB = sửa mọi controller.

❓ Câu 3: "CÓ CÁCH NÀO KHÁC KHÔNG?"
   → VD: "Ngoài Repository, có thể dùng Active Record Pattern"
   → So sánh: Active Record đơn giản hơn nhưng coupling tight hơn.
```

### Bước 5: RELATE — Liên Hệ & Ghi Chú

```
Mục tiêu: Kết nối kiến thức mới với kiến thức cũ → nhớ lâu hơn.

Cách làm:
1. "Cái này GIỐNG gì mình đã biết?"
   → VD: Observer Pattern trong C# giống EventEmitter trong Node.js
2. "Cái này KHÁC gì với cái tương tự?"
   → VD: Abstract Class (C#) vs Interface (C#) — Abstract có thể chứa logic
3. Ghi vào Learning Log (Phần 6):
   - Hôm nay học được gì?
   - Thuật ngữ mới nào?
   - Cập nhật Bảng Thuật Ngữ (Phần 1) nếu cần
```

---

---

# PHẦN 3 — 🧠 HỆ THỐNG CÂU HỎI TỰ VẤN (Self-Questioning Framework)

> **Vấn đề giải quyết**: _"Biết syntax nhưng thiếu tư duy thiết kế"_ + _"Học xong hay quên"_
>
> **Triết lý**: Bộ não nhớ lâu nhất khi buộc phải **TỰ TÌM CÂU TRẢ LỜI** (Active Recall) thay vì đọc lại.

## 3.1 Feynman Technique — Học Bằng Cách Dạy

```
Quy trình 4 bước:

┌────────────────────────────────────────────────────────────┐
│ Bước 1: CHỌN concept muốn học                              │
│         VD: "Dependency Injection"                         │
│                                                            │
│ Bước 2: GIẢI THÍCH như đang dạy 1 đứa trẻ 12 tuổi         │
│         - Không dùng jargon                                │
│         - Dùng ví dụ đời thường                            │
│         VD: "Thay vì tự nấu ăn, bạn gọi ship. Đồ ăn là   │
│         dependency. Bạn không cần biết nấu, chỉ cần biết   │
│         gọi từ đâu."                                       │
│                                                            │
│ Bước 3: TÌM LỖ HỔNG — chỗ nào giải thích không được?       │
│         → ĐÓ là chỗ bạn chưa hiểu thật sự                 │
│         VD: "Hmm, nhưng tại sao không tạo trực tiếp        │
│         trong class luôn?" → Chưa hiểu coupling/testing    │
│                                                            │
│ Bước 4: QUAY LẠI học chỗ thiếu, rồi giải thích lại         │
└────────────────────────────────────────────────────────────┘
```

## 3.2 Socratic Questioning — 6 Loại Câu Hỏi Đào Sâu

Khi gặp BẤT KỲ concept nào, xoay vòng 6 loại câu hỏi:

| #   | Loại câu hỏi                  | Template                          | Ví dụ với "Microservices"                                                         |
| --- | ----------------------------- | --------------------------------- | --------------------------------------------------------------------------------- |
| 1   | **Clarification** (Làm rõ)    | "Khi nói X, ý chính xác là gì?"   | "Microservices cụ thể khác monolith ở điểm nào?"                                  |
| 2   | **Assumption** (Giả định)     | "Giả định ẩn đằng sau X là gì?"   | "Giả định: mỗi service cần team riêng — đúng không?"                              |
| 3   | **Evidence** (Bằng chứng)     | "Bằng chứng nào cho thấy X đúng?" | "Dự án nào thành công nhờ microservices? Dự án nào thất bại?"                     |
| 4   | **Viewpoint** (Góc nhìn khác) | "Người phản đối X sẽ nói gì?"     | "Người ủng hộ Monolith sẽ argue thế nào?"                                         |
| 5   | **Implication** (Hệ quả)      | "Nếu X đúng, thì hệ quả là gì?"   | "Nếu dùng microservices → cần monitoring, service mesh, CI/CD riêng từng service" |
| 6   | **Meta** (Câu hỏi về câu hỏi) | "Tại sao câu hỏi này quan trọng?" | "Hiểu điều này ảnh hưởng gì tới cách tui thiết kế hệ thống?"                      |

## 3.3 Elaborative Interrogation — Hỏi "Tại Sao Đúng?"

```
Với MỌI kiến thức mới, hỏi: "TẠI SAO điều này đúng/hoạt động?"

VD 1: "Tại sao async/await hoạt động?"
→ Vì JS dùng Event Loop: main thread chạy sync, async task đẩy vào
  callback queue, Event Loop kiểm tra khi call stack rỗng thì đưa vào.

VD 2: "Tại sao Dependency Injection giúp test dễ hơn?"
→ Vì khi inject interface, test có thể truyền Mock object vào thay vì
  real database. Không cần DB thật để test business logic.

VD 3: "Tại sao Docker container nhẹ hơn VM?"
→ Vì container share kernel với host OS, chỉ đóng gói app layer.
  VM phải đóng gói cả guest OS → nặng hơn nhiều.
```

## 3.4 Spaced Repetition & Active Recall — Chống Quên

```
ĐƯỜNG CONG QUÊN (Ebbinghaus Forgetting Curve):
─────────────────────────────────────────
Sau 1 giờ:    nhớ 44%
Sau 1 ngày:   nhớ 33%
Sau 1 tuần:   nhớ 25%
Sau 1 tháng:  nhớ 21%

GIẢI PHÁP — Ôn lại theo chu kỳ:

Lần 1: Ngay sau khi học (viết note)
Lần 2: Sau 1 ngày
Lần 3: Sau 3 ngày
Lần 4: Sau 7 ngày
Lần 5: Sau 14 ngày
Lần 6: Sau 30 ngày

CÁCH ÔN — Active Recall (KHÔNG đọc lại note):
1. Che đáp án, tự nhớ lại
2. Viết ra giấy/gõ ra trước
3. SO SÁNH với note gốc
4. Đánh dấu: ✅ nhớ rõ | 🟡 nhớ mập mờ | ❌ quên
5. Lần ôn sau: tập trung vào 🟡 và ❌
```

---

---

# PHẦN 4 — 🛠️ QUY TRÌNH DEBUG & GIẢI QUYẾT VẤN ĐỀ

> **Vấn đề giải quyết**: _"Không biết debug, gặp lỗi là bí."_
>
> **Tư duy nền tảng**: Bug là **TRIỆU CHỨNG**. Nhiệm vụ là tìm **NGUYÊN NHÂN GỐC** (Root Cause).

## Quy Trình 6 Bước: R-I-H-T-F-L

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   Bước 1: REPRODUCE                                            │
│   "Tui có thể tái hiện lỗi 100% không?"                        │
│   ├── Ghi lại chính xác: input gì, bước nào, output gì         │
│   ├── Lỗi có xảy ra mỗi lần không? Hay random?                 │
│   └── Random → có thể race condition hoặc state-dependent       │
│                                                                 │
│   Bước 2: ISOLATE                                               │
│   "Lỗi nằm ở ĐÂU?"                                             │
│   ├── Binary Search Debugging:                                  │
│   │   Comment 50% code → lỗi còn không?                         │
│   │   ├── Còn → lỗi ở 50% còn lại                              │
│   │   └── Hết → lỗi ở 50% đã comment                           │
│   │   → Lặp lại cho đến khi tìm ra dòng gây lỗi                │
│   ├── Console.log / breakpoint tại các boundary:                │
│   │   Controller → Service → Repository → Database              │
│   │   Data đúng tới đâu? Sai từ đâu?                           │
│   └── Check: lỗi ở Frontend hay Backend? Client hay Server?     │
│                                                                 │
│   Bước 3: HYPOTHESIZE                                           │
│   "Tui NGHĨ lỗi vì..."                                         │
│   ├── Viết ra 2-3 giả thuyết cụ thể                            │
│   ├── VD: "Tui nghĩ lỗi vì API trả về null khi user chưa có    │
│   │   profile, và frontend không handle null case"               │
│   └── Xếp hạng: giả thuyết nào có khả năng cao nhất?            │
│                                                                 │
│   Bước 4: TEST                                                  │
│   "Giả thuyết này đúng không?"                                  │
│   ├── Test giả thuyết #1 trước (khả năng cao nhất)              │
│   ├── Thêm log / breakpoint / unit test để kiểm chứng           │
│   ├── Đúng → sang Bước 5                                       │
│   └── Sai → quay lại Bước 3 với giả thuyết tiếp theo            │
│                                                                 │
│   Bước 5: FIX                                                   │
│   "Sửa đúng chỗ, đúng cách"                                    │
│   ├── Fix root cause, KHÔNG fix triệu chứng                     │
│   ├── Viết test để đảm bảo lỗi không quay lại (regression)     │
│   └── Review: fix này có gây side effect ở chỗ khác không?      │
│                                                                 │
│   Bước 6: LEARN                                                 │
│   "Ghi lại để không gặp lại"                                    │
│   ├── Lỗi gì? Nguyên nhân gì? Fix thế nào?                     │
│   ├── Pattern: loại lỗi này có thể xảy ra ở đâu khác?          │
│   └── Cập nhật checklist cá nhân                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Bảng Phân Loại Lỗi Thường Gặp

| Loại lỗi              | Triệu chứng                        | Nguyên nhân phổ biến                         | Debug strategy                        |
| --------------------- | ---------------------------------- | -------------------------------------------- | ------------------------------------- |
| **Syntax Error**      | Code không chạy được               | Thiếu dấu, sai keyword                       | Đọc error message, IDE highlight      |
| **Runtime Error**     | Crash khi chạy                     | null/undefined, out of bounds, type mismatch | Stack trace → tìm dòng gây lỗi        |
| **Logic Error**       | Chạy nhưng sai kết quả             | Sai điều kiện, sai thuật toán                | Console.log giá trị tại mỗi bước      |
| **Async Error**       | Dữ liệu undefined lúc có lúc không | Không await, race condition                  | Kiểm tra await, thêm loading state    |
| **Integration Error** | Từng phần đúng, ghép lại sai       | API contract không khớp, format data khác    | Log data tại boundary giữa 2 hệ thống |

---

---

# PHẦN 5 — 🤖 PROMPT TEMPLATES — DÙNG AI NHƯ TUTOR

> **Quy tắc quan trọng**: KHÔNG bao giờ copy-paste AI answer mà không hiểu. Luôn dùng AI như TUTOR (hỏi-đáp-tranh luận), KHÔNG phải như ANSWER MACHINE.

## Template 1: Gặp Code Lạ — "Đây Là Cái Gì?"

```
CONTEXT: Tui đang đọc code [ngôn ngữ] và gặp đoạn này:
[paste code]

HỎI:
1. Tên gọi chính xác của pattern/concept đang dùng ở đây là gì?
2. Giải thích từng phần: dòng nào làm gì?
3. TẠI SAO tác giả chọn cách này? Vấn đề gì đang được giải quyết?
4. Nếu THAY ĐỔI [phần X] thì hậu quả là gì?
5. Có cách nào KHÁC để đạt kết quả tương tự không? So sánh trade-off.
```

## Template 2: Học Concept Mới — "Feynman Drill"

```
CONCEPT: [tên concept]

HỎI (theo Feynman Technique):
1. Giải thích [concept] như đang nói cho đứa trẻ 12 tuổi hiểu.
2. Cho 1 ví dụ đời thường (không liên quan code).
3. Cho 1 ví dụ code thực tế ngắn gọn ([ngôn ngữ]).
4. [Concept] này giải quyết VẤN ĐỀ GÌ? Trước khi có nó, người ta làm thế nào?
5. Khi nào KHÔNG nên dùng [concept]? Dùng sai thì sao?
6. So sánh với [concept tương tự] — khác nhau ở đâu?
```

## Template 3: Debug — "Tui Bí Rồi, Nhưng Đây Là Giả Thuyết Của Tui"

```
BUG: [mô tả lỗi]
ERROR MESSAGE: [paste error nếu có]
CODE: [paste đoạn code liên quan]

PHÂN TÍCH CỦA TUI:
- Tui đã thử: [liệt kê các bước đã thử]
- Giả thuyết của tui: [viết giả thuyết]
- Tui nghĩ lỗi ở: [chỉ ra chỗ nghi ngờ]

HỎI:
1. Giả thuyết của tui đúng không? Nếu sai thì tại sao?
2. Root cause thật sự là gì?
3. Tui nên thêm log/breakpoint ở đâu để xác nhận?
4. Fix đúng cách là gì? (đừng fix triệu chứng)
5. Pattern này có thể gây lỗi tương tự ở chỗ khác không?
```

## Template 4: Review Kiến Thức — "Quiz Tui Đi"

```
TOPIC: [chủ đề muốn kiểm tra]
LEVEL: [beginner / intermediate / advanced]

YÊU CẦU:
1. Hỏi tui 5 câu hỏi về [topic].
2. Bắt đầu từ dễ → khó.
3. ĐỪNG cho đáp án cho đến khi tui trả lời.
4. Sau khi tui trả lời, chấm điểm + giải thích chỗ sai.
5. Cho 1 câu hỏi follow-up dựa trên chỗ tui yếu nhất.
```

## Template 5: Thiết Kế Hệ Thống — "Tui Muốn Build X"

```
DỰ ÁN: [mô tả ngắn dự án]
STACK: [ngôn ngữ / framework đang dùng]
QUY MÔ: [nhỏ / vừa / lớn]

HỎI:
1. Architecture nào phù hợp? Tại sao?
2. Nên chia thành bao nhiêu module/service? Ranh giới ở đâu?
3. Design patterns nào nên áp dụng ở chỗ nào?
4. Nếu dự án scale lên 10x user, cần thay đổi gì?
5. Những cái bẫy (pitfall) phổ biến với dự án kiểu này?
```

## Template 6: So Sánh — "Cái Này vs Cái Kia"

```
SO SÁNH: [A] vs [B]
CONTEXT: Tui đang làm [mô tả dự án/tình huống]

HỎI:
1. Liệt kê khác biệt chính (bảng so sánh).
2. Trong context của tui, nên chọn cái nào? Tại sao?
3. Chọn sai thì hậu quả gì?
4. Có tình huống nào cần dùng CẢ HAI không?
```

---

---

# PHẦN 6 — 📅 LỊCH TRÌNH HỌC 3-4H/NGÀY

## Khung Thời Gian Mỗi Ngày

```
┌─────────────────────────────────────────────────────────────┐
│                    3-4 GIỜ HỌC MỖI NGÀY                    │
│                                                             │
│  ⏰ 00:00 - 00:30  │  🔄 MORNING REVIEW (30 phút)         │
│  ────────────────────────────────────────                    │
│  Ôn lại note hôm qua bằng Active Recall:                   │
│  - Che note, tự nhớ lại concept đã học                      │
│  - Viết lại thuật ngữ mới + định nghĩa                     │
│  - Đánh dấu: ✅ nhớ | 🟡 mập mờ | ❌ quên                 │
│  - Review theo Spaced Repetition schedule                   │
│                                                             │
│  ⏰ 00:30 - 01:30  │  📚 DEEP STUDY (60 phút)             │
│  ────────────────────────────────────────                    │
│  Học concept mới (theo Roadmap Phần 7):                     │
│  - Đọc tài liệu / xem video                               │
│  - Áp dụng Feynman: tự giải thích lại                      │
│  - Áp dụng Socratic: hỏi 6 loại câu hỏi                   │
│  - Dùng AI Tutor (Template 2) khi cần                       │
│                                                             │
│  ⏰ 01:30 - 02:00  │  👀 CODE READING (30 phút)           │
│  ────────────────────────────────────────                    │
│  Đọc code open source / code đồng nghiệp:                  │
│  - Áp dụng Protocol S-T-N-W-R (Phần 2)                     │
│  - Ghi lại pattern + thuật ngữ mới vào Bảng (Phần 1)       │
│  Gợi ý repos:                                              │
│    · express (Node.js): middleware, routing                  │
│    · dotnet/aspnetcore (C#): DI, middleware                  │
│    · nestjs (TypeScript): decorators, modules, DI            │
│                                                             │
│  ⏰ 02:00 - 03:00  │  💻 PRACTICE (60 phút)               │
│  ────────────────────────────────────────                    │
│  Làm dự án cá nhân:                                        │
│  - Áp dụng concept vừa học vào dự án                        │
│  - Khi gặp bug: dùng Protocol R-I-H-T-F-L (Phần 4)        │
│  - Khi gặp code lạ: dùng AI Tutor (Template 1)             │
│                                                             │
│  ⏰ 03:00 - 03:30  │  📝 REFLECTION (30 phút)             │
│  ────────────────────────────────────────                    │
│  Viết Learning Log:                                        │
│  - Hôm nay học được gì?                                     │
│  - Thuật ngữ mới nào? (cập nhật Bảng Phần 1)               │
│  - Chỗ nào chưa hiểu? (ghi để hỏi AI / hôm sau tìm hiểu)  │
│  - 1 điều bất ngờ / thú vị nhất hôm nay?                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## Template Learning Log Hàng Ngày

```markdown
# Learning Log — [YYYY-MM-DD]

## 📚 Concept đã học

- [Concept 1]: [giải thích ngắn bằng lời mình]
- [Concept 2]: [giải thích ngắn bằng lời mình]

## 🔤 Thuật ngữ mới

| Thuật ngữ | Nghĩa        | Ví dụ     |
| --------- | ------------ | --------- |
| [term]    | [definition] | [example] |

## 👀 Code Reading

- Repo: [tên repo]
- File: [file đã đọc]
- Pattern nhận ra: [pattern name]
- Điều thú vị: [...]

## ❓ Chưa hiểu / Cần tìm hiểu thêm

- [ ] [câu hỏi 1]
- [ ] [câu hỏi 2]

## 💡 Insight / Bất ngờ

- [điều thú vị nhất hôm nay]

## 📊 Đánh giá bản thân (1-5 ⭐)

- Hiểu sâu: ⭐⭐⭐☆☆
- Năng lượng: ⭐⭐⭐⭐☆
- Kỷ luật: ⭐⭐⭐⭐⭐
```

---

---

# PHẦN 7 — 🗺️ ROADMAP CÁ NHÂN 12 THÁNG

> **Xuất phát điểm**: OOP ✅, Docker cơ bản ✅, VPS deploy ✅, CI ✅
> **Đích đến**: Senior Developer / Tech Lead → DevOps / DevSecOps

```
Tháng     Phase            Focus                            Kết quả mong đợi
───────────────────────────────────────────────────────────────────────────────

 1-2      CONSOLIDATE      Hệ thống lại nền tảng            Giải thích được MỌI
          (Củng cố)        ├── Design Patterns (7 pattern    concept cho người khác.
                           │   core ở Bảng B)                Code có cấu trúc rõ ràng.
                           ├── SOLID principles (thực hành)
                           ├── Clean Code principles
                           └── TypeScript advanced
                               (Generics, Utility Types,
                                Conditional Types)

 3-4      ARCHITECTURE     Tư duy thiết kế hệ thống         Tự thiết kế architecture
          (Kiến trúc)      ├── Clean Architecture            cho dự án mới.
                           ├── Domain-Driven Design (DDD)    Biết trade-off của mỗi
                           │   basics                        lựa chọn.
                           ├── System Design fundamentals
                           │   (caching, load balancing,
                           │    database scaling)
                           └── Testing strategy
                               (Unit → Integration →
                                E2E, TDD basics)

 5-6      DEVOPS           Tự động hóa & vận hành            Tự build CI/CD pipeline
          (Vận hành)       ├── CD (Continuous Deployment)     end-to-end.
                           │   ArgoCD / GitHub Actions        Deploy multi-container
                           ├── Docker Compose nâng cao        app lên production.
                           ├── Kubernetes cơ bản
                           │   (Pod, Service, Deployment,
                           │    ConfigMap, Secret)
                           └── IaC basics (Terraform)

 7-8      OBSERVABILITY    Giám sát & xử lý sự cố           Dựng được monitoring
          (Quan sát)       ├── Monitoring                    stack hoàn chỉnh.
                           │   (Prometheus + Grafana)         Biết đọc metrics,
                           ├── Logging                       trace bug production.
                           │   (ELK hoặc Loki)
                           ├── Tracing
                           │   (Jaeger / OpenTelemetry)
                           └── Alerting & On-call basics

 9-10     SECURITY         Bảo mật từ code đến infra         Hiểu OWASP Top 10.
          (DevSecOps)      ├── OWASP Top 10 thực hành        Tích hợp security vào
                           ├── AuthN/AuthZ deep dive          CI/CD pipeline.
                           │   (OAuth2, OIDC, RBAC)
                           ├── Secret management
                           │   (Vault / AWS Secrets)
                           ├── SAST/DAST integration
                           │   (SonarQube, Trivy, ZAP)
                           └── Container security
                               (image scanning, runtime)

 11-12    CLOUD & SCALE    Hạ tầng cloud & mở rộng           Deploy app lên cloud
          (Đám mây)        ├── Cloud provider (AWS hoặc      với IaC.
                           │   Azure — chọn 1 đi sâu)        Hiểu cost optimization.
                           ├── Managed services               Sẵn sàng phỏng vấn
                           │   (RDS, S3, SQS, Lambda...)     Senior / DevOps.
                           ├── K8s nâng cao
                           │   (Helm, Ingress, HPA,
                           │    Service Mesh)
                           └── System Design interview
                               prep (thiết kế Twitter,
                               URL shortener, chat app...)
```

## Milestone Check — Tự Đánh Giá Cuối Mỗi Phase

```
Sau mỗi 2 tháng, tự hỏi:

□ Tui có thể GIẢI THÍCH mọi concept trong phase này cho người khác không?
  (Feynman Test)

□ Tui có thể ĐỌC CODE liên quan và hiểu TẠI SAO họ làm vậy không?
  (Code Reading Protocol)

□ Tui có thể TỰ BUILD 1 project áp dụng kiến thức phase này không?
  (Practical Application)

□ Tui có thể TRẢ LỜI câu hỏi phỏng vấn về phase này không?
  (Interview Ready)

Nếu có 1 câu trả lời "KHÔNG" → Dành thêm 1-2 tuần consolidate trước khi sang phase mới.
```

---

---

# PHỤ LỤC — 🔧 HƯỚNG DẪN SỬ DỤNG NHANH

## Tình Huống 1: Mở repo mới → không biết bắt đầu từ đâu

```
1. Dùng Phần 2 Bước 1 (SCAN) → hiểu tổng thể
2. Dùng Phần 2 Bước 2 (TRACE) → theo 1 feature flow
3. Gặp code lạ? → Dùng Phần 5 Template 1 hỏi AI
4. Thuật ngữ mới? → Tra Phần 1, cập nhật bảng
```

## Tình Huống 2: Gặp bug → bí

```
1. Dùng Phần 4 (Debug Protocol) → đi từng bước R-I-H-T-F-L
2. Nếu vẫn bí sau Bước 3 → Dùng Phần 5 Template 3 hỏi AI
3. Sau khi fix → Viết vào Learning Log (Phần 6)
```

## Tình Huống 3: Học concept mới → sợ quên

```
1. Dùng Phần 3.1 (Feynman) → giải thích bằng lời mình
2. Dùng Phần 3.2 (Socratic) → hỏi 6 loại câu hỏi
3. Ghi vào Learning Log (Phần 6) → review theo Spaced Repetition (Phần 3.4)
```

## Tình Huống 4: Muốn build dự án mới → không biết thiết kế

```
1. Dùng Phần 5 Template 5 → hỏi AI về architecture
2. Tra Phần 1 Nhóm D (Architecture) + Nhóm B (Design Patterns)
3. Dùng Phần 3.2 câu hỏi Implication → "Nếu chọn X, hệ quả là gì?"
```

---

> **Lời nhắn cuối**: Skill này không phải đọc 1 lần rồi cất. Nó là **công cụ hàng ngày**. Mở ra, dùng quy trình, ghi chú, cập nhật bảng thuật ngữ. Kiến thức chỉ thành của bạn khi bạn **dùng nó**.
