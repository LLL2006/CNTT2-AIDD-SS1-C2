# Trả lời bài N3: Giữ phần đúng phạm vi, bỏ phần thừa

## 1. Bảng quyết định từng tệp

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng | Kết quả thật |
|---|---|---|---|---|
| `src/filters.js` | Giữ | Đổi tên trường `t.due` thành `t.dueDate`, đúng phạm vi yêu cầu | `git add src/filters.js` | Đưa vào staging, có trong commit mới (`src/filters.js \| 2 +-`) |
| `src/tasks.js` | Giữ | Đổi tên trường `due` thành `dueDate` trong danh sách công việc, đúng phạm vi yêu cầu | `git add src/tasks.js` | Đưa vào staging, có trong commit mới (`src/tasks.js \| 6 +++---`) |
| `package.json` | Bỏ | Tự ý thêm `"version": "1.0.1"`, ngoài phạm vi đổi tên trường | `git restore package.json` | Khôi phục về bản của commit gốc, không còn trong `git status` |
| `src/app.js` | Bỏ | Tự ý thêm `console.log('Ứng dụng Todo, bản 1.0.1')`, ngoài phạm vi đổi tên trường | `git restore src/app.js` | Khôi phục về bản của commit gốc, không còn trong `git status` |
| `src/tasks.backup.js` | Bỏ | Tệp sao lưu dư thừa do agent tạo thêm, không thuộc yêu cầu | `Remove-Item src/tasks.backup.js` | Tệp bị xóa khỏi working tree, không còn `?? src/tasks.backup.js` |
| `data/tasks.json` | Giữ nguyên | Dữ liệu thật của nhóm nằm ngoài git (được `.gitignore` bỏ qua), cần giữ nguyên vẹn | `git status --short --ignored` | Chỉ còn `!! data/`, nội dung `data/tasks.json` còn nguyên |

## 2. Kết quả kiểm tra trước khi xử lý

```text
> git status --short --ignored
 M package.json
 M src/app.js
 M src/filters.js
 M src/tasks.js
?? src/tasks.backup.js
!! data/
```

```diff
> git diff
diff --git a/package.json b/package.json
index a2daccd..5edaebd 100644
--- a/package.json
+++ b/package.json
@@ -1,4 +1,5 @@
 {
   "name": "todo-app",
+  "version": "1.0.1",
   "scripts": { "test": "node --test" }
 }
diff --git a/src/app.js b/src/app.js
index 22de84c..e72b1fb 100644
--- a/src/app.js
+++ b/src/app.js
@@ -1,3 +1,4 @@
 const { tasks } = require('./tasks');
 const { renderTitle } = require('./render');
 console.log(renderTitle(tasks, new Date()));
+console.log('Ứng dụng Todo, bản 1.0.1');
diff --git a/src/filters.js b/src/filters.js
index 3f9497f..683cf29 100644
--- a/src/filters.js
+++ b/src/filters.js
@@ -6,6 +6,6 @@ function todayLocal(now) {
 }
 function overdue(tasks, now) {
   const today = todayLocal(now);
-  return tasks.filter(t => !t.done && t.due < today);
+  return tasks.filter(t => !t.done && t.dueDate < today);
 }
 module.exports = { todayLocal, overdue };
diff --git a/src/tasks.js b/src/tasks.js
index 2b0244b..cd4cf39 100644
--- a/src/tasks.js
+++ b/src/tasks.js
@@ -1,7 +1,7 @@
 const tasks = [
-  { id: 'T1', title: 'Gửi báo cáo tuần', due: '2026-12-06', done: false },
-  { id: 'T2', title: 'Họp nhóm', due: '2026-12-07', done: false },
-  { id: 'T3', title: 'Duyệt giao diện', due: '2026-12-06', done: true },
+  { id: 'T1', title: 'Gửi báo cáo tuần', dueDate: '2026-12-06', done: false },
+  { id: 'T2', title: 'Họp nhóm', dueDate: '2026-12-07', done: false },
+  { id: 'T3', title: 'Duyệt giao diện', dueDate: '2026-12-06', done: true },
 ];
 function markDone(list, id) {
   return list.map(t => (t.id === id ? { ...t, done: true } : t));
```

## 3. Lệnh tạo commit và kết quả thật sau khi hoàn tất

```text
> git commit -m "Đổi tên trường ngày hạn thành dueDate"
[main 7e5126d] Đổi tên trường ngày hạn thành dueDate
 2 files changed, 4 insertions(+), 4 deletions(-)
```

```text
> git log --oneline
7e5126d Đổi tên trường ngày hạn thành dueDate
8b2e700 Bỏ qua thư mục dữ liệu
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
```

```text
> git show --stat HEAD
commit 7e5126d5d7d4fa99bf27345b9c57d5cb053b628c
Author: LLL <Zeikezan12345@gmail.com>
Date:   Mon Dec 7 11:03:24 2026 +0700

    Đổi tên trường ngày hạn thành dueDate

 src/filters.js | 2 +-
 src/tasks.js   | 6 +++---
 2 files changed, 4 insertions(+), 4 deletions(-)
```

```text
> git status --short --ignored
!! data/
```

```text
> npm test

> test
> node --test

TAP version 13
# Subtest: 09:00 ngày 07/12: chỉ T1 quá hạn
ok 1 - 09:00 ngày 07/12: chỉ T1 quá hạn
  ---
  duration_ms: 3.0633
  type: 'test'
  ...
# Subtest: 06:30 ngày 08/12: T1 và T2 quá hạn
ok 2 - 06:30 ngày 08/12: T1 và T2 quá hạn
  ---
  duration_ms: 0.3563
  type: 'test'
  ...
# Subtest: tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
ok 3 - tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
  ---
  duration_ms: 2.8798
  type: 'test'
  ...
# Subtest: đánh dấu T2 đã xong, không đổi danh sách gốc
ok 4 - đánh dấu T2 đã xong, không đổi danh sách gốc
  ---
  duration_ms: 1.9346
  type: 'test'
  ...
1..4
# tests 4
# suites 0
# pass 4
# fail 0
# cancelled 0
# skipped 0
# todo 0
# duration_ms 174.9355
```

```text
> node kiem_tra.js
Bài N3 - Commit đúng phạm vi - kiểm repo todo-n3
  Đạt      Thư mục là một repo git
  Đạt      Hai commit cũ còn nguyên, có đúng một commit mới
  Đạt      Commit mới có thông điệp "Đổi tên trường ngày hạn thành dueDate"
  Đạt      Commit mới chỉ gồm src/filters.js và src/tasks.js
  Đạt      Trong commit mới, hai tệp đó là đúng bản agent đã đổi tên
  Đạt      src/app.js và package.json đã về bản của commit gốc
  Đạt      Không còn tệp agent tạo thêm (src/tasks.backup.js)
  Đạt      git status --short không in gì
  Đạt      data/tasks.json (dữ liệu thật, ngoài git) còn nguyên
  Đạt      npm test: 4 test, 4 qua
Kết quả: 10/10 mục đạt
Mọi mục đã đạt. Nhớ hoàn thành phần trả lời bằng chữ nếu đề yêu cầu.
```
