# BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp và tối ưu - Iterative Prompting)

## Đáp án lựa chọn

**Phương án C**

## Phân tích

Phương án C thể hiện đúng tư duy **Iterative Prompting** vì người dùng không chấp nhận ngay kết quả đầu tiên của AI mà thực hiện quy trình gồm ba bước:

### 1. Đánh giá kết quả (Evaluate)

Sau khi AI sinh mã nguồn kiểm tra số nguyên tố bằng cách duyệt từ `2` đến `n - 1`, người dùng đánh giá rằng thuật toán tuy đúng về mặt logic nhưng chưa tối ưu về hiệu năng đối với các giá trị lớn.

### 2. Nhận diện vấn đề (Identify Issues)

Người dùng xác định chính xác điểm chưa tốt là vòng lặp đang chạy quá nhiều lần, dẫn đến độ phức tạp thời gian là:

```text
O(n)
```

Trong khi bài toán kiểm tra số nguyên tố có thể tối ưu bằng cách chỉ cần kiểm tra các ước từ `2` đến căn bậc hai của `n`.

### 3. Tinh chỉnh Prompt (Refine Prompt)

Người dùng tiếp tục sử dụng chính phiên chat hiện tại và cung cấp phản hồi cụ thể cho AI:

* Chỉ rõ điểm chưa tối ưu.
* Giải thích lý do cần cải thiện.
* Đưa ra hướng giải quyết mong muốn:

  * Duyệt đến `Math.sqrt(n)`.
  * Giảm độ phức tạp từ `O(n)` xuống `O(sqrt(n))`.

Nhờ giữ nguyên ngữ cảnh cuộc hội thoại, AI có thể hiểu chính xác phần nào cần sửa và tạo ra phiên bản tốt hơn mà không phải bắt đầu lại từ đầu.

### Kết luận

Đây chính là bản chất của Iterative Prompting:

```text
Đánh giá kết quả
        ↓
Nhận diện điểm chưa tốt
        ↓
Bổ sung hướng dẫn cụ thể
        ↓
AI cải tiến kết quả
```

---

## Tại sao phương án A không hiệu quả

Phương án A bỏ qua hoàn toàn lợi thế của AI trong quy trình cộng tác.

Mặc dù người lập trình có thể tự viết lại mã nguồn, nhưng việc từ bỏ ngay sau phản hồi đầu tiên không tận dụng được khả năng cải thiện kết quả thông qua đối thoại nhiều vòng. Điều này đi ngược với tinh thần Iterative Prompting là liên tục tinh chỉnh và hướng dẫn AI để đạt kết quả mong muốn.

---

## Tại sao phương án B không hiệu quả

Phương án B mở một cuộc trò chuyện mới và chỉ thay đổi cách viết prompt một cách ngẫu nhiên mà không cung cấp thông tin về lỗi hoặc yêu cầu tối ưu cụ thể.

Việc đổi chữ hoa, chữ thường hoặc gửi lại prompt cũ không giúp AI hiểu được vấn đề của kết quả trước đó. Đồng thời, khi mở phiên chat mới, toàn bộ ngữ cảnh đánh giá và phản hồi ở lần trước bị mất, khiến AI phải bắt đầu suy luận lại từ đầu.

Do đó, phương án B không thực hiện được các bước "Nhận diện lỗi" và "Tinh chỉnh yêu cầu", nên không phản ánh đúng quy trình Iterative Prompting.
