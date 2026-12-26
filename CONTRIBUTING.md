# 参与某刻开发

欢迎从校园使用体验、界面、后端、测试和文档参与项目。主仓库位于
[华科 GitLab](https://git.hust.edu.cn/whogenius/HUSTmomentfocus/-/tree/main)。

## 准备开发环境

使用 Python 3.11 或更高版本、Node.js 22.12 或更高版本及 npm。

```powershell
git clone https://git.hust.edu.cn/whogenius/HUSTmomentfocus.git
cd HUSTmomentfocus
git switch -c feat/your-change
cd backend
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --port 8000
```

在另一个终端启动前端：

```powershell
cd HUSTmomentfocus/frontend
npm ci
npm run dev
```

浏览器访问 `http://127.0.0.1:5173`。邮箱、AI、管理员和受邀学号设置见
[开发与运行手册](docs/DEVELOPMENT.md)；部署见 [deploy/README.md](deploy/README.md)。

## 提出问题与功能建议

在主仓库创建 Issue，说明使用场景、复现步骤、预期结果、实际结果及运行环境。
界面问题附截图，接口问题附路径、状态码和去除敏感信息的日志。
功能建议说明希望解决的校园问题，以及用户从哪个入口完成操作。

涉及密码、会话令牌或个人数据的问题，请通过项目维护者的私密联系方式报告，
避免在公开 Issue 中粘贴这些内容。

## 修改约定

- Python 保持现有 FastAPI、SQLAlchemy 和类型标注风格；前端采用 Vue 3 与 TypeScript。
- 身份、资源归属和会话权限在服务端校验，前端负责展示状态与操作反馈。
- 修改通知、举报、认证或会话时，检查跨账号访问、过期状态和重复操作。
- 修复内容匹配规则时，同时添加应拦截和正常表达的测试样例。
- 使用独立测试数据库；配置采用环境变量和示例文件。
- 邮箱密码、API Key、数据库、用户上传内容和签名文件保留在本地。

## 提交前检查

在 `backend` 目录执行：

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

在 `frontend` 目录执行：

```powershell
npm ci
npm run typecheck
npm run build
```

GitLab CI 配置见 [`.gitlab-ci.yml`](.gitlab-ci.yml)，包含后端测试、前端类型检查和生产构建。
GitHub 镜像继续使用 [Checks](.github/workflows/checks.yml)。

## 提交 Merge Request

1. 每个分支集中处理一个问题，提交消息写清变更，例如 `fix: 修复地点片段加载状态`。
2. 在 Merge Request 中说明问题、最终行为和验证结果；界面变更附操作截图。
3. 新增配置或改变使用流程时，同步更新 README、用户指南和更新日志。
4. 保留原始作者与提交记录，回复评审意见后继续在同一分支更新。

通过 Codex 辅助完成的修改同样需要作者审查、运行检查并验证实际操作。
提交时说明涉及的模块与人工验证结果。

项目原创代码采用 [MIT License](LICENSE)，第三方组件与资源说明见
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
