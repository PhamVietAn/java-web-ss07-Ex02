# Phân tích logic: Lỗi lặp code trong Controller

* **Nguyên tắc vi phạm:** Việc lặp lại đoạn code `model.addAttribute("categories", ...)` ở cả 3 hàm GET đang vi phạm nghiêm trọng nguyên tắc **DRY (Don't Repeat Yourself - Đừng lặp lại chính mình)** trong thiết kế phần mềm. Nguyên tắc này yêu cầu mỗi phần kiến thức hay logic nghiệp vụ chỉ nên có một sự thể hiện duy nhất trong toàn bộ hệ thống.

* **Rủi ro bảo trì (Nếu mở rộng ra 20 trang):**
    * **Bất đồng nhất dữ liệu:** Nếu sau này nhà hàng muốn thêm nhóm "Khai vị" hoặc sửa tên "Đồ uống" thành "Nước giải khát", lập trình viên sẽ phải đi tìm và sửa thủ công ở đúng 20 chỗ khác nhau. Chỉ cần rà soát sót 1 hàm, giao diện trang đó sẽ bị thiếu hoặc sai dữ liệu, sinh ra bug.
    * **Khó quản lý mã nguồn (Boilerplate Code):** File Controller sẽ chứa hàng chục dòng code thừa thãi giống hệt nhau, làm che khuất đi các logic nghiệp vụ (business logic) thực sự quan trọng của từng API. Điều này làm giảm tính dễ đọc (readability) của mã nguồn.
    * **Tốn effort kiểm thử (Testing):** Mỗi khi có sự thay đổi về nguồn dữ liệu `categories` (ví dụ: chuyển từ code cứng thành list lấy từ Database), bạn sẽ phải cập nhật và test lại toàn bộ các endpoint chứa đoạn code lặp đó thay vì chỉ test ở 1 nơi duy nhất.