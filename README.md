# 智能知识问答 Agent 系统

> 基于多 Agent 协作架构的企业级知识库问答平台，集成 Claude AI，支持语义检索与链式推理。

🔗 **在线演示**：https://YOUR_USERNAME.github.io/knowledge-agent

---

## 功能特性

- **多 Agent 流水线**：意图识别 → 语义检索 → 多跳推理 → 答案合成 → 质检验证
- **知识库管理**：支持动态添加文档，实时入库
- **智能问答**：基于 Claude API，回答精准并标注来源
- **响应统计**：实时显示查询次数与平均响应时间

## 快速部署到 GitHub Pages

### 方法一：直接上传（推荐新手）

1. 在 GitHub 创建新仓库（如 `knowledge-agent`）
2. 上传 `index.html` 文件
3. 进入仓库 **Settings → Pages**
4. Source 选择 `Deploy from a branch`，Branch 选 `main`，目录选 `/ (root)`
5. 点击 Save，等待约 1 分钟即可访问

### 方法二：使用 GitHub Actions 自动部署

1. 将本仓库 Push 到 GitHub
2. 进入 **Settings → Pages**，Source 选择 `GitHub Actions`
3. 工作流会自动运行并部署

## 使用说明

1. 打开演示页面后，点击右上角 **API Key** 按钮
2. 输入你的 [Anthropic API Key](https://console.anthropic.com/keys)
3. Key 仅存于本地浏览器，不会上传至任何服务器
4. 即可开始向知识库提问，或点击左侧「添加文档」上传自定义内容

## 技术栈

- 纯原生 HTML / CSS / JavaScript，无需构建
- Anthropic Claude API (`claude-sonnet-4-20250514`)
- Tabler Icons

## License

MIT
