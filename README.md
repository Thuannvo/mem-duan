# Mem - quan ly du an\n\nTrang noi bo. Du lieu nam o Supabase, khong nam trong kho nay.\n

## Keepalive (chống Supabase tự pause)

Supabase Free plan tạm dừng project nếu ~7 ngày không có truy vấn database. Workflow
`.github/workflows/supabase-keepalive.yml` gọi Supabase 2 lần/ngày (08:23 và 20:23 giờ VN)
để project luôn được tính là đang hoạt động. Repo public nên GitHub Actions miễn phí.

Để ping sạch (trả về 200, không bị RLS chặn), chạy **một lần** đoạn SQL này trong
Supabase → SQL Editor:

```sql
create or replace function public.keepalive()
returns text
language sql
security definer
set search_path = public
as $$ select 'ok'::text $$;

revoke all on function public.keepalive() from public;
grant execute on function public.keepalive() to anon, authenticated;
```

Hàm này không đọc dữ liệu nào, chỉ trả về chữ `ok`, nên không hở dữ liệu.

Cách khác (không cần SQL): thêm 2 secrets `MEM_EMAIL` và `MEM_PASSWORD` trong
Settings → Secrets and variables → Actions; workflow sẽ đăng nhập rồi đọc 1 dòng.

Thứ Hai hằng tuần workflow ghi 1 dòng vào nhánh `keepalive` (file `heartbeat.log`)
để GitHub không tự tắt cron sau 60 ngày repo không có commit.
