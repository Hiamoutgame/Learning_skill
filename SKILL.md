---
name: "Hệ Điều Hành Học Tập — Code & Tư Duy Hệ Thống"
description: "Skill tái sử dụng để học code hiểu sâu, đọc code người khác, debug, nắm thuật ngữ, và xây dựng tư duy hệ thống. Áp dụng cho mọi dự án, mọi ngôn ngữ."
---

# 🧠 HỆ ĐIỀU HÀNH HỌC TẬP — Code & Tư Duy Hệ Thống

> **Triết lý**: Không học để biết. Học để **hiểu tại sao**, **biết khi nào dùng**, và **biết cái gì sẽ sụp nếu thay đổi**.

---

## MỤC LỤC
1. 📖 BẢNG THUẬT NGỮ THEO LOẠI DỰ Á
2. [🤖 Prompt Templates — AI Tutor](#phan-5--prompt-templates--dung-ai-nhu-tutor)


---

# PHẦN 1 — 📖 BẢNG THUẬT NGỮ THEO LOẠI DỰ ÁN

> **Vấn đề giải quyết**: *"Thấy `string<T>` không biết đó là Generic. Thấy `Promise` không biết khác gì `fetch`. Muốn hỏi mà không biết gọi tên."*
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

| Thuật ngữ | Tên tiếng Anh | Giải thích 1 dòng | Ví dụ nhanh | Khi nào dùng / Không dùng |
|---|---|---|---|---|
| **Đóng gói** | Encapsulation | Giấu chi tiết bên trong, chỉ lộ interface | `private _balance; get Balance()` | Dùng: luôn luôn. Không dùng: data class đơn giản |
| **Kế thừa** | Inheritance | Lớp con thừa hưởng hành vi lớp cha | `class Dog extends Animal` | Dùng: quan hệ IS-A thật sự. Tránh: kế thừa sâu > 2 cấp |
| **Đa hình** | Polymorphism | Cùng method, hành vi khác nhau tùy object | `animal.speak()` → "Gâu" hoặc "Meo" | Dùng: khi cần xử lý nhiều loại object giống nhau |
| **Trừu tượng** | Abstraction | Ẩn complexity, chỉ lộ cái cần thiết | `interface IPayment { process() }` | Dùng: khi muốn tách "cái gì" khỏi "làm thế nào" |
| **Kiểu tổng quát** | Generic / Generic Type | Code hoạt động với nhiều kiểu dữ liệu | `List<T>`, `function identity<T>(arg: T): T` | Dùng: khi logic giống nhau cho nhiều type |
| **Interface** | Interface | Hợp đồng — định nghĩa "phải có gì" | `interface ILogger { log(msg: string): void }` | Dùng: khi muốn swap implementation dễ dàng |
| **Lớp trừu tượng** | Abstract Class | Class không thể tạo instance, chứa logic mặc định | `abstract class Shape { abstract area(): number }` | Dùng: khi muốn chia sẻ code + ép implement |
| **Tiêm phụ thuộc** | Dependency Injection (DI) | Truyền dependency từ bên ngoài vào thay vì tạo bên trong | `constructor(private logger: ILogger)` | Dùng: luôn cho service. Tránh: class util đơn giản |
| **Nguyên tắc SOLID** | SOLID Principles | 5 nguyên tắc thiết kế OOP | S-Single Responsibility, O-Open/Closed, L-Liskov, I-Interface Segregation, D-Dependency Inversion | Dùng: khi thiết kế class/module |

### ⚠️ Các cặp hay nhầm lẫn

| Cặp so sánh | Khác nhau ở đâu | Nếu chọn sai thì sao? |
|---|---|---|
| `Interface` vs `Abstract Class` | Interface = hợp đồng thuần túy (không logic). Abstract = có thể chứa logic mặc định | Dùng Abstract khi không cần → bị khóa vào 1 cây kế thừa, mất linh hoạt |
| `Generic<T>` vs `any` | Generic giữ type safety, `any` vứt type safety | Dùng `any` → mất IntelliSense, bug runtime khó debug |
| `Composition` vs `Inheritance` | Composition = HAS-A (chứa), Inheritance = IS-A (là) | Kế thừa sai → Gorilla-Banana Problem (muốn chuối nhưng phải ôm cả con gorilla) |

---

## 1.3 Nhóm B: Design Patterns

> Dùng khi: Dự án lớn, nhiều người, cần giải pháp đã được chứng minh.

| Pattern | Loại | Giải thích 1 dòng | Khi nào dùng | Nếu không dùng thì sao? |
|---|---|---|---|---|
| **Singleton** | Creational | Chỉ cho phép 1 instance duy nhất | Database connection, Config manager | Nhiều instance → xung đột data, tốn resource |
| **Factory Method** | Creational | Tạo object mà không cần biết class cụ thể | Khi type của object phụ thuộc điều kiện runtime | Hard-code `new ClassA()` khắp nơi → sửa 1 chỗ phải sửa n chỗ |
| **Observer** | Behavioral | Object A thay đổi → tự thông báo cho B, C, D | Event system, state management | Polling liên tục → tốn performance |
| **Strategy** | Behavioral | Thay đổi thuật toán/logic tại runtime | Payment methods, sorting algorithms | if-else chồng chất, thêm case mới = sửa code cũ (vi phạm Open/Closed) |
| **Decorator** | Structural | Thêm chức năng mà không sửa class gốc | Logging, caching, validation wrapping | Sửa class gốc → phá vỡ Single Responsibility |
| **Repository** | Structural (Domain) | Tách logic truy xuất data khỏi business logic | Data access layer | Business logic lẫn SQL → khó test, khó đổi database |
| **Middleware** | Behavioral (Arch) | Chain of handlers xử lý request tuần tự | HTTP pipeline, Express middleware | Logic auth/logging/error nằm rải rác → khó maintain |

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

| Thuật ngữ | Giải thích 1 dòng | Ví dụ | Hay nhầm với |
|---|---|---|---|
| **Callback** | Truyền function vào function khác, gọi khi xong | `fs.readFile('x', (err, data) => {})` | Promise |
| **Promise** | Object đại diện cho giá trị tương lai (pending/fulfilled/rejected) | `fetch('/api').then(res => res.json())` | Observable |
| **Async/Await** | Syntax sugar của Promise, viết code async nhìn như sync | `const data = await fetch('/api')` | Nó KHÔNG chạy sync thật |
| **Event Loop** | Cơ chế JS xử lý async — liên tục check call stack + callback queue | — | Không phải multi-threading |
| **Race Condition** | 2+ process truy cập shared resource cùng lúc → kết quả sai | 2 request cùng update balance | — |
| **Debounce** | Chỉ thực thi sau khi user ngừng trigger 1 khoảng thời gian | Search input — chờ user gõ xong mới gọi API | Throttle |
| **Throttle** | Giới hạn số lần thực thi trong 1 khoảng thời gian | Scroll event — tối đa 1 lần/100ms | Debounce |

### ⚠️ Case kinh điển: Promise vs Fetch

```
❌ SAI khi hỏi: "Dùng Promise hay Fetch?"
✅ ĐÚNG: Promise là CƠ CHẾ (cách xử lý async). Fetch là API (cách gọi HTTP).
         Fetch TRẢ VỀ Promise. Chúng không phải 2 lựa chọn thay thế nhau.

Tương tự: "Dùng async/await hay axios?"
         → async/await là SYNTAX. axios là LIBRARY. axios trả về Promise, dùng với await.
```

---



# PHẦN 2 — 🤖 PROMPT TEMPLATES — DÙNG AI NHƯ TUTOR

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
