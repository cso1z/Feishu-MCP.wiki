# Wiki 文档说明

本目录包含 GitHub Wiki 的所有文档文件。**现在可以直接在这里编辑文档**，然后提交并推送到 GitHub Wiki。

## 📁 文件结构

```
doc/wiki-repo/
├── Home.md                   # Wiki 主页（GitHub Wiki 的首页）
├── _Sidebar.md               # Wiki 侧边栏导航
├── _Footer.md                # Wiki 页脚
│
├── 架构设计.md               # 架构设计文档
├── 核心模块详解.md           # 核心模块详解
├── 认证与授权机制.md         # 认证与授权机制
├── 开发者指南.md             # 开发者指南
├── API-参考文档.md           # API 参考文档
├── 最佳实践.md               # 最佳实践
├── MCP-协议实现.md           # MCP 协议实现
│
├── README.md                 # 本文件
├── SUBMODULE_GUIDE.md        # Git 子模块使用指南
├── GITHUB_WIKI_SETUP.md      # GitHub Wiki 设置指南
└── SUMMARY.md                # Wiki 文档结构总结
```

## 🔗 链接格式说明

### Wiki 内部链接

使用标准 Markdown 链接格式：
```markdown
[架构设计](架构设计)
[核心模块详解](核心模块详解)
[开发者指南](开发者指南)
```

### 外部链接

指向主仓库的链接使用完整 URL：
```markdown
[快速开始](https://github.com/cso1z/Feishu-MCP#%EF%B8%8F-快速开始)
[飞书配置指南](https://github.com/cso1z/Feishu-MCP/blob/main/FEISHU_CONFIG.md)
```

## 📝 如何编辑文档

### 直接编辑（推荐）

1. **直接编辑 Wiki 文件**：
   ```bash
   code doc/wiki-repo/架构设计.md
   # 或任何其他 Wiki 文件
   ```

2. **检查更改**：
   ```bash
   cd doc/wiki-repo
   git status
   ```

3. **提交并推送**：
   ```bash
   git add .
   git commit -m "docs: 更新架构设计文档"
   git push origin master
   ```

4. **更新主项目引用**（可选）：
   ```bash
   cd ../..
   git add doc/wiki-repo
   git commit -m "docs: 更新 Wiki 子模块引用"
   git push origin main
   ```

## ⚠️ 重要提示

1. **链接格式**
   - ✅ 正确：`[架构设计](架构设计)`（GitHub Wiki 标准 Markdown 格式）
   - ❌ 错误：`[架构设计](./architecture.md)` 或 `[[架构设计]]`（MediaWiki 格式，GitHub Wiki 不支持）

2. **文件名**
   - GitHub Wiki 不支持文件名中的空格
   - 使用连字符：`API-参考文档.md`（不是 `API 参考文档.md`）

3. **编码**
   - 确保文件使用 UTF-8 编码
   - 避免中文乱码问题

## 📚 相关文档

- [子模块使用指南](SUBMODULE_GUIDE) - Git 子模块详细操作说明
- [GitHub Wiki 设置指南](GITHUB_WIKI_SETUP) - 完整的设置步骤
- [Wiki 文档结构总结](SUMMARY) - 所有页面列表和链接关系

## 🚀 快速开始

```bash
# 进入 Wiki 目录
cd doc/wiki-repo

# 编辑文档
code 架构设计.md

# 提交更改
git add .
git commit -m "docs: 更新文档"
git push origin master
```

---

**提示**：所有文档都已配置好正确的链接关系，可以直接编辑使用。
