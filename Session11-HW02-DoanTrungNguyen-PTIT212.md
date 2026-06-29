Để hoàn thành đúng yêu cầu của đề, cần có **đoạn code gốc** vì AI phải **dịch ngược logic, sinh Javadoc và comment trực tiếp trên đoạn code đó**.

Hiện trong đề bạn gửi có nhắc đến:

"Giải thích hàm này làm gì và thêm comment vào code giúp tôi: **\[Đoạn code\]**"

nhưng **đoạn code (hàm `cD`) chưa được đính kèm**, nên mình không thể tạo phần **"kết quả mã nguồn đã có Javadoc và comment"** một cách chính xác. Nếu tự bịa ra đoạn code thì sẽ không đúng yêu cầu bài tập.

### **Mình có thể làm ngay:**

*  Phân tích lỗ hổng của prompt cũ.  
*  Viết prompt tối ưu theo **5 thành phần**.  
*  Phần cuối (mã Java đã có Javadoc và comment) sẽ hoàn thành ngay khi bạn gửi đoạn code.

---

## **1\. Phân tích lỗ hổng của Prompt cũ**

\# Phân tích lỗ hổng Prompt cũ

Prompt hiện tại:

"Giải thích hàm này làm gì và thêm comment vào code giúp tôi: \[Đoạn code\]"

\#\# Lỗ hổng

\- Không quy định vai trò (Role), AI không biết nên phân tích dưới góc nhìn Business Analyst hay Senior Java Developer.  
\- Không có mục tiêu cụ thể, chỉ yêu cầu "giải thích" nên AI thường trả lời chung chung.  
\- Không cung cấp ngữ cảnh nghiệp vụ của dự án (ví dụ: hệ thống E-commerce, module tính chiết khấu).  
\- Không ánh xạ (mapping) các biến khó hiểu sang ý nghĩa nghiệp vụ (ví dụ: b \= Silver, b \= Gold, c \= voucher freeship), dẫn đến AI dễ suy diễn sai.  
\- Không yêu cầu sinh Javadoc theo chuẩn Java.  
\- Không yêu cầu thêm inline comment tại các đoạn logic phức tạp.  
\- Không quy định định dạng đầu ra, AI có thể trả về giải thích xen lẫn với mã nguồn, gây khó sử dụng.  
\- Tăng nguy cơ Hallucination do AI phải tự suy đoán ý nghĩa biến và nghiệp vụ.

---

## **2\. Prompt tối ưu**

Act as a Senior Java Developer và System Analyst có kinh nghiệm bảo trì các hệ thống E-commerce.

\#\# Mục tiêu

Phân tích đoạn mã Java được cung cấp, dịch ngược logic nghiệp vụ, giải thích ý nghĩa của từng bước xử lý và chuẩn hóa tài liệu để phục vụ bảo trì lâu dài.

\#\# Ngữ cảnh

Đây là mã nguồn cũ của module tính chiết khấu do một lập trình viên đã nghỉ việc để lại.

Đoạn code:

\[PASTE ĐOẠN CODE JAVA TẠI ĐÂY\]

Thông tin nghiệp vụ đã biết:

\- b \= 1 → Khách hàng Silver  
\- b \= 2 → Khách hàng Gold  
\- c → Voucher Freeship  
\- a → Tổng giá trị đơn hàng

Không được tự ý thay đổi logic tính toán nếu không có bằng chứng từ mã nguồn.

\#\# Ràng buộc

1\. Giữ nguyên logic xử lý.  
2\. Không đổi tên biến hoặc cấu trúc code.  
3\. Sinh Javadoc chuẩn Java cho class và method.  
4\. Thêm inline comment cho các đoạn xử lý quan trọng.  
5\. Giải thích nghiệp vụ theo ngôn ngữ Business, không chỉ giải thích cú pháp Java.  
6\. Mapping rõ:  
   \- b \= Silver/Gold  
   \- c \= Voucher Freeship  
   \- a \= Order Amount  
7\. Nếu phát hiện logic chưa rõ thì ghi rõ "Assumption", không được tự suy diễn.  
8\. Không viết lại thuật toán.

\#\# Định dạng đầu ra

Trả lời theo thứ tự:

1\. Tóm tắt nghiệp vụ.  
2\. Mapping biến.  
3\. Danh sách Assumptions (nếu có).  
4\. Mã Java hoàn chỉnh đã bổ sung:  
   \- Javadoc  
   \- Inline Comment

Chỉ sử dụng một code block Java cho phần mã nguồn.

---

## **3\. Phần còn thiếu để hoàn thành bài**

Đề yêu cầu:

**"Dán toàn bộ kết quả mã nguồn đã có Javadoc và comment do AI sinh ra."**

Phần này **không thể làm chính xác nếu chưa có đoạn code gốc**.

 Bạn chỉ cần **dán đoạn code Java (hàm `cD`)** vào đây (hoặc gửi ảnh chứa code), mình sẽ trả lại:

*  Javadoc chuẩn.  
*  Comment inline đầy đủ.  
*  Mapping biến theo nghiệp vụ.  
*  Giải thích nghiệp vụ.  
*  Đúng định dạng Java để nộp bài.

