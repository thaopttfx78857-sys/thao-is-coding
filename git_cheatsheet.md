# Git Cheat Sheet – Cho người mới bắt đầu

> 📌 File Markdown (.md) – có thể mở và preview trực tiếp trong **VS Code**

---

## 1. Git là gì?

- **Git**: Hệ thống quản lý phiên bản (Version Control System)
- **Repository (repo)**: Nơi lưu source code + lịch sử thay đổi
- **Working Directory**: Thư mục bạn đang code
- **Staging Area**: Nơi chuẩn bị file trước khi commit
- **Commit**: Lưu lại một mốc thay đổi
- **Remote**: Repo online (GitHub, GitLab, Bitbucket)

---

## 2. Cấu hình Git (chỉ cần làm 1 lần)

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

Kiểm tra:
```bash
git config --list
```

---

## 3. Tạo hoặc clone repository

### Tạo repo mới
```bash
git init
```

### Clone repo có sẵn
```bash
git clone <repo_url>
```

---

## 4. Kiểm tra trạng thái & lịch sử

```bash
git status        # Xem trạng thái file
git log           # Lịch sử commit đầy đủ
git log --oneline # Lịch sử gọn
```

---

## 5. Add & Commit

### Thêm file vào staging
```bash
git add file.txt
git add .        # Thêm tất cả file
```

### Commit
```bash
git commit -m "Commit message rõ nghĩa"
```

---

## 6. Làm việc với Remote (GitHub / GitLab)

### Xem remote
```bash
git remote -v
```

### Thêm remote
```bash
git remote add origin <repo_url>
```

### Push code
```bash
git push origin main
```

### Pull code mới nhất
```bash
git pull origin main
```

---

## 7. Branch (Nhánh)

### Xem danh sách branch
```bash
git branch
```

### Tạo branch mới
```bash
git branch feature-login
```

### Chuyển branch
```bash
git checkout feature-login
# hoặc (khuyến nghị)
git switch feature-login
```

### Tạo & chuyển branch nhanh
```bash
git checkout -b feature-login
```

---

## 8. Merge branch

```bash
git checkout main
git merge feature-login
```

---

## 9. Undo / Hoàn tác cơ bản

### Bỏ file khỏi staging
```bash
git restore --staged file.txt
```

### Bỏ thay đổi trong file (chưa commit)
```bash
git restore file.txt
```

### Sửa commit gần nhất (message hoặc file)
```bash
git commit --amend
```

---

## 10. Xóa file

```bash
git rm file.txt
git commit -m "Remove file"
```

---

## 11. .gitignore

Dùng để **bỏ qua file không cần track**

Ví dụ `.gitignore`:
```text
node_modules/
.env
*.log
.idea/
.DS_Store
```

---

## 12. Quy trình Git cơ bản (Newbie Workflow)

```text
1. git pull
2. Code / chỉnh sửa file
3. git add .
4. git commit -m "message"
5. git push
```

---

## 13. Lệnh dùng nhiều nhất (Summary)

```bash
git status
git add .
git commit -m "msg"
git pull
git push
git checkout -b new-branch
git merge branch-name
```

---

## 14. Best Practices cho người mới

- ✅ Commit **nhỏ, rõ nghĩa**
- ✅ Mỗi task → 1 branch
- ✅ Luôn `git pull` trước khi `git push`
- ❌ Không commit file nhạy cảm (`.env`, key, password)

---

## 15. Gợi ý mở rộng

- Git workflow cho team (feature / develop / release)
- Git cho **QA / Automation Tester**
- Git + CI/CD (Jenkins, GitLab CI)

---

📌 Tip VS Code:
- Mở preview Markdown: `Cmd + Shift + V` (Mac)
- Hoặc click **Open Preview**

