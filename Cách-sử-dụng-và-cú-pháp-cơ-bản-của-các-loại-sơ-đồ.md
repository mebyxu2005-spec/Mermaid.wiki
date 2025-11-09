**Đây là phần giới thiệu về công dụng và cú pháp cơ bản của ba loại sơ đồ phổ biến trong mermaid: Flowchart, Sequence Diagram và State Diagram. Bạn có thể sử dụng nội dung này cho slide trình bày.**

# 1. Sơ đồ Khối (Flowchart)
## Công dụng:

1. Biểu diễn quy trình, luồng xử lý hoặc kết nối giữa các thành phần/nút trong hệ thống.

1. Dễ dàng minh họa các bước tuần tự, rẽ nhánh, lặp lại.

## Cú pháp cơ bản:

1. Sử dụng graph TD (từ trên xuống) hoặc graph LR (từ trái sang phải).
1. Nút mặc định là hình chữ nhật, tùy chỉnh hình tròn/lục giác cho thiết bị đặc thù.
1. Kết nối:

* Mũi tên đơn: A --> B
* Mũi tên nhãn: A -- Nhãn --> B
* Mũi tên đứt nét: A -.-> B

```mermaid
graph TD
    A[Thiết bị 1] --> B((Server))
    B --> C{Router}
    C --> D[Laptop]
    C -.-> E[Lỗi]
    D -->|Kết nối Wi-Fi| B
```

# 2. Sơ đồ Trình tự (Sequence Diagram)
## Công dụng:

1. Diễn đạt trình tự các hành động, luồng dữ liệu hoặc giao tiếp giữa các module, thiết bị.

1. Phân biệt loại thông điệp đồng bộ/bất đồng bộ và phản hồi.

## Cú pháp cơ bản:

1. Sử dụng sequenceDiagram.

1. Khai báo thành phần bằng participant.

1. Vẽ thông điệp: ->>, -->, <--, v.v.

1. Sử dụng activate/deactivate để thể hiện trạng thái hoạt động.

```mermaid
sequenceDiagram
    participant R1
    participant Router
    participant Server

    R1->>Router: Gửi dữ liệu
    activate Router
    Router->>Server: Chuyển tiếp
    Server-->>Router: Phản hồi
    deactivate Router
    Router->>R1: Trả kết quả
```
#3. Sơ đồ Tình trạng (State Diagram)
##Công dụng:

1. Mô tả trạng thái hoạt động của thiết bị, quy trình hoặc phần mềm.

1. Thường dùng trong hệ thống nhúng, điều khiển hoặc phân tích quy trình.

## Cú pháp cơ bản:

1. Sử dụng stateDiagram.

1. Các trạng thái biểu diễn bằng tên (Idle, Running, Error...).

1. Chuyển đổi trạng thái thông qua hành động (Idle --> Running: Start_Command).

```mermaid
stateDiagram
    [*] --> Idle
    Idle --> Running: Start_Command
    Running --> Error: Lỗi phát sinh
    Error --> Idle: Reset
```