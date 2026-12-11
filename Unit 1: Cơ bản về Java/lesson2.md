# Bài 2: Nhập xuất dữ liệu

## Tình huống mở đầu:

Lan muốn in ra màn hình Terminal dòng chữ *"Dữ liệu ra"*. Hỏi, Lan phải thực hiện bằng cách nào?

## I. Nhập dữ liệu

Trong mọi ngôn ngữ lập trình khác. Thứ quan trọng nhất để người mới làm quen với ngôn ngữ đó là nhập xuất dữ liệu. **C** thực hiện bằng cách gọi thư viện `stdio.h` rồi gọi hàm `printf` trong hàm `main`:
```c
#include <stdio.h>

int main() {
  printf("Dữ liệu ra");
  return 0;
}
```

**C++** thực hiện bằng cách gọi thư viện `iostream`, rồi gọi hàm `cout` kèm toán tử `<<` trong hàm `main`:
```cpp
#include <iostream>
using namespace std;

int main() {
  cout << "Dữ liệu ra\n";
  return 0;
}
```
**Python** gọi trực tiếp hàm `print` để xuất dữ liệu ra:
```py
print("Dữ liệu ra")
```
**Rust** thì lại gọi thẳng hàm `println!()` trong hàm `main`:
```rust
fn main() {
  println!("Dữ liệu ra");
}
```

Tương tự, Java cũng có các phương thức nhập xuất của riêng mình. Nó là `System.out.println();` và `System.out.print();`.
Đây là cú pháp xuất dữ liệu của chúng ta:
```java
public class Main {
  public static void main(String args[]) {
    System.out.println("Dữ liệu ra");
    System.out.print("Dữ liệu ra");
}
}
```

### Sự khác nhau giữa println và print
Không phải tự nhiên Java lại tách ra hai hàm `println` và `print`. `println` có chức năng sau khi xuất dữ liệu xong sẽ tự động xuống dòng, còn `print` chỉ đơn giản xuất dữ liệu đơn thuần.
Ví dụ: Khi ta xuất dữ liệu bằng `println`, con trỏ sẽ tự động xuống 1 dòng.
```java
public class Main() {
  public static void main() {
    System.out.println("Dữ liệu ra");
  }
}
```
Console:
```
Dữ liệu ra
|
``` 
Còn nếu sử dụng `print`, con trỏ sẽ không nhảy xuống.
```java
public class Main() {
  public static void main() {
    System.out.print("Dữ liệu ra");
  }
}
```
Console:
```
Dữ liệu ra|
``` 

