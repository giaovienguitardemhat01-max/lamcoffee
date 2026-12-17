# LAM COFFEE — bản đầy đủ (máy chủ + database)

Thư mục được tạo tự động từ repo mã nguồn (`npm run build:deploy`). Không sửa tay.

Cấu hình trên Vercel (Settings → Environment Variables):
- `DATABASE_URL`: chuỗi kết nối Postgres (tự có khi tạo Neon trong Vercel → Storage)
- `NODE_ENV` = `production`
- `PUBLIC_URL` = địa chỉ web, ví dụ `https://lamcoffee.vercel.app`
- `OWNER_PHONE` = số điện thoại chủ quán (tạo tài khoản chủ lần đầu; mật khẩu ban đầu = số điện thoại)
