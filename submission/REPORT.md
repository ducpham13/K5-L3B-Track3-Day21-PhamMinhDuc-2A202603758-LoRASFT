# LAB 21 · Báo cáo (1 trang)

Nhóm: Phạm Minh Đức · Máy: CPU (Windows 11, không có GPU) · Adapter: live do nhóm train (smoke test 32 rows)
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-PhamMinhDuc-2A202603758-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: chưa upload (adapter nằm trong `adapters/n21-lora-smoke/`) · Công cụ AI đã dùng: Claude Code (hỗ trợ chạy script và viết báo cáo)

## 1 · Mask audit
Chỉ 37/1194 token (3.1%) được tính loss ở mode `decision` — đó là phần `<tool_call>...</tool_call><|im_end|>`, tức quyết định cuối cùng (gọi `assign_vehicle`). Toàn bộ tool result, system prompt, lời người dùng và các lượt assistant trước đều bị loại khỏi loss. Tool result không được tính loss vì đó là phản hồi từ hệ thống, không phải lời model cần sinh — nếu train lên đó, model sẽ học bịa observation.

## 2 · Train
Config: r=16, α=32, target modules=all-linear, lr=2e-4, epochs=1.0 · rows: 32 (smoke) · thời gian: 25.8 phút (CPU).
Loss trung bình = 0.6809. Loss giảm chỉ nói model học được pattern trong data, không nói model làm đúng task trên dev. Phải chạy evaluation trên held-out dev set mới biết.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 1)

Chạy trên CPU với `--limit 1 --k 1` (1 dev task, 1 trial) do giới hạn tốc độ inference.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | zero | 1.00 | 1992 |
| adapted | zero | 1.00 | 1992 |
| regression: contract SQL | base → adapted | 0.00 → 0.00 | |

Best base prompt là `zero` (ít token hơn `few`: 1992 vs 3906 tok/solved, cùng pass^k). Adapted giữ nguyên kết quả, không regression trên SQL (cả hai đều 0.00 — model 0.6B chưa làm được SQL với 1 task).
Kết luận: Với chỉ 1 task và k=1, không đủ mẫu để kết luận adapter tốt hay xấu. Cả base và adapted đều pass task tool duy nhất này. Cần chạy trên GPU với full dataset (727 rows) và `--limit 20 --k 3` để có kết quả đáng tin cậy.

## 4 · Export
Merge adapter → convert f16 GGUF → quantize Q8_0, Q4_K_M → serve với llama-server (--jinja) → chạy lại dev task. Dùng llama.cpp b12977 Windows CPU binaries tải thủ công.

| file | MB | pass^k |
|---|---|---|
| adapted (HF, trước export) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 1.00 |

Chat template có trong GGUF (4168 chars). Quantize Q4_K_M giảm từ 1198 → 397 MB (giảm 67%) mà pass^k không đổi trên 1 task. Tuy nhiên, chỉ test 1 task k=1 nên chưa thể kết luận quantisation không mất chất lượng.

## 5 · Điều chúng tôi chưa chắc
- Chỉ train smoke test (32 rows) trên CPU — adapter chưa đủ mạnh so với train full 727 rows trên GPU.
- Inference trên CPU rất chậm (~15–20s/call), nên chỉ chạy được `--limit 1 --k 1` (1 dev task, 1 trial).
- k = 1 với 1 task là mẫu quá nhỏ — pass^k không có ý nghĩa thống kê, chỉ mang tính minh hoạ.
- Một seed duy nhất (seed=21), không có nhiều lần chạy để kiểm tra tính ổn định.
- GGUF export pass trên 1 task nhưng chưa test đủ rộng để khẳng định quantisation không mất chất lượng.
- SQL contract: cả base và adapted đều fail (0.00) — model 0.6B với 1 task không đủ để đánh giá regression.
