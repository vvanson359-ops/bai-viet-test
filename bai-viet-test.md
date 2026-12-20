# Bài viết test

Dec 20, 2026 · @VŨ VĂN SƠN

## Lời mở đầu

Dùng Claude tốt không đòi hỏi bạn biết lập trình. Bạn cần hai thứ: một tài khoản được thiết lập đúng và khả năng giao việc rõ ràng.

Bài viết này đi theo đúng thứ tự đó. Chương 1 giúp bạn làm quen và cài đặt. Chương 2 hướng dẫn cách giao việc để nhận về kết quả dùng được.

## Giới thiệu tác giả

\[Điền tên, công việc hiện tại và lý do bạn viết về Claude, khoảng 3–4 câu.\]

## Chương 1. Bắt đầu với Claude AI: “Người đồng hành” mới

### 1.1. Claude AI là gì và triết lý “Human-Centric AI”

Claude là trợ lý AI do công ty Anthropic phát triển. Bạn trò chuyện bằng ngôn ngữ thường ngày để nhờ Claude viết, tóm tắt, phân tích, lên ý tưởng hoặc lập trình.

Anthropic mô tả [sứ mệnh của mình](https://www.anthropic.com/company) là phát triển AI tiên tiến có trách nhiệm, vì lợi ích lâu dài của nhân loại. Trong bài này, “Human-Centric AI” (AI lấy con người làm trung tâm) được hiểu theo ba nguyên tắc khi sử dụng:

- **Con người đặt mục tiêu.** Claude hỗ trợ cách làm, bạn quyết định làm gì và vì sao.
- **Con người kiểm tra.** Claude có thể sai, kể cả khi viết rất trôi chảy.
- **Con người chịu trách nhiệm.** Quyết định cuối cùng luôn thuộc về bạn.

### 1.2. Claude và các công cụ AI khác – chọn đúng công cụ cho đúng việc

Không có công cụ nào tốt nhất cho mọi việc, và các sản phẩm AI thay đổi rất nhanh. Thay vì tin vào bảng xếp hạng, hãy bắt đầu từ công việc.

| Nhu cầu | Nên bắt đầu với |
| --- | --- |
| Viết, biên tập, phân tích tài liệu dài | Trợ lý hội thoại như Claude |
| Làm việc ngay trong bộ ứng dụng văn phòng | Trợ lý tích hợp sẵn trong bộ ứng dụng đó |
| Tạo ảnh hoặc video | Công cụ chuyên tạo hình ảnh, video |
| Tra cứu tin mới | Công cụ có tìm kiếm web và dẫn nguồn |
| Tính toán chính xác, lưu trữ số liệu | Bảng tính hoặc phần mềm chuyên dụng |

Cách chọn đáng tin nhất là giao **cùng một việc thật** cho hai hoặc ba công cụ. Sau đó so sánh độ chính xác, thời gian phải sửa và chi phí.

### 1.3. Lộ trình thiết lập tài khoản

1. Vào `claude.ai` hoặc tải ứng dụng từ trang chính thức. Claude có bản web, máy tính (Mac, Windows) và điện thoại (iOS, Android).
2. Tạo tài khoản theo hướng dẫn trên màn hình. Anthropic [yêu cầu người dùng từ 18 tuổi](https://support.claude.com/en/articles/8114491-get-started-with-claude) và ở khu vực được hỗ trợ.
3. Bắt đầu bằng gói miễn phí và dùng thử với việc thật trong một tuần.
4. Chỉ nâng cấp khi thường xuyên chạm giới hạn hoặc cần tính năng của gói trả phí.

| Gói cá nhân | Giá mỗi tháng | Phù hợp với |
| --- | --- | --- |
| Free | 0 USD | Người mới, nhu cầu nhẹ |
| Pro | 20 USD, hoặc 17 USD nếu trả theo năm | Người dùng hằng ngày |
| Max | 100 USD | Người dùng cường độ cao |
| Ultra | 200 USD | Người cần mức sử dụng cao nhất |

Giá chưa gồm thuế, theo [trang giá của Claude](https://claude.com/pricing) ngày 20/12/2026, và có thể thay đổi.

### 1.4. Giao diện và hệ sinh thái làm việc

Màn hình chính xoay quanh ô nhập nội dung: bạn viết yêu cầu, đính kèm tài liệu và nhận kết quả tại đó. Xung quanh là các tính năng giúp công việc có tổ chức hơn:

- **Projects:** gom các cuộc trò chuyện và tài liệu của cùng một công việc. Gói miễn phí có tối đa 5 Project.
- **Artifacts:** sản phẩm hiển thị riêng để xem và chỉnh sửa, như tài liệu, trang web, biểu đồ.
- **Connectors:** kết nối Claude với ứng dụng và dữ liệu bạn đang dùng.
- **Skills:** bộ hướng dẫn đóng gói sẵn cho một loại công việc.
- **Memory:** giúp Claude ghi nhớ thông tin qua nhiều cuộc trò chuyện.

Người mới nên bắt đầu với hội thoại và Projects. Những phần còn lại có thể học khi phát sinh nhu cầu.

### 1.5. Cài đặt cơ bản

- **Giới thiệu về bạn:** ghi nghề nghiệp, ngôn ngữ và cách trả lời bạn thích trong phần tùy chọn cá nhân.
- **Quyền riêng tư:** với các gói cá nhân, bạn có thể chọn không cho dùng dữ liệu để huấn luyện mô hình. Hãy xem mục này trước khi đưa tài liệu công việc vào.
- **Kết nối:** chỉ bật những ứng dụng thật sự cần.
- **Bảo mật:** bảo vệ email đăng nhập bằng xác thực hai lớp.

Ví dụ phần giới thiệu:

```text
Tôi là chủ một cửa hàng trà nhỏ. Hãy trả lời bằng tiếng Việt,
ngắn gọn, đưa kết luận trước. Khi thiếu thông tin, hãy hỏi lại
thay vì phỏng đoán.
```

### 1.6. Bài tập thực hành: 15 phút thiết lập

- [ ] **Phút 1–3:** đăng nhập và xem qua giao diện.
- [ ] **Phút 4–6:** viết phần giới thiệu về bạn.
- [ ] **Phút 7–8:** kiểm tra cài đặt quyền riêng tư.
- [ ] **Phút 9–11:** tạo một Project cho công việc chính.
- [ ] **Phút 12–15:** đưa vào một tài liệu không nhạy cảm, nhờ tóm tắt thành 5 ý rồi đối chiếu với bản gốc.

### 1.7. Bảng thuật ngữ chương 1

| Thuật ngữ | Giải thích |
| --- | --- |
| AI tạo sinh | AI có khả năng tạo nội dung mới như văn bản, mã lệnh |
| Mô hình | “Bộ não” xử lý yêu cầu; Claude có nhiều mô hình với tốc độ và năng lực khác nhau |
| Project | Không gian gom hội thoại và tài liệu theo công việc |
| Artifact | Sản phẩm Claude tạo ra, hiển thị riêng để xem và sửa |
| Connector | Cầu nối giữa Claude và ứng dụng khác |
| Giới hạn sử dụng | Lượng sử dụng tối đa trong một khoảng thời gian |

## Chương 2. Nghệ thuật giao việc: Công thức “Nhà quản lý AI”

### 2.1. Từ “chat” sang “giao việc” – tư duy nhà quản lý AI

Hãy xem Claude như một nhân viên mới: làm nhanh, viết tốt, nhưng chưa biết gì về công việc của bạn. Người quản lý giỏi không nói “viết cho tôi cái email” rồi chờ may mắn. Họ nói rõ email gửi cho ai, để đạt điều gì và cần tránh gì.

Trước khi gửi một yêu cầu, hãy tự hỏi: *“Một đồng nghiệp mới đọc đoạn này có làm được ngay không?”* Nếu họ phải hỏi lại, đề bài còn thiếu.

### 2.2. Công thức R-I-S-E-N – năm thành tố của một đề bài hoàn chỉnh

| Thành tố | Câu hỏi | Ví dụ |
| --- | --- | --- |
| **R** – Role (vai trò) | Claude làm với tư cách ai? | Người chăm sóc khách hàng của cửa hàng trà |
| **I** – Instructions (chỉ dẫn) | Việc chính là gì? | Viết tin nhắn mời khách cũ đặt quà Tết |
| **S** – Steps (các bước) | Theo trình tự nào? | Cảm ơn, giới thiệu hộp quà, nêu ưu đãi, mời trả lời |
| **E** – End goal (mục tiêu) | Để đạt điều gì? | Khách nhắn lại để giữ hộp quà |
| **N** – Narrowing (giới hạn) | Phạm vi, định dạng ra sao? | Tối đa 90 chữ, giọng thân thiện, không hối thúc |

Việc nhỏ không cần đủ năm phần. Nếu chỉ thêm được một phần, hãy thêm mục tiêu.

### 2.3. Kỹ thuật cung cấp ngữ cảnh – sức mạnh thực sự của Claude

- **Đưa tài liệu gốc** thay vì kể lại bằng trí nhớ.
- **Đưa 3–5 bài mẫu** thay vì chỉ tả phong cách bằng tính từ.
- **Giải thích lý do:** “Không dùng bảng, vì tôi sẽ dán vào Zalo” hữu ích hơn “Không dùng bảng”.
- **Đặt tài liệu dài lên trước,** câu hỏi xuống cuối.
- **Nhờ Claude hỏi lại:** “Trước khi viết, hãy hỏi tôi tối đa 5 câu quan trọng nhất.”

Không đưa mật khẩu, số thẻ hoặc dữ liệu cá nhân của khách hàng vào đề bài.

### 2.4. Prompt Engineering nâng cao

1. **Chia nhỏ việc lớn:** duyệt dàn ý trước, viết chi tiết sau.
2. **Xin nhiều phương án:** yêu cầu các hướng khác nhau về bản chất, kèm ưu và nhược điểm.
3. **Giao vai phản biện:** nhờ Claude tìm năm điểm yếu nhất của bản kế hoạch.
4. **Đặt tiêu chí kiểm tra:** độ dài, nguồn của từng con số, yêu cầu bắt buộc.
5. **Quy định khuôn đầu ra:** đưa sẵn các đề mục để Claude điền vào.

### 2.5. Xử lý lỗi: “dạy lại” thay vì bắt đầu lại từ đầu

Khi kết quả chưa đạt, hãy góp ý theo ba phần: **Giữ – Sửa – Vì sao**.

> Giữ nguyên đoạn mở đầu. Sửa đoạn hai thành một tình huống tặng quà cụ thể, vì khách quan tâm cảm xúc của người nhận hơn là thành phần trà.

Nếu đã góp ý hai, ba lần mà lỗi vẫn lặp lại, hãy nhờ Claude tóm tắt những gì đã chốt. Sau đó mở cuộc trò chuyện mới với một đề bài rõ hơn.

### 2.6. Bài tập thực hành và lộ trình 3 ngày

- [ ] **Ngày 1 – Viết đề bài:** giao một việc thật bằng một câu ngắn, rồi giao lại theo R-I-S-E-N. So sánh hai kết quả.
- [ ] **Ngày 2 – Thêm ngữ cảnh:** bổ sung tài liệu và ba bài mẫu, rồi chạy lại đề bài.
- [ ] **Ngày 3 – Góp ý và lưu mẫu:** sửa kết quả bằng Giữ – Sửa – Vì sao, rồi lưu đề bài tốt nhất để dùng lại.

### 2.7. Bảng thuật ngữ chương 2

| Thuật ngữ | Giải thích |
| --- | --- |
| Prompt | Đề bài bạn gửi để giao việc cho Claude |
| Ngữ cảnh | Thông tin nền giúp Claude hiểu tình huống |
| Few-shot | Kèm vài ví dụ mẫu trong đề bài |
| Ảo giác AI | Thông tin sai nhưng được trình bày như thật |
| Tinh chỉnh lặp | Góp ý và sửa qua từng lượt |

### 2.8. Tài liệu chương 2

Mẫu đề bài để sao chép:

```text
Vai trò: Bạn là [vai trò] trong bối cảnh [bối cảnh].
Nhiệm vụ: [động từ + sản phẩm].
Các bước: 1. [...] 2. [...] 3. [...]
Mục tiêu: Dành cho [ai], để [làm gì].
Giới hạn: [độ dài, định dạng, giọng điệu, điều cần tránh].
Nếu thiếu thông tin, hãy hỏi tôi trước.
```

Đọc thêm:

- [Chương 2 bản đầy đủ](https://claude.ai/artifact/BV91G3DDb44z9in1Ee9i6v), có thêm ví dụ, bảng lỗi thường gặp và đề bài mẫu.
- [Hướng dẫn viết prompt của Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) (tiếng Anh).

## Lời kết

Hãy bắt đầu bằng một việc bạn phải làm trong tuần này. Viết đề bài rõ, đưa đủ ngữ cảnh, kiểm tra kết quả và lưu lại cách làm hiệu quả.
