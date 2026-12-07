# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

- **Phần được tính loss và phần bị loại:** Ở mode mặc định `decision`, chỉ có **37 / 1194 token (3.1%)** được tính loss — đúng bằng quyết định cuối cùng (`<tool_call>...</tool_call><|im_end|>`). Toàn bộ phần còn lại gồm system prompt, danh sách schema của 6 tool, câu hỏi của user, các lượt gọi tool trước đó, toàn bộ `<tool_response>` và thẻ `<think>\n\n</think>` đều bị mask (không tính loss).
- **Vì sao tool result không được tính loss:** Nội dung trong `<tool_response>` là phản hồi từ môi trường bên ngoài (cơ sở dữ liệu SQLite), không phải phát ngôn của model. Nếu tính loss trên phần này (`tool results supervised = True`), model sẽ học cách tự bịa (hallucinate) kết quả trả về từ database thay vì chờ và đọc observation thật.
- **Điều gì xảy ra nếu dùng mode `everything`:** Cả **1194 / 1194 token (100%)** đều mang loss, khiến phần lớn gradient bị lãng phí vào việc học thuộc system prompt, câu hỏi của người dùng và tool response thay vì tập trung vào 37 token quyết định gọi tool, làm giảm chất lượng tool-calling và tăng nguy cơ tự bịa observation.
- **Tính nhất quán train/inference:** Prompt lúc inference là prefix chính xác của text lúc train (`True`). Nếu render gộp cả trajectory vào một dòng thì chỉ có `1/4` lượt khớp prefix (do cách đặt block `<think>`), vì vậy việc tách mỗi quyết định thành một dòng riêng là bắt buộc để tránh lệch phân phối giữa lúc train và lúc đánh giá.
