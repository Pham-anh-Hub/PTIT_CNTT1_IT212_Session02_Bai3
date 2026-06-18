                Bài tập 3

1. Nguyên nhân khiên AI sinh ra lỗi ảo giác - Hallucination
    - Vì người dùng yêu cầu AI viết code sử dụng phương thức StringUtils.hasSpecialCharacters() mà trong thực tế, lớp StringUtils của thư viện Apache Commons Lang không hề tồn tại phương thức hasSpecialCharacters()
    - Do đó, AI tự bịa ra một hàm trong Java, gọi một lớp đối tượng không hề tồn tại trong bộ thư viện chuẩn

2. Prompt sau khi viết lại:
    ```
   Bạn đang là 1 Backend Developer Senior, 
   Tôi đang muốn viết 1 hàm Java kiểm tra xem một chuỗi văn bản 
   đầu vào có chứa ký tự đặc biệt hay không 
   Giúp tôi đưa ra ít nhất 3 phương pháp giải quyết 
   yêu cầu sử dụng các API chính thức đã được kiểm chứng của thư viện chuẩn Java 
   hoặc thư viện phổ biến Hãy giải thích cơ sở và trích dẫn nguồn dữ liệu chính thống các API 
   hay phương thức sử dụng trong hàm nghiệp vụ này
   ```




3 Phương án AI đưa ra để giải quyết yêu cầu:
- Phương án 1: Dùng Pattern
```
import java.util.regex.Pattern;

public final class SpecialCharChecker {

    // Unicode letters/digits + whitespace are allowed.
    private static final Pattern SPECIAL_CHAR_PATTERN =
            Pattern.compile(".*[^\\p{Alnum}\\s].*", Pattern.UNICODE_CHARACTER_CLASS);

    private SpecialCharChecker() {}

    public static boolean containsSpecialCharRegex(String input) {
        if (input == null || input.isEmpty()) {
            return false;
        }
        return SPECIAL_CHAR_PATTERN.matcher(input).matches();
    }
}
  ```
Pattern là lựa chọn tốt khi bạn muốn biểu đạt rule bằng regex và tái sử dụng pattern nhiều lần; tài liệu JDK nêu rõ regex cần được compile thành Pattern, rồi matcher dùng lại pattern đó. Trong Unicode mode, các lớp như \p{Alnum} và \s được mở rộng theo Unicode. ([nguồn Oracle docs]("https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html"))

- Phương án 2: Dùng String.codePoints() + Character
```
public static boolean containsSpecialCharCodePoint(String input) {
    if (input == null || input.isEmpty()) {
        return false;
    }

    return input.codePoints().anyMatch(cp -> !Character.isLetterOrDigit(cp) && !Character.isWhitespace(cp));
}
```
Cách cách thường được ưu tiên trong backend nếu rule là “mọi thứ ngoài chữ, số, khoảng trắng đều là đặc biệt”, vì nó rõ ràng và bám sát Unicode hơn so với duyệt từng char. String.length() đếm UTF-16 code units, còn charAt() trả về từng char, nên duyệt theo code point sẽ an toàn hơn cho text quốc tế. ([Oracle docs](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html))

- Phương án 3: Dùng Apache Commons Lang3 StringUtils.isAlphanumericSpace()
```
import org.apache.commons.lang3.StringUtils;

public static boolean containsSpecialCharCommons(String input) {
    if (input == null || input.isEmpty()) {
        return false;
    }
    return !StringUtils.isAlphanumericSpace(input);
}
```
   