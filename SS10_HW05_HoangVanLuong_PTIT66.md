````markdown id="w8k5n2"
# Bài 5: Khởi Tạo Workflow SRS Hoàn Chỉnh

# 1. Phân tích & Thiết kế nghiệp vụ

## Mục tiêu

Khi người dùng đang xem một sản phẩm, hệ thống sẽ tự động đề xuất các sản phẩm phù hợp dựa trên:

- Lịch sử mua hàng của người dùng.
- Danh mục (Category) của sản phẩm đang xem.
- Các sản phẩm liên quan hoặc thường được mua cùng.

---

## Input

- User ID
- Product ID đang xem
- Purchase History của người dùng
- Danh sách sản phẩm
- Danh mục sản phẩm
- Tồn kho (Inventory)

---

## Output

Danh sách sản phẩm gợi ý gồm:

- Product ID
- Product Name
- Price
- Image
- Recommendation Score
- Reason (Ví dụ: "Đã mua sản phẩm tương tự", "Cùng danh mục", "Khách hàng khác thường mua cùng"...)

---

## Luồng xử lý (ASCII Diagram)

```text
          User xem sản phẩm
                  │
                  ▼
      Gửi Product ID + User ID
                  │
                  ▼
     Recommendation Service
                  │
      ┌───────────┼────────────┐
      ▼           ▼            ▼
Lấy lịch sử   Lấy Category   Lấy sản phẩm
mua hàng      sản phẩm       liên quan
      │           │            │
      └───────────┼────────────┘
                  ▼
      Tính Recommendation Score
                  │
                  ▼
   Lọc sản phẩm hết hàng
                  │
                  ▼
     Sắp xếp theo Score giảm dần
                  │
                  ▼
      Trả Top N sản phẩm gợi ý
```

---

# 2. Workflow / Mega Prompt

```text
# Role
Act as a Senior Business Analyst và System Analyst.

# Objective
Chuyển yêu cầu nghiệp vụ thô thành tài liệu SRS hoàn chỉnh cho module AI Product Recommendation của hệ thống Shop AI.

# Context
Khách hàng yêu cầu:
"Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."

Giả định toàn bộ source code đã được Antigravity index.

# Tasks

1. Phân tích yêu cầu nghiệp vụ.

2. Xây dựng Use Case Description gồm:
- Use Case ID
- Name
- Goal
- Actor
- Preconditions
- Trigger
- Main Flow
- Alternative Flow
- Exception Flow
- Postconditions

3. Sinh Functional Requirements gồm:
- Requirement ID
- Description
- Business Rules
- Inputs
- Outputs

4. Sinh Data Dictionary sơ bộ gồm:
- Entity
- Attribute
- Data Type
- Description

5. Đề xuất các Business Rules như:
- Không gợi ý sản phẩm hết hàng.
- Không gợi ý chính sản phẩm đang xem.
- Ưu tiên sản phẩm cùng Category.
- Ưu tiên sản phẩm người dùng từng mua hoặc có hành vi tương tự.
- Trả tối đa 10 sản phẩm.

6. Nếu có giả định ngoài mã nguồn, ghi rõ Assumptions.

# Output Format

# Use Case Description

# Functional Requirements

# Business Rules

# Data Dictionary

# Assumptions
```

---

# 3. Minh chứng chạy thực tế (Text Log)

### Prompt gửi AI

> Chuyển yêu cầu sau thành tài liệu SRS hoàn chỉnh cho module AI Product Recommendation của Shop AI: "Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ." Bao gồm Use Case Description, Functional Requirements, Business Rules và Data Dictionary.

### Kết quả AI trả về

**Use Case Description**

- Use Case ID: UC-REC-01
- Use Case Name: AI Product Recommendation
- Actor: Customer
- Goal: Gợi ý sản phẩm phù hợp dựa trên lịch sử mua hàng và sản phẩm đang xem.
- Preconditions:
  - Người dùng truy cập trang chi tiết sản phẩm.
  - Sản phẩm tồn tại.
- Main Flow:
  1. Người dùng mở trang chi tiết sản phẩm.
  2. Hệ thống lấy Product ID và User ID.
  3. Phân tích lịch sử mua hàng.
  4. Xác định các sản phẩm liên quan.
  5. Tính điểm Recommendation Score.
  6. Loại bỏ sản phẩm hết hàng hoặc chính sản phẩm đang xem.
  7. Trả về tối đa 10 sản phẩm gợi ý.
- Exception Flow:
  - Không có lịch sử mua hàng → Gợi ý theo cùng danh mục hoặc sản phẩm phổ biến.
  - Không còn sản phẩm phù hợp → Trả danh sách rỗng.
- Postconditions:
  - Danh sách gợi ý được hiển thị trên giao diện người dùng.

**Functional Requirements**

- FR-01: Hệ thống phải nhận User ID và Product ID để tạo danh sách gợi ý.
- FR-02: Hệ thống phải phân tích lịch sử mua hàng của người dùng.
- FR-03: Hệ thống phải tính Recommendation Score cho từng sản phẩm.
- FR-04: Hệ thống không được gợi ý sản phẩm hết hàng.
- FR-05: Hệ thống không được gợi ý chính sản phẩm đang xem.
- FR-06: Hệ thống chỉ trả tối đa 10 sản phẩm, sắp xếp theo Recommendation Score giảm dần.

**Business Rules**

- BR-01: Chỉ gợi ý sản phẩm còn hàng.
- BR-02: Không gợi ý sản phẩm hiện tại.
- BR-03: Ưu tiên sản phẩm cùng danh mục.
- BR-04: Ưu tiên sản phẩm dựa trên lịch sử mua hàng.
- BR-05: Nếu không có lịch sử mua hàng, sử dụng sản phẩm phổ biến hoặc cùng danh mục.

**Data Dictionary**
| Entity | Attribute | Data Type | Description |
|--------|-----------|-----------|-------------|
| User | userId | Long | Mã người dùng |
| Product | productId | Long | Mã sản phẩm |
| Product | categoryId | Long | Danh mục sản phẩm |
| PurchaseHistory | purchaseDate | DateTime | Ngày mua |
| Recommendation | score | Double | Điểm gợi ý |
| Recommendation | reason | String | Lý do gợi ý |
| Recommendation | productList | List<Product> | Danh sách sản phẩm đề xuất |

**Assumptions**

- Hệ thống lưu lịch sử mua hàng của người dùng.
- Có dữ liệu danh mục và tồn kho để phục vụ gợi ý.
- Thuật toán Recommendation Score được triển khai ở tầng dịch vụ.
````
