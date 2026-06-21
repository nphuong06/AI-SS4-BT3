### **Phân tích lý do prompt thô dễ bỏ sót lỗi**

Prompt thô: *"Mã này bị lỗi gì?"*

* **Quá chung chung**: không chỉ rõ ngữ cảnh, không đưa ca kiểm thử cụ thể.  
* **Code đúng cú pháp**: không có lỗi compile, nên AI dễ trả lời “không có lỗi” hoặc chỉ phân tích bề mặt.  
* **Thiếu ràng buộc**: không yêu cầu kiểm thử logic, dẫn đến bỏ sót lỗi biên (self-comparison `arr[i] == arr[i]`).  
* **Không định hướng giải pháp**: AI có thể chỉ sửa vòng lặp mà không tối ưu hiệu năng.

Vì vậy, prompt thô dễ khiến AI bỏ qua lỗi logic lặp và không đề xuất giải pháp tốt hơn.

### **Nội dung Prompt tối ưu mới**

Hãy đóng vai trò là một **Java Code Auditor**. Tôi có đoạn code sau:

java

public class DuplicateFinder {

    // Lỗi logic: j bắt đầu từ i dẫn đến việc phần tử tự so sánh với chính nó

    public static Integer findDuplicate(int\[\] arr) {

        for (int i \= 0; i \< arr.length; i++) {

            for (int j \= i; j \< arr.length; j++) {

                if (arr\[i\] \== arr\[j\]) {

                    return arr\[i\];

                }

            }

        }

        return null;

    }

}

**Ca kiểm thử minh họa:** Với mảng `{1, 2, 3, 4}` không có phần tử trùng, code vẫn trả về `1`.

**Yêu cầu:**

* Giải thích nguyên nhân gốc rễ của lỗi logic.  
* Sửa lại code bằng cách sử dụng `HashSet` để loại bỏ vòng lặp lồng nhau, nâng hiệu năng từ `O(N^2)` xuống `O(N)`.  
* Xuất ra đoạn mã Java hoàn chỉnh (Java 11).

  ### **Mã nguồn Java đã sửa với HashSet**

  java

  import java.util.HashSet;

  import java.util.Set;


  public class DuplicateFinder {


      public static Integer findDuplicate(int\[\] arr) {

          Set\<Integer\> seen \= new HashSet\<\>();

          for (int num : arr) {

              if (\!seen.add(num)) {

                  // Nếu phần tử đã tồn tại trong Set, đây là duplicate

                  return num;

              }

          }

          return null; // Không tìm thấy phần tử trùng

      }


      // Demo kiểm thử

      public static void main(String\[\] args) {

          int\[\] test1 \= {1, 2, 3, 4};

          int\[\] test2 \= {5, 3, 2, 3, 7};


          System.out.println(findDuplicate(test1)); // Kết quả: null

          System.out.println(findDuplicate(test2)); // Kết quả: 3

      }

  }


  ### **Giải thích ngắn gọn**

* **Nguyên nhân lỗi:** Vòng lặp trong code gốc cho phép `j = i`, dẫn đến việc so sánh `arr[i] == arr[i]` luôn đúng, nên hàm trả về phần tử đầu tiên.  
* **Giải pháp HashSet:**  
  * Dùng `Set` để lưu các phần tử đã gặp.  
  * Nếu thêm phần tử vào `Set` thất bại (`!seen.add(num)`), nghĩa là phần tử đã tồn tại → duplicate.  
  * Độ phức tạp giảm từ `O(N^2)` xuống `O(N)`.

