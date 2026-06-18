# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện Ảo giác AI - Hallucination)

### 1. Phân tích nguyên lý sinh lỗi ảo giác (Hallucination) của AI do Prompt dẫn dắt

Khi đưa một phương thức không có thật vào prompt (ví dụ: `StringUtils.hasSpecialCharacters()`), AI rất dễ sinh ra lỗi ảo giác do các nguyên nhân cốt lõi sau:

* **Bản chất dự đoán xác suất (Next-token prediction):** Các mô hình ngôn ngữ lớn (LLM) không thực sự "hiểu" mã nguồn hay biên dịch code trong lúc chat. Chúng sinh ra văn bản bằng cách đoán từ (token) tiếp theo có xác suất cao nhất dựa trên ngữ cảnh. Khi từ khóa `hasSpecialCharacters` xuất hiện trong prompt, AI sẽ gán trọng số cao cho cụm từ này và coi nó là một "sự thật hiển nhiên" trong ngữ cảnh cuộc hội thoại.
* **Khuynh hướng "chiều lòng" người dùng (Sycophancy/Alignment):** AI được huấn luyện để trở nên hữu ích và tuân theo chỉ thị của người dùng. Khi gặp một prompt mang tính "mớm mồi" hoặc chỉ định đích danh một phương thức, thay vì dừng lại để phản biện "Phương thức này không tồn tại", AI có xu hướng cố gắng hoàn thành nhiệm vụ bằng cách tự huyễn hoặc (hallucinate) và ghép nối tên class/phương thức đó vào một cấu trúc code hợp lệ về mặt cú pháp (nhưng sai về mặt logic/tồn tại).

---

### 2. Prompt tối ưu do bạn thiết kế

Để khắc phục tình trạng này, Prompt cần mang tính mở, yêu cầu sự chính xác tuyệt đối, và ép buộc AI phải xác minh thông tin. 

**Prompt mới:**
> "Tôi cần viết một hàm bằng ngôn ngữ Java để kiểm tra xem một chuỗi văn bản đầu vào có chứa ký tự đặc biệt hay không. 
> Yêu cầu:
> 1. Tuyệt đối không tự bịa ra các phương thức không tồn tại. Chỉ sử dụng các API chính thức của thư viện chuẩn Java (Java Standard Library) hoặc các phương thức có thật của thư viện Apache Commons Lang.
> 2. Hãy cung cấp đoạn mã nguồn hoàn chỉnh.
> 3. BẮT BUỘC: Hãy giải thích rõ cơ sở của cách làm và trích dẫn cụ thể tên class/package chính thức mà bạn sử dụng để chứng minh phương thức đó thực sự tồn tại trong Java."

---

### 3. Phản hồi của AI sau khi chạy thử Prompt mới

Dưới đây là kết quả AI sinh ra khi nhận được Prompt tối ưu hóa ở trên:

**[BẮT ĐẦU PHẢN HỒI CỦA AI]**

Để giải quyết bài toán kiểm tra chuỗi có chứa ký tự đặc biệt hay không một cách an toàn và chuẩn xác nhất, tôi sử dụng **Biểu thức chính quy (Regular Expression - Regex)** được cung cấp sẵn trong thư viện chuẩn của Java (Java Standard Library), không cần phụ thuộc vào thư viện của bên thứ 3.

**Cơ sở và dẫn nguồn tài liệu:**
* **Package:** `java.util.regex`
* **Class:** `Pattern` và `Matcher` (Đây là 2 class chính thức tồn tại từ JDK 1.4).
* **Logic:** Sử dụng mẫu regex `[^a-zA-Z0-9 ]`. Mẫu này sẽ tìm kiếm bất kỳ ký tự nào KHÔNG PHẢI là chữ cái (a-z, A-Z), KHÔNG PHẢI là số (0-9) và KHÔNG PHẢI là khoảng trắng. Nếu tìm thấy, đồng nghĩa chuỗi có chứa ký tự đặc biệt.

**Đoạn mã nguồn Java (Java Standard Library):**

```java
import java.util.regex.Pattern;
import java.util.regex.Matcher;

public class StringValidator {

    /**
     * Hàm kiểm tra chuỗi có chứa ký tự đặc biệt hay không.
     * Sử dụng class Pattern và Matcher chính thức của Java.
     *
     * @param input Chuỗi cần kiểm tra
     * @return true nếu có chứa ký tự đặc biệt, false nếu không
     */
    public static boolean containsSpecialCharacter(String input) {
        // Kiểm tra null hoặc rỗng
        if (input == null || input.trim().isEmpty()) {
            return false; 
        }

        // Biên dịch mẫu Regex: Tìm bất kỳ ký tự nào KHÔNG thuộc [a-zA-Z0-9 ]
        Pattern pattern = Pattern.compile("[^a-zA-Z0-9 ]");
        Matcher matcher = pattern.matcher(input);

        // Hàm find() của Matcher sẽ trả về true nếu tìm thấy ít nhất 1 ký tự khớp mẫu
        return matcher.find();
    }

    public static void main(String[] args) {
        String test1 = "HelloWorld123";
        String test2 = "Hello World!";
        
        System.out.println("Chuỗi 1 chứa ký tự đặc biệt: " + containsSpecialCharacter(test1)); // Kết quả: false
        System.out.println("Chuỗi 2 chứa ký tự đặc biệt: " + containsSpecialCharacter(test2)); // Kết quả: true
    }
}