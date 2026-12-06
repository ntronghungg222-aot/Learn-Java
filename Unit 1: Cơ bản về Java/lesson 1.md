# Lesson 1: Java là gì?
## 1. Lịch sử hình thành và phát triển của Java
Java là ngôn ngữ lập trình bậc cao, được **James Gosling** phát hành vào năm 1995. Tên của Java được lấy từ tên của một hòn đảo cùng tên ở Indonesia chuyên trồng cà phê,
lúc đó nhóm của James đang uống cà phê nên họ tiện thể đặt luôn cái tên này cho ngôn ngữ lập trình mới ra đời.
Đây cũng là lý do logo của Java là một tách cà phê.

> **Sự thật thú vị:** Thật ra Java đã được tạo ra trong phòng thí nghiệm và tên gọi ban đầu là **Oak** (**cây sồi**). Nhưng do tên Oak đã bị đăng ký trước nên nhóm đổi lại thành Java.

Năm 2010, Oracle mua lại Sun Microsystems và nắm quyền phát triển Java cho đến nay.

Đến nay, Java đã phát hành tới phiên bản Java 27 (Java 25 được hỗ trợ dài hạn) và vẫn tiếp tục phát hành với chu kì hai năm một phiên bản hỗ trợ dài hạn (LTS).

> **Sự thật thú vị:** Ngôn ngữ lập trình JavaScript có tiền tố là Java nhưng thực chất không liên quan gì đến Java. Số là vào cuối năm 1995 (lúc JavaScript mới ra đời với tên gốc là LiveScript), Java đang nổi như một hiện tượng nên công ty tạo ra JavaScript (Netscape) đã hợp tác với cha đẻ của Java để đổi tên thành JavaScript nhằm "hưởng ké" hào quang của Java.
## 2. Triết lý của Java

Ngôn ngữ lập trình Java luôn có một triết lý cực kỳ nổi tiếng trong giới lập trình hầu như ai cũng biết - *Write once, run anywhere! (Viết một lần, chạy mọi nơi)*.

Lý do Java chỉ cần viết một lần là chạy được trên hầu hết các môi trường khác nhau là nhờ một cỗ máy thầm lặng mang tên **JVM (Java Virtual Machine)**. Đây là máy ảo chỉ riêng cho Java. Đại loại
thì code Java sau khi biên dịch thành bytecode sẽ đi qua JVM để chạy thẳng trên môi trường đấy, nên Java mới có thể "*Write once, run anywhere!*" miễn là thiết bị đó có cài JVM.

## 3. Cách tổ chức code của Java

Không như những ngôn ngữ lập trình khác, Java lại chọn hướng đi tổ chức code theo **OOP (lập trình hướng đối tượng)**. Đó cũng là một lý do mà tôi đã nói ở phần README rằng Java rất khó
cho người mới vì Java buộc người mới phải tiếp xúc rất sớm với OOP thay vì như C++ thường để dành OOP cho các bài sau.

Cách tổ chức code cơ bản của Java như sau:
```java
public class Main { // class main bắt buộc phải có và tên class bắt buộc trùng tên file
  public static void main() {  // hàm main chính để thực thi code, giống C/C++, Rust,... tên hàm main tuyệt đối không trùng với class Main
    // code
}
}
```
