# Báo cáo nộp bài

## Người nộp

- Họ tên và MSSV (hoặc tên nhóm): Phạm Thành An, 2A202603913
- Lớp (L3A / L3B): L3B
- Domain đã chọn: giao dịch vàng cho người mới (CFD / XAU USD, kiến thức giáo dục, không tư vấn đầu tư)

## Video demo

Dài 1–2 phút, có đủ: một câu trả lời đúng, một câu ngoài phạm vi bị từ chối, một lần ngắt lời bot.
Đặt quyền *Bất kỳ ai có đường liên kết đều xem được*.

Link video: https://drive.google.com/file/d/1nBEwjD59674E75YRhBVZfxEk4h7gejIp/view?usp=drive_link

## Khai báo sử dụng AI

| Công cụ | Dùng cho phần nào |
| --- | --- |
| Cursor (Grok) | Đọc đề, viết `knowledge/faq.md` và `eval/questions.json` từ nguồn Vantage, điền `ARCHITECTURE.md` / `docs/EVALUATION.md` từ transcript thật, chỉnh `.env` (không commit key), giải thích retrieval/CLI |
| Anthropic Claude Haiku 4.5 | LLM trong pipeline voice agent lúc chạy bot |
| Deepgram nova-2 | STT |
| Cartesia sonic-3.6 | TTS |
