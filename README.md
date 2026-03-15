# OpenSpec GitHub Agent Demo

> 🤖 这是一个实验性质的仓库，用于测试 AI 自动化开发流程

## 这是什么？

这个仓库由 **OpenSpec Agent** 监管。当你创建 Issue 时：

1. 🤖 Agent 会自动分析你的需求
2. 💬 在 Issue 评论区与你对话，澄清需求
3. 📋 生成 OpenSpec 规范文档
4. 💻 自动编写代码
5. 🔀 创建 Pull Request
6. ✅ CI 通过后自动合并

## 如何使用？

### 提交需求

1. 点击 **Issues** → **New Issue**
2. 描述你想要的功能或修复的问题
3. Agent 会在评论区与你对话

### 交互指令

| 指令 | 用途 |
|------|------|
| `/confirm` | 确认需求，开始开发 |
| `/cancel` | 取消当前流程 |
| `/status` | 查看执行状态 |

## 示例 Issue

```
标题: 添加用户登录功能

正文:
我想添加一个用户登录功能，用户可以用用户名和密码登录。
```

Agent 会回复：
```
🤖 感谢你的需求！我有几个问题想确认：

1. 是否需要支持第三方登录（微信/GitHub）？
2. 密码强度有什么要求？
3. 是否需要"记住我"功能？

请回答这些问题，或直接回复 /confirm 使用默认设置。
```

## 目录结构

```
openspec-agent-demo/
├── openspec/              # OpenSpec 规范目录
│   ├── config.yaml       # 配置
│   ├── specs/            # 需求规格
│   └── changes/          # 变更记录
│       └── archive/      # 已归档变更
├── src/                  # 源代码
├── tests/                # 测试
└── README.md
```

## 技术栈

- Node.js + TypeScript
- OpenSpec (规范驱动开发)
- GitHub Actions (CI/CD)

---

*Powered by OpenSpec Agent 🤖*
