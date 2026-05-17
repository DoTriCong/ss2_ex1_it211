**Phần 1 - Phân tích logic**

**Nguyên nhân client không đọc được dữ liệu**

Lỗi nằm ở dòng:

return products.toString();

Mặc dù danh sách products đã có dữ liệu, nhưng toString() không tạo ra JSON hợp lệ.

**Điều thực tế xảy ra**

products.toString() sẽ trả về dạng chuỗi như:

\[Product@4a54c0de, Product@65ab7765\]

hoặc:

\[com.example.Product@1f32e575\]

Đây chỉ là chuỗi mô tả object trong Java chứ không phải JSON.

**Vì sao client không xử lý được?**

Frontend/mobile thường mong đợi JSON như:

\[  
{  
"id": "HP001",  
"name": "Áo thun Code is Life",  
"price": 199000  
}  
\]

Nhưng API lại trả về chuỗi object Java nên:

- Không parse được JSON
- Gây lỗi khi gọi API
- Client nhận dữ liệu sai định dạng

**Nguyên nhân gốc rễ**

Nguyên nhân chính là:

Developer tự convert dữ liệu bằng toString()  
thay vì để Spring Boot + Jackson tự động chuyển object thành JSON.

**Cách đúng trong Spring Boot**

Trong @RestController:

- Nếu method trả về object/list object
- Spring Boot sẽ dùng Jackson tự động convert sang JSON.

Ví dụ:

public List&lt;Product&gt; getProducts()

Spring sẽ tự trả JSON hợp lệ.