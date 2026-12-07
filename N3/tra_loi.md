# Trả lời bài N3: Giữ phần đúng phạm vi, bỏ phần thừa

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/filters.js` | Giữ | Đổi tên trường `t.due` thành `t.dueDate`, đúng phạm vi yêu cầu | `git add src/filters.js` |
| `src/tasks.js` | Giữ | Đổi tên trường `due` thành `dueDate` trong danh sách công việc, đúng phạm vi yêu cầu | `git add src/tasks.js` |
| `package.json` | Bỏ | Tự ý thêm `"version": "1.0.1"`, ngoài phạm vi đổi tên trường | `git restore package.json` |
| `src/app.js` | Bỏ | Tự ý thêm `console.log('Ứng dụng Todo, bản 1.0.1')`, ngoài phạm vi đổi tên trường | `git restore src/app.js` |
| `src/tasks.backup.js` | Bỏ | Tệp sao lưu dư thừa do agent tạo thêm, không thuộc yêu cầu | `Remove-Item src/tasks.backup.js` |
| `data/tasks.json` | Giữ nguyên | Dữ liệu thật của nhóm nằm ngoài git (được `.gitignore` bỏ qua), cần giữ nguyên vẹn | Không tác động (chỉ kiểm tra bằng `git status --short --ignored`) |

## Commit cuối cùng

```text
git commit -m "Đổi tên trường ngày hạn thành dueDate"
```
