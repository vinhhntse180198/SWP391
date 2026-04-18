# SWP391 — Nhóm 03

Dự án môn SWP391: hệ thống quản lý / dịch vụ xét nghiệm ADN (frontend Vite + React, backend Java/Spring).

**Bản web đang chạy (Vercel):** [https://swp391-gamma.vercel.app/](https://swp391-gamma.vercel.app/) — bấm vào link để mở trang.

## Cấu trúc thư mục

| Thư mục | Mô tả |
|--------|--------|
| `SWP391/Front_end` | Ứng dụng web (Vite, React) |
| `SWP391/Back_end` | API backend |

## Chạy nhanh (frontend)

```bash
cd SWP391/Front_end
npm install
npm run dev
```

Backend: xem hướng dẫn trong thư mục `SWP391/Back_end`.

## Triển khai (Vercel)

- **URL production:** [https://swp391-gamma.vercel.app/](https://swp391-gamma.vercel.app/)
- Cấu hình deploy: **Root Directory** = `SWP391/Front_end`, build `npm run build`, output `dist`.
