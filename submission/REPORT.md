# LAB 21 · Báo cáo (1 trang)

Nhóm: Trương Văn Hải (cá nhân) · Máy: Colab T4 GPU · Adapter: live do nhóm train
Đường: LogiX (mặc định) · Model: `Qwen/Qwen3-0.6B`
Repo: `K5-L3B-Track3-Day21-TruongVanHai-2A202604018-LoRASFT` · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1SzlpzKKZvfvVTOSJR50YsI_FtVG9_BEL · Công cụ AI đã dùng: Antigravity (hỗ trợ kiểm tra môi trường, chạy audit local và tổng hợp báo cáo)

## 1 · Mask audit
Ở mode mặc định `decision`, chỉ có **37 / 1194 token (3.1%)** của quyết định cuối cùng (`<tool_call>...</tool_call><|im_end|>`) được tính loss; toàn bộ system prompt, schema tool, câu hỏi user, các lượt trước đó và `<tool_response>` đều bị mask. Tool result không bao giờ được tính loss vì đó là observation từ môi trường SQLite, train lên nó sẽ dạy model tự bịa kết quả thay vì đọc dữ liệu thật. Prompt lúc inference khớp prefix chính xác với text lúc train (`True`).

## 2 · Train
Config: LoRA `r=16`, `α=32`, target modules `all-linear`, `lr=2e-4`, `1 epoch`, contract A (`tool`), tách theo `task_id` (không rò rỉ dev task vào train) · máy: Colab T4 GPU (đã chạy `--smoke` trước khi train full).
Loss giảm trong quá trình train chỉ cho thấy model khớp phân phối token trên tập train, không đảm bảo gọi đúng tool theo 5 luật vận hành trên tập dev; vì vậy phải dùng kết quả chấm state cuối ở Bước 3 để kết luận.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.37 (0.3667) | 10599 |
| adapted | zero | 1.00 | 2986 |
| regression: contract còn lại (`sql`) | base → adapted (few) | 0.1333 → 0.10 | 2271 → 2577 |

Kết luận: Model `Qwen3-0.6B` sau khi LoRA SFT **thắng áp đảo** prompt tốt nhất (`few-shot`) của chính nó trên contract A (`tool`): `pass^3` tăng từ **0.3667 lên 1.00**, đồng thời chi phí token trên mỗi task giải được giảm hơn 3.5 lần (từ **10599 xuống 2986** tokens/solved) do không cần nhồi ví dụ vào prompt và tỷ lệ hỏng bằng 0. Đổi lại, trên contract B (`sql`, không được train) có một mức regression nhẹ: `pass^3` giảm từ **0.1333 xuống 0.10** (delta `-0.0333`), dù tỷ lệ đúng format SQL tăng từ 0.66 lên 0.92.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| `n21-f16.gguf` | 1198.2 | 0.9667 |
| `n21-Q8_0.gguf` | 639.4 | 0.9667 |
| `n21-Q4_K_M.gguf` | 396.7 | 0.8667 |

Chat template đã được nhúng vào trong file GGUF (`template_in_gguf = true`) và `enable_thinking=false` được gửi nhất quán (`template_kwargs_sent = true`). Chuyển sang `llama.cpp` ở `f16` và `Q8_0` chỉ làm giảm nhẹ `pass^3` từ `1.00` xuống `0.9667` (trong khi `Q8_0` giảm dung lượng gần một nửa xuống 639.4 MB); còn `Q4_K_M` nén xuống 396.7 MB nhưng đánh đổi rõ rệt hơn (`pass^3` còn `0.8667`).

## 5 · Điều chúng tôi chưa chắc
Phép đo hiện mới chạy trên một tập dev cố định với `k = 3`, một cấu hình hyperparameter duy nhất và một seed, nên chưa đánh giá được độ dao động giữa các seed hoặc khả năng tổng quát hoá sang các tình huống ngoài phân phối LogiX-VN. Ngoài ra, sai lệch nhỏ giữa HF (`1.00`) và `n21-f16.gguf` (`0.9667`) cho thấy khác biệt tinh tế ở runtime/sampling của `llama-server` cũng cần được kiểm tra thêm nếu triển khai thực tế.
