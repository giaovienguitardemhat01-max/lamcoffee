# LAM COFFEE — Bản demo web

**Ưu đãi hiện tại: tặng 20% mỗi lần nạp** (chủ quán chỉnh được trong Cài đặt).

Bản demo tĩnh của Web App thẻ thành viên trả trước LAM COFFEE: đúng giao diện thật, máy chủ được giả lập trong trình duyệt, dữ liệu lưu trên trình duyệt của máy đang dùng. **Không giao dịch tiền thật, không gửi SMS thật.**

- Trang chủ giới thiệu thẻ → bấm **Đăng nhập**: số điện thoại + mật khẩu (lần đầu mật khẩu = số điện thoại, sau đó bắt đổi). Ví dụ `0911230129` / `0911230129`.
- Thanh "Vào nhanh" ở trên cùng để đổi vai trò trên cùng một máy.

Deploy Vercel: Import repo này, Framework Preset = Other, bấm Deploy (không cần build).

Mã nguồn đầy đủ (máy chủ Node.js + PostgreSQL, kiểm thử) nằm ở repo `trangchu`, thư mục `lam-coffee/`, nhánh `claude/wizardly-fermat-9c0i3m`. File trong repo này được build bằng `npm run build:demo` từ mã nguồn đó.
