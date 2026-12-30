# INT1405 – Các Hệ Thống Phân Tán (Distributed Systems Labs)

## Thông tin chung

| Mục | Thông tin |
| :--- | :--- |
| **Trường / Khoa** | Khoa Công nghệ Thông tin 2, Học viện Công nghệ Bưu chính Viễn thông – Phân viện Thành phố Hồ Chí Minh (PTITHCM) |
| **Môn học phần** | `INT1405` – Hệ thống Phân tán (Distributed Systems) |
| **Sinh viên thực hiện** | Võ Nguyễn Bảo Hưng |
| **Mã sinh viên (MSSV)** | `N23DCCN092` |
| **Email sinh viên** | `n23dccn092@student.ptithcm.edu.vn` |

---

## Yêu cầu môi trường chung

- **Node.js** (v18+): dùng cho `lect1` (HTTP server thuần `node:http`).
- **Python 3** (3.10+): dùng cho `lect2` → `lect12`.
- **Thư viện Python bổ sung** (chỉ cần cho `lect9`, `lect10`, `lect11`; các bài còn lại dùng hoàn toàn thư viện chuẩn):
  ```bash
  pip install cryptography flask pyjwt pyyaml
  ```

---

## Danh mục bài tập thực hành

### Group 1 – Attendance Labs (6 bài)

| Chương / Bài | Tên bài tập | Công nghệ | Thư mục & Báo cáo |
| :--- | :--- | :--- | :--- |
| **Lecture 01** | Client-Server Form-Validation Split Layout (Latency Hiding) | Node.js + HTML/JS | [lect1/README.md](lect1/README.md) |
| **Lecture 02** | Communication & Naming Lab (RPC Stub / DNS Zones & Chord DHT) | Python 3 (TCP Sockets) | [lect2/README.md](lect2/README.md) |
| **Lecture 03** | Logical Clock Simulator (Lamport & Vector Clocks) | Python 3 (Threads + Queues) | [lect3/README.md](lect3/README.md) |
| **Lecture 06** | Quorum-Based Key-Value Store (Gifford's Voting Rules) | Python 3 | [lect6/README.md](lect6/README.md) |
| **Lecture 07** | Client-Centric Session Proxy Simulator (`V_read`, `V_write`) | Python 3 | [lect7/README.md](lect7/README.md) |
| **Lecture 12** | Distributed File System (NFS / HDFS) Simulator | Python 3 (TCP Sockets) | [lect12/README.md](lect12/README.md) |

### Group 2 – Midterm Exam Labs (6 bài)

| Chương / Bài | Tên bài tập | Công nghệ | Thư mục & Báo cáo |
| :--- | :--- | :--- | :--- |
| **Lecture 04** | Distributed Leader Election Simulator (Bully Algorithm) | Python 3 (Threads + UDP Sockets) | [lect4/README.md](lect4/README.md) |
| **Lecture 05** | Two-Phase Commit (2PC) Simulator with Synchronous WAL | Python 3 (TCP Sockets + WAL) | [lect5/README.md](lect5/README.md) |
| **Lecture 08** | Distributed Gossip & Quorum KV Store Simulator | Python 3 (TCP Sockets) | [lect8/README.md](lect8/README.md) |
| **Lecture 09** | Secure RPC & KDC Authentication Proxy Simulator | Python 3 (TCP Sockets + AES-CBC/HMAC) | [lect9/README.md](lect9/README.md) |
| **Lecture 10** | Secure Group Multicast (LKH) & ABAC Policy Simulator | Python 3 (TCP Sockets + AES-256-GCM) | [lect10/README.md](lect10/README.md) |
| **Lecture 11** | RESTful Order Management & OpenAPI 3.0 Simulator | Python 3 (Flask + PyJWT + PyYAML) | [lect11/README.md](lect11/README.md) |

---

## Cấu trúc mỗi thư mục bài tập

Mỗi thư mục `lect1/` → `lect12/` bao gồm:
- `README.md`: Thông tin sinh viên & môn học, đề bài chi tiết, hướng dẫn cài đặt & chạy chương trình, phân tích thiết kế, log kết quả thực nghiệm và mục chèn ảnh chụp màn hình.
- Mã nguồn thực thi (`.js` / `.py` / `.html` / `.yaml`) và tệp log/WAL minh chứng (nếu có).
- Slide bài giảng tương ứng (`.pdf`).
