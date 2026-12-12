# Voice Agent Architecture Record

Team cập nhật tài liệu này cùng source. Ghi quyết định kiểm chứng được (số liệu, file, lệnh),
không ghi API key. `voice-agent submission-check` fail nếu còn chữ `TODO`.

> 👀 Xem bài mẫu đã điền đầy đủ, có sơ đồ và biểu đồ: [`ARCHITECTURE.example.md`](docs/examples/ARCHITECTURE.example.md)

## 1. System overview

Mô tả luồng từ âm thanh người dùng đến âm thanh trả lời, gồm transport, VAD, STT, LLM, tool,
TTS và nơi ghi transcript. Sửa sơ đồ nếu bạn thay đổi pipeline.

```text
Mic ─► WebRTC ─► VAD ─► STT ─► LLM ◄──► search_knowledge
                                │
Loa ◄── WebRTC ◄──────── TTS ◄──┘
```

TODO: domain đã chọn, người dùng mục tiêu, phạm vi câu hỏi agent được trả lời.

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | TODO | TODO | TODO |
| LLM | TODO | TODO | TODO |
| TTS | TODO | TODO | TODO |
| VAD / turn-taking | TODO | TODO | TODO |
| Knowledge base | TODO (số mục, nguồn) | `KB_TOP_K`, `KB_MIN_SCORE` | TODO |

## 3. Grounding và an toàn

TODO: system prompt bắt buộc điều gì; khi nào gọi tool; xử lý `found=false`; cách tránh
LLM trả lời ngoài tài liệu; thông tin nào không ghi vào log.

## 4. Thí nghiệm tuning

Đo ngày 12/12/2026 bằng giọng nói trên Chrome tại `http://localhost:7860/client`. Cùng năm câu định nói: “Giao dịch vàng là gì?”, “CFD vàng là gì?”, “Một pip vàng bằng bao nhiêu?”, “Tài khoản demo vàng để làm gì?”, “Thời tiết Hà Nội ngày mai?”.

Một câu tính đúng khi transcript có lượt assistant `interrupted: false` khớp đúng mục FAQ của câu đó, hoặc từ chối đúng câu thời tiết. Câu phải nói lại vẫn tính đúng nếu có một lượt hoàn chỉnh đúng. Cột cắt lời đếm lượt assistant `interrupted: true`. Latency tới tiếng đầu không điền: log terminal của ba lần nói không được lưu ở mức DEBUG, và không bấm giờ. Không ước lượng giây từ mốc cuối lượt trong transcript, vì mốc đó gồm cả lúc bot đang nói.

Ba lần dùng chung Claude Haiku 4.5, `temperature=0.2`, `LLM_MAX_TOKENS=150`, Deepgram `nova-2`, Cartesia `sonic-3.6`, `KB_MIN_SCORE=0.2`. Mỗi lần chỉ đổi một tham số so với lần nói ngay trước.

| # | Thay đổi so với lần trước | Session | Latency tới tiếng đầu | Cắt lời | Đúng / 5 | Nhận xét |
| --- | --- | --- | --- | ---: | ---: | --- |
| 0 | `VAD_STOP_SECS=0.2`, `KB_TOP_K=1` | `e5ca5f54` | không đo | 2 | 2/5 | STT nghe thành “Chơi Đậu Vàng”, “Juster Vàng”, “CHD/CHdfD”, “Pithau/xieu/tip”. VAD 0.2 tách lời thành nhiều mảnh ngắn. Đúng chỉ sau khi nói lại “CFD là gì?” và “Tài khoản demo vàng để làm gì?”. Câu pip không ra số 0,01. Câu thời tiết bắt đầu từ chối rồi bị cắt; lượt sau là câu mất kết nối. |
| 1 | chỉ đổi `VAD_STOP_SECS=0.8` | `a8af5165` | không đo | 0 | 4/5 | Nghe đúng cả năm câu ngay lần đầu. CFD, pip 0,01 đô la, demo và từ chối thời tiết khớp FAQ. Câu đầu trả bằng mục “Sáu cách giao dịch vàng là gì?” và thêm “kiếm lợi nhuận”, ý không có trong FAQ. |
| 2 | chỉ đổi `KB_TOP_K=3` | `31926470` | không đo | 0 | 4/5 | Câu đầu vẫn lệch mục “Sáu cách”. “CF vàng” được trả lời đúng chữ CFD, nhưng tìm kiếm câu nghe được không ra mục nào. Pip lần đầu nghe thành “Một pip và một bao nhiêu”, bot hỏi lại; lần nói lại đúng. Demo và thời tiết đúng. |

Im lặng tối thiểu trước khi xét hết lượt là tham số đã đặt, không phải số đo: 0,2 giây ở hàng 0 và 0,8 giây ở hàng 1 và 2.

Tìm lại offline bằng `voice-agent ask` (không tốn API): “Giao dịch vàng là gì?” được 1,00 điểm ở “Sáu cách giao dịch vàng là gì?” và “Có giao dịch vàng hai mươi bốn giờ không?”. Mục “Trade vàng là gì?” không vào top 3, vì heading dùng chữ “Trade”. “CF vàng là gì?” không có mục nào đạt `KB_MIN_SCORE=0.2`. “CFD vàng là gì?” khớp “CFD vàng là gì?” với điểm 1,00.

Số đo phụ, gõ chữ, không đưa vào bảng vì không qua mic nên không có VAD và STT. Session `43b5c6ea`, cùng năm câu, `KB_TOP_K=1`, `LLM_MAX_TOKENS=150`: TTFB LLM lúc chọn tool + TTFB LLM lúc ra token + TTFB TTS, trung bình 2,36 giây trên 4 lượt có tiếng (2,25; 1,75; 3,72; 1,72). Câu thời tiết từ chối đúng nội dung nhưng Cartesia không phát tiếng. Session `70de62c2`, hạ `LLM_MAX_TOKENS=80`, dừng sau một câu: câu trả lời cụt (“…giá tăng, ho”) và TTS không ra audio. Vì vậy giữ 150.

Kết luận: chốt hàng 1. Giữ `VAD_STOP_SECS=0.8`, `KB_TOP_K=1`, `LLM_MAX_TOKENS=150`. Chờ im lặng lâu hơn hàng 0 để nghe trọn câu: 4/5 và không bị cắt, so với 2/5 và 2 lần cắt. Không giữ `KB_TOP_K=3` vì số câu đúng không tăng, prompt dài hơn, và lần nói đó phải nhắc lại câu pip. Câu đầu vẫn sai ở cả hai giá trị `KB_TOP_K` do heading “Trade vàng là gì?” không chứa cụm “giao dịch vàng”.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | TODO |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn | TODO |
| Người dùng ngắt lời | TODO | TODO |
| Provider lỗi 401/429/timeout | TODO | TODO |
| Người dùng im lặng lâu | TODO | TODO |

## 6. Reproducibility

TODO: phiên bản Python, `pipecat-ai`, model, lệnh chạy, phần cứng/mạng khi đo latency.
