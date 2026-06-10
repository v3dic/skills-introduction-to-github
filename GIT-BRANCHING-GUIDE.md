# Git 分支工作流完全指南

## 什麼是 Git 分支？

Git 分支就像「平行宇宙」。你可以在不同的分支上做不同的工作，互不影響。

## 基本命令

### 1. 查看分支
```bash
git branch              # 看本地分支
git branch -a           # 看所有分支（包括遠程）
```

### 2. 創建分支
```bash
# 方式 A：先建立，再切換
git branch feature/my-feature
git checkout feature/my-feature

# 方式 B：一步完成（推薦）
git checkout -b feature/my-feature
```

### 3. 切換分支
```bash
git checkout main                    # 切換到 main
git checkout feature/my-feature      # 切換到新功能分支
```

### 4. 提交更改
```bash
git add .                    # 準備文件
git commit -m "描述改動"     # 保存到本地
git push origin branch-name  # 推送到 GitHub
```

### 5. 合併分支
```bash
git checkout main              # 先回到 main
git pull origin main           # 確保 main 是最新
git merge feature/my-feature   # 合併特性分支
git push origin main           # 推送更新
```

## 分支命名慣例（專業做法）

- `main` - 生產分支（最穩定）
- `develop` - 開發分支
- `feature/描述` - 新功能分支（例：feature/add-auth）
- `fix/描述` - 修復分支（例：fix/login-bug）
- `hotfix/描述` - 緊急修復（例：hotfix/security-patch）

## 實際工作流程示意

```
main (生產)
  ↑
  ├─ feature/git-learning-guide (我現在在這裡)
  ├─ feature/api-integration
  └─ fix/bug-in-ui

(每個分支獨立工作，完成後合併回 main)
```

## 常見操作

### 查看分支歷史
```bash
git log --oneline --graph --all --decorate
```

### 刪除分支
```bash
git branch -d feature/old-feature        # 本地刪除
git push origin --delete feature/old-feature  # 遠程刪除
```

### 從遠程同步
```bash
git fetch origin           # 同步遠程信息
git pull origin main       # 拉取 main 最新內容
```

## 🔑 記住這些！

1. **main 是神聖的** - 不要直接在 main 上工作
2. **Always 新建分支** - 每個功能/修復都用新分支
3. **Push 常常** - 這樣備份在 GitHub 上
4. **PR（Pull Request）很重要** - 讓別人審查你的代碼
5. **分支名稱要清晰** - 讓人知道你在做什麼

## 實際例子

```bash
# 開始新功能
git checkout -b feature/add-dark-mode

# 做一些改動
echo "dark mode code" > dark-mode.js

# 提交
git add dark-mode.js
git commit -m "Add: dark mode support"
git push origin feature/add-dark-mode

# 在 GitHub 上建立 PR
# 等待審查通過
# 合併到 main

# 完成！🎉
```

---

**提示**：Git 改變了軟件開發的方式。掌握它，你就掌握了現代開發的核心！
