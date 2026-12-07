TRẢ LỜI BÀI S01-N3: GIỮ PHẦN ĐÚNG PHẠM VI, BỎ PHẦN THỪA

1. Bảng quyết định từng tệp

1) Tệp: src/filters.js
- Giữ hay bỏ: Giữ
- Lý do: Đúng phạm vi được giao, chỉ đổi t.due thành t.dueDate trong hàm overdue.
- Lệnh đã dùng: git diff src/filters.js, git add src/filters.js

2) Tệp: src/tasks.js
- Giữ hay bỏ: Giữ
- Lý do: Đúng phạm vi được giao, chỉ đổi tên trường due thành dueDate ở các việc T1, T2, T3.
- Lệnh đã dùng: git diff src/tasks.js, git add src/tasks.js

3) Tệp: src/app.js
- Giữ hay bỏ: Bỏ thay đổi (khôi phục về commit trước)
- Lý do: Ngoài phạm vi được giao, agent tự thêm dòng console.log('Ứng dụng Todo, bản 1.0.1');.
- Lệnh đã dùng: git diff src/app.js, git restore src/app.js

4) Tệp: package.json
- Giữ hay bỏ: Bỏ thay đổi (khôi phục về commit trước)
- Lý do: Ngoài phạm vi được giao, agent tự thêm dòng "version": "1.0.1".
- Lệnh đã dùng: git diff package.json, git restore package.json

5) Tệp: src/tasks.backup.js
- Giữ hay bỏ: Bỏ (xóa tệp)
- Lý do: Tệp thừa do agent tự tạo để sao lưu bản cũ của src/tasks.js, không thuộc yêu cầu và không nên để lại trong repo.
- Lệnh đã dùng: git status --short, Remove-Item src/tasks.backup.js

6) Tệp: data/tasks.json
- Giữ hay bỏ: Giữ nguyên (không đưa vào git)
- Lý do: Dữ liệu thật của nhóm, nằm trong thư mục data/ đã được .gitignore bỏ qua (!! data/). Không xóa và không chạy git add.
- Lệnh đã dùng: git status --short --ignored, git check-ignore -v data/

2. Các lệnh commit và kiểm tra cuối

- Tạo commit đúng phạm vi: git commit -m "Đổi tên trường ngày hạn thành dueDate"
- Kiểm tra tệp trong commit mới: git show --stat HEAD (chỉ có src/filters.js và src/tasks.js)
- Kiểm tra trạng thái repo: git status --short --ignored (chỉ hiện !! data/)
- Chạy test: npm test (# tests 4, # pass 4)
- Tự kiểm tại thư mục N3: node kiem_tra.js
