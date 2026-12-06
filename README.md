# Learn Java

Đây là tài liệu học Java do chính tôi tự biên soạn. Lý do đơn giản là vì Java là một ngôn ngữ lập trình khá khó cho người mới, rất dễ gây nản ở giai đoạn bắt đầu. Tài liệu này sinh ra để phục vụ các **"thánh lười"** nhưng vẫn muốn học Java một cách bài bản. 

Tuy nhiên, tôi vẫn khuyên bạn nên đọc các tài liệu gốc uy tín như **Oracle Java Documentation**, **Dev.java**, **OpenJDK**,... Tài liệu này của tôi cũng được tổng hợp từ những nguồn nêu trên, sau đó dịch và chuẩn hóa lại cho dễ tiếp cận hơn. Nếu thấy hợp gu với bộ tài liệu này thì **let's go!**

> **Xin nhắc lại:** Tài liệu này được chuẩn hóa dành riêng cho người Việt Nam. Người nước ngoài muốn học vui lòng tìm đọc trực tiếp các nguồn chính thống đã nêu ở trên.

---

## Tổng quan về tài liệu

* **Định dạng:** Toàn bộ kiến thức được trình bày qua các file Markdown (`.md`), đi kèm với code mẫu viết bằng Java.
* **Cấu trúc:** Tài liệu được chia thành nhiều **Unit**, mỗi Unit gồm vài **Lesson**. Trong mỗi Lesson sẽ có đầy đủ 3 phần: **Kiến thức cốt lõi**, **Code mẫu** và **Bài tập thực hành**.
* **Hỗ trợ:** Có chỗ nào đọc xong vẫn lú thì cứ nhắn tin cho mình qua **TikTok** để được giải đáp. Mình luôn sẵn sàng hỗ trợ... tầm vài tuần online một lần :)
* **Các phần logic quá phức tạp:** Mình sẽ dùng **Python** để mô phỏng trước các đoạn logic đó, giúp người đọc nắm ý tưởng dễ dàng hơn thay vì bị sa đà vào cú pháp rườm rà của Java.

---

## IDE và bộ công cụ (JDK)

**IDE** mình sử dụng trong khóa học này là **Visual Studio Code** (**VS Code**), thay vì các IDE chuyên dụng nặng nề hơn cho Java như **IntelliJ IDEA**, **Eclipse IDE**,...

**JDK (Java Development Kit):** Đây là bộ công cụ phát triển và chạy Java. Nếu không có nó thì máy tính sẽ không biên dịch và chạy được code Java — cũng giống như code **C++** mà thiếu **`gcc`** vậy.

Đây là cách "rước" JDK về máy:

- **Cách 1:** Nếu bạn đang dùng VS Code giống mình, hãy cài/tải JDK trực tiếp từ tab **Welcome** của VS Code.

<img width="1365" height="730" alt="Capture" src="https://github.com/user-attachments/assets/196776dd-7d26-42ff-aaf7-5e030edbf74a" />

Hãy tải những gì VS Code gợi ý, đặc biệt là phần **Get your runtime ready** — đây là bước cài JDK/runtime để bạn có thể chạy được Java trên VS Code.

- **Cách 2:** Nếu bạn không sử dụng VS Code, thì IDE tôi khuyên bạn nên dùng là **IntelliJ IDEA**. Bạn có thể tải nó qua trang chính thức của **JetBrains**. Còn về JDK bạn hãy tải nó qua trang chủ của Oracle.
> **Lưu ý:** Nên tải những phiên bản JDK được đánh dấu **LTS**.
