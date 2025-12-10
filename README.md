def hello():
    return "Hello GitHub!"

if __name__ == "__main__":
    print(hello())
# 示例项目

这是一个示例项目，用于演示如何提交代码到 GitHub。

运行：

```bash
python app.py

---

# ✅ 二、GitHub 提交流程（复制即可使用）

假设你已经在 GitHub 创建了一个仓库，例如：  
`https://github.com/yourname/demo`

以下命令可直接把项目提交到仓库：

```bash
# 1. 创建项目文件夹
mkdir demo
cd demo

# 2. 创建示例代码文件
echo 'def hello():
    return "Hello GitHub!"

if __name__ == "__main__":
    print(hello())' > app.py

# 3. 创建 README
echo '# 示例项目

这是一个示例项目，用于演示如何提交代码到 GitHub。

运行：

\`\`\`
python app.py
\`\`\`
' > README.md

# 4. 初始化 git
git init

# 5. 关联 GitHub 仓库
git remote add origin https://github.com/yourname/demo.git

# 6. 添加并提交
git add .
git commit -m "Initial commit"

# 7. 推送到 GitHub
git branch -M main
git push -u origin main
