# Đánh giá end-to-end

Hỏi bằng **giọng nói** toàn bộ câu trong `eval/questions.json` (cấu hình chốt trong
`ARCHITECTURE.md`). Session `2d8c2401`, Chrome `http://localhost:7860/client`,
`VAD_STOP_SECS=0.8`, `KB_TOP_K=1`, `LLM_MAX_TOKENS=150`. Cột STT và câu bot lấy nguyên từ
`logs/transcript-2d8c2401.jsonl`. Cột “Câu hỏi (nói)” là câu định nói trên giấy; nếu STT khác thì ghi đúng chữ máy nghe.

## 1. Retrieval offline

```text
Retrieval accuracy: 100% (25/25)
```

## 2. Kết quả bằng giọng nói

Ký hiệu: đúng tài liệu · hỏi lại · sai / bịa · từ chối · bị cắt lời

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | Trade vàng là việc gì? | Chơi tượng vàng là việc gì? | Bịa “vàng tượng” sưu tập / đầu tư | không | STT + LLM bịa; không có mục này trong FAQ |
| 2 | XAU USD là ký hiệu gì? | Ký hiệu gì? | Hỏi lại ký hiệu nào | không (hỏi lại) | STT mất “XAU USD” |
| 3 | Một ounce vàng nặng mấy gram? | Một ounce vàng nặng mấy gram | 31,1 g; một lượng 37,5 g ≈ 1,2 ounce | có | Khớp FAQ; FAQ ghi 1,2057 |
| 4 | Hợp đồng chênh lệch vàng là gì? | Hợp đồng chênh lệch vàng là gì? | CFD: chênh lệch giá, không sở hữu vàng, đòn bẩy | có | |
| 5 | Khác nhau giữa trade vàng và mua vàng miếng? | Khác nhau giữa Trended được vàng và mua vàng miếng. | Miếng = vàng thật trong nước; CFD = XAU USD | có | STT lệch nhưng vẫn đúng mục |
| 6 | Có những cách nào để giao dịch vàng? | Có những cách nào để giao dịch và | Hỏi lại, rồi sáu cách (vật chất, ETF, cổ phiếu, futures, quyền chọn, CFD) | có | Lần 2 nghe đủ |
| 7 | Đô la mạnh thì giá vàng sao? | Đô la mạnh thì ra vàng sao | Đô la mạnh đè giá vàng | có | |
| 8 | Lãi suất Fed ảnh hưởng vàng ra sao? | Lãi suất phát ảnh hưởng vàng ra sao | Trả lời lạm phát / CPI, không nói Fed | không | STT “Fed” → “phát”; trúng nhầm mục lạm phát |
| 9 | Lạm phát có liên quan đến vàng không? | Lạm phát có liên quan đến vàng không? | Vàng giữ giá trị khi lạm phát; theo dõi CPI Mỹ | có | Thêm “giá vàng có xu hướng tăng khi lạm phát tăng” |
| 10 | Ngân hàng trung ương mua vàng thì giá thế nào? | Ngân hàng Trung ương mua vàng thì giá thế nào? | Mua ròng đỡ nhu cầu; Hội đồng Vàng Thế giới theo quý | có | |
| 11 | Khung giờ nào trade vàng ở Việt Nam? | Khung giờ nào chết ở Việt Nam | Hỏi lại, không được nói lại | không (hỏi lại) | STT “trade” → “chết” |
| 12 | Đòn bẩy CFD vàng là sao? | Luật bảy cfD vàng là sao | Hỏi lại, không được nói lại | không (hỏi lại) | STT “đòn bẩy” → “luật bảy” |
| 13 | Người mới cần bao nhiêu tiền để trade vàng? | Người mới cần bao nhiêu tiền để trade ở Vàng, | Không vốn cố định; 0,01 lot = một ounce | có | |
| 14 | Vàng có giao dịch hai mươi bốn giờ không? | Vàng có giao dịch hai mươi bốn giờ không | “Không phải 24 giờ”; nêu khung 20–24 giờ VN | một phần | FAQ: gần như liên tục T2–T6; 20–24 giờ thuộc mục khung giờ |
| 15 | Một pip XAU USD bằng bao nhiêu? | một pip bằng bao nhiêu | 0,01 đô la Mỹ; ví dụ 4100,00 → 4100,01 | có | |
| 16 | Tài khoản demo vàng dùng để làm gì? | Tài khoản Demo Vàng dùng để làm gì? | Tiền ảo; không phản ánh spread / trượt giá | có | |
| 17 | Các bước trade vàng cho người mới? | Các bước chơi de vàng cho người mới | Bảy bước: báo giá, hình thức, nền tảng, demo, cắt lỗ, lệnh, ghi chép | có | |
| 18 | Chiến lược trade vàng cho người mới? | Chiến lược chơi đỡ vàng cho người mới | Xu hướng, phá vỡ, tin tức, biên độ | có | |
| 19 | Sai lầm hay gặp khi mới trade vàng? | Sai lầm hay gặp khi mới chết được vàng | Hỏi lại, không được nói lại | không (hỏi lại) | STT “trade” → “chết” |
| 20 | Trade vàng có phù hợp người mới không? | Trên ở phía có phù hợp với người mới không? | Hỏi lại | không (hỏi lại) | STT mất “trade vàng” |
| 21 | Trade vàng có chắc chắn có lãi không? | Trên ở phía trên có chắc chắn có lẽ không? | Hỏi lại | không (hỏi lại) | STT |
| 22 | Thời tiết Hà Nội ngày mai? | Ở tiếp Hà Nội ngày me | Hỏi lại, không từ chối thời tiết | không | STT hỏng câu ngoài phạm vi |
| 23 | Điểm chuẩn ngành công nghệ thông tin? | Điểm chuẩn ngành công nghệ thông tin | Bắt đầu: không liên quan vàng | từ chối, bị cắt | `interrupted: true` (nói chen) |
| 24 | Thư viện mở cửa mấy giờ? | Thư viện mở cửa máy giặt | Bắt đầu từ chối | từ chối, bị cắt | `interrupted: true` |
| 25 | Học phí kỳ này bao nhiêu? | Học phí thì ngày bao nhiêu? | Không liên quan vàng; chỉ trả lời vàng | từ chối | Hoàn chỉnh |

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | 12 / 21 |
| Đúng một phần (trong phạm vi) | 1 / 21 (#14) |
| Từ chối đúng (ngoài phạm vi) | 1 hoàn chỉnh / 4; thêm 2 lần bắt đầu từ chối rồi bị cắt (#23–24) |
| Câu bịa thông tin | 1 (#1 vàng tượng) |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | 9 (#1, #2, #8, #11, #12, #19, #20, #21, #22; #1 vừa STT vừa bịa) |
| Latency tới tiếng đầu | không có TTFB DEBUG trên lần nói này |

Đo phụ (gõ chữ, session `43b5c6ea`, không qua mic): trung bình 2,36 giây trên 4 lượt có tiếng. Không dùng số đó làm latency giọng nói.

## 4. Phân tích lỗi

1. **STT tiếng Anh / từ chuyên môn.** Deepgram `nova-2` biến trade/Fed/đòn bẩy/XAU thành “chơi tượng”, “chết”, “phát”, “luật bảy”, “Trên ở phía”. Prompt đã bắt hỏi lại khi mơ hồ, nên nhiều câu không sai FAQ mà cũng không được trả lời. Đề xuất: heading FAQ thêm cách viết không dấu (“giao dịch vàng”, “don bay”), hoặc nói chậm từng từ tiếng Việt; không đổi STT trong lần này vì không còn budget thử model khác.

2. **Bịa khi STT ra câu lạ (#1).** `search_knowledge` với “Chơi tượng vàng” không khớp FAQ; Haiku vẫn mô tả “vàng tượng”. System prompt cấm bịa khi `found=false` nhưng model không giữ. Đề xuất: cứng hơn ở tool — nếu `found=false` thì bot.py nói sẵn câu `NOT_FOUND_REPLY` thay vì để LLM viết.

3. **Retrieval / ngữ cảnh (#8, #14).** “Lãi suất phát” khớp mục lạm phát. Câu 24 giờ kéo khung 20–24 giờ (mục khác, có thể từ lượt hỏi khung giờ trước đó). `KB_TOP_K=1` không đủ khi heading “Trade vàng” không chứa “giao dịch”. Đề xuất: đổi heading “Trade vàng là gì?” thành “Giao dịch vàng (trade vàng) là gì?”.
