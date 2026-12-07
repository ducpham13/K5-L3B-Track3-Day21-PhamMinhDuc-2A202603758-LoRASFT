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

1. Trong mode `decision`, chỉ có 37/1194 token (3.1%) được tính loss — đó chính là phần `<tool_call>...</tool_call><|im_end|>` ở cuối, tức quyết định cuối cùng mà model cần học: gọi `assign_vehicle` với đúng `shipment_id` và `vehicle_id`.

2. Toàn bộ tool result (`<tool_response>...</tool_response>`) bị loại khỏi loss vì đó là phản hồi từ hệ thống (thế giới bên ngoài), không phải lời của model. Nếu tính loss lên tool result, model sẽ học "bịa" observation thay vì học ra quyết định đúng — dẫn đến hallucination khi inference.

3. System prompt, lời người dùng, và các lượt assistant trước đó cũng bị loại — chúng là context giúp model hiểu tình huống, nhưng không phải thứ model cần sinh ra.

4. Nếu dùng mode `everything` (1194 token supervised), model sẽ bị ép học cả system prompt, tool result và mọi thứ khác. Điều này không chỉ lãng phí compute mà còn dạy model "thuộc lòng" cấu trúc prompt thay vì học kỹ năng ra quyết định.

5. Prompt lúc inference là prefix của text lúc train (kiểm tra = True), đảm bảo tính nhất quán giữa train và eval — model nhìn thấy đúng context như lúc train trước khi sinh quyết định.
