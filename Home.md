Welcome to the CWE-125 !

Lỗi Out of bounds Read là một lỗ hổng bảo mật phần mềm xảy ra khi dữ liệu được đọc vượt quá bộ nhớ cho phép (tức là vượt qua phần cuối hoặc trước phần đầu) của bộ đệm dự định. Điểm yếu này cũng được liệt vào CWE TOP 25 (2021). Lỗ hổng này đã được cấp ID CWE là CWE-125.

Thông thường, điều này có thể cho phép kẻ tấn công đọc thông tin nhạy cảm từ các vị trí bộ nhớ khác hoặc gây ra sự cố. 

* Sự cố có thể xảy ra khi mã đọc một lượng dữ liệu thay đổi và cho rằng tồn tại một trọng điểm để dừng hoạt động đọc, chẳng hạn như NUL trong một chuỗi. 
* Một vài trường hợp, lỗi CWE 125 ​​có thể không nằm trong bộ nhớ ngoài giới hạn, khiến dữ liệu bị đọc quá mức, dẫn đến lỗi phân đoạn hoặc tràn bộ đệm.
* Sản phẩm có thể sửa đổi một chỉ mục hoặc thực hiện số học con trỏ tham chiếu đến một vị trí bộ nhớ nằm ngoài ranh giới của bộ đệm. 
* Thao tác đọc tiếp theo sẽ tạo ra kết quả không xác định hoặc không mong muốn.


Phương pháp thực hiện 

***
Fuzzing

***

Fuzz test (fuzzing) là một kỹ thuật mạnh mẽ để tạo ra số lượng lớn đầu vào đa dạng - ngẫu nhiên hoặc theo thuật toán - và tự động gửi mã được tạo ra với các đầu vào đó. Ngay cả với đầu vào ngẫu nhiên, nó thường có khả năng tạo ra các kết quả không mong muốn như treo máy, hỏng bộ nhớ hoặc tiêu tốn tài nguyên. Fuzzing tạo ra các trường hợp thử nghiệm lặp lại một cách hiệu quả, chỉ ra lỗi rõ ràng, giúp nhà phát triển chẩn đoán sự cố.


***
Automated Static Analysis

***

Phân tích dữ liệu tĩnh tự động, thường được gọi là Kiểm tra bảo mật ứng dụng tĩnh (SAST), có thể tìm thấy một số trường hợp về điểm yếu này bằng cách phân tích mã nguồn (hoặc mã nhị phân/mã biên dịch) mà không cần phải thực thi nó. Thông thường, điều này được thực hiện bằng cách xây dựng mô hình luồng dữ liệu và luồng điều khiển, sau đó tìm kiếm các mẫu có khả năng dễ bị khai thác khi kết nối "sources" (nguồn gốc của đầu vào) với "sinks" (đích nơi dữ liệu tương tác với các thành phần bên ngoài, lớp thấp hơn).

* Giả sử tất cả các đầu vào là độc hại. Sử dụng phương pháp xác thực đầu vào "chấp nhận ký tự đã biết", tức là sử dụng danh sách đầu vào có thể chấp nhận 
  tuân thủ nghiêm ngặt các thông số kỹ thuật. Từ chối bất kỳ đầu vào nào không tuân thủ nghiêm ngặt các thông số kỹ thuật hoặc biến nó thành thứ phù hợp.
  Khi thực hiện xác thực đầu vào, hãy xem xét tất cả các thuộc tính có khả năng liên quan, bao gồm độ dài, loại đầu vào, phạm vi đầy đủ các giá trị được 
  chấp nhận, đầu vào bị thiếu hoặc bổ sung, cú pháp, tính nhất quán giữa các trường liên quan.
* Đừng chỉ dựa vào việc tìm kiếm đầu vào độc hại hoặc không đúng định dạng. Điều này có thể bỏ sót ít nhất một đầu vào không mong muốn, đặc biệt nếu môi 
  trường của mã thay đổi. Điều này có thể cung cấp cho kẻ tấn công đủ chỗ để bỏ qua quá trình xác thực dự định. Tuy nhiên, danh sách từ chối có thể hữu 
  ích trong việc phát hiện các cuộc tấn công tiềm ẩn hoặc xác định đầu vào nào không đúng định dạng nên bị từ chối hoàn toàn.
  Để giảm khả năng đưa ra kết quả đọc ngoài giới hạn, hãy đảm bảo rằng bạn xác thực và đảm bảo tính toán chính xác cho mọi đối số độ dài, tính toán kích 
  thước bộ đệm hoặc độ lệch. Hãy đặc biệt cẩn thận khi dựa vào một trọng điểm (tức là ký tự đặc biệt như NUL) trong các đầu vào không đáng tin cậy.

Trong đoạn mã sau, phương thức lấy một giá trị từ một mảng tại một vị trí chỉ mục mảng cụ thể được cung cấp dưới dạng tham số đầu vào cho phương thức
![image](https://github.com/ducnorth2712/CWE-125/assets/112828799/0956baa9-3297-4429-824a-d92b02bdf659)

Tuy nhiên, phương pháp này chỉ xác minh rằng chỉ số mảng đã cho nhỏ hơn độ dài tối đa của mảng chứ không kiểm tra giá trị tối thiểu.

![image](https://github.com/ducnorth2712/CWE-125/assets/112828799/48102f0f-4b98-473f-bd71-20f59990d908)

Điều này sẽ cho phép một giá trị âm được chấp nhận làm chỉ mục mảng đầu vào, điều này sẽ dẫn đến kết quả đọc vượt quá giới hạn (CWE-125) và có thể cho phép truy cập vào bộ nhớ nhạy cảm. Chỉ số mảng đầu vào phải được kiểm tra để xác minh rằng nó nằm trong phạm vi tối đa và tối thiểu cần thiết cho mảng. Câu lệnh if cần được sửa đổi để bao gồm việc kiểm tra phạm vi tối thiểu

![image](https://github.com/ducnorth2712/CWE-125/assets/112828799/cd397bf5-853b-4891-bcca-05338d3f0f04)

