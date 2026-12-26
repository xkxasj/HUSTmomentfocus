<p align="center">
  <img src="docs/assets/banner.jpg" alt="某刻 MomentFocus：基于校园空间与个性化表达的轻社交开源平台" width="100%">
</p>

<div align="center">
  <h1>某刻 MomentFocus</h1>
  <h3>在熟悉的校园地点留下片段，从共鸣开始，再决定要不要交流</h3>
  <p>
    邢可馨 · 钱皓冉 · 郭朝芝<br>
    华中科技大学联创团队 · 谁是起名天才队
  </p>
  <p>
    <a href="https://github.com/xkxasj/HUSTmomentfocus/actions/workflows/checks.yml"><img src="https://github.com/xkxasj/HUSTmomentfocus/actions/workflows/checks.yml/badge.svg?branch=main" alt="Checks"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-0F4D92" alt="MIT License"></a>
    <img src="https://img.shields.io/badge/Vue_3-TypeScript-3F8045" alt="Vue 3 + TypeScript">
    <img src="https://img.shields.io/badge/FastAPI-SQLite-B64342" alt="FastAPI + SQLite">
    <img src="https://img.shields.io/badge/platform-Web_%7C_Android-6F3F86" alt="Web | Android">
  </p>
  <h3>
    <a href="https://github.com/xkxasj/HUSTmomentfocus/releases/tag/demo-video-20261130">🎬 演示视频</a> |
    <a href="https://github.com/xkxasj/HUSTmomentfocus/releases">📱 Android 测试版</a> |
    <a href="#快速开始">🚀 快速开始</a> |
    <a href="#系统设计">🧩 系统设计</a> |
    <a href="docs/USER_GUIDE.md">📖 使用指南</a> |
    <a href="https://git.hust.edu.cn/whogenius/HUSTmomentfocus/-/tree/main">🏫 华科 GitLab</a>
  </h3>
</div>

某刻是一款以华中科技大学校园地图为入口的匿名轻社交应用。同学们把当下的感受留在主图、青年园或食堂，其他人走到同一个地方时能读到它，可以点一次共鸣，留一句公开回声，也可以发出私聊邀请。对方接受后，对话才会开始，双方随时可以结束。

<p align="center">
  <img src="docs/assets/teaser.png" alt="一条片段的旅程：写下、发现、共鸣、交流" width="100%">
</p>

## 功能演示

<table>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/xkxasj/HUSTmomentfocus/releases/tag/demo-video-20261130"><img src="docs/assets/demo-map.gif" alt="从校园地图进入主图，浏览同学留下的片段" width="100%"></a><br>
      <sub><b>校园地图</b> · 走进一个地点，读到那里的片段</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/xkxasj/HUSTmomentfocus/releases/tag/demo-video-20261130"><img src="docs/assets/demo-caption.gif" alt="上传照片后生成三条可修改的文案" width="100%"></a><br>
      <sub><b>看图写文案</b> · 三条候选，选用后仍可修改</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/xkxasj/HUSTmomentfocus/releases/tag/demo-video-20261130"><img src="docs/assets/demo-reply.gif" alt="聊天时给出自然接住、继续话题、温柔克制三种回复建议" width="100%"></a><br>
      <sub><b>回复建议</b> · 三种意图，由你决定怎么说</sub>
    </td>
  </tr>
</table>

<p align="right"><a href="https://github.com/xkxasj/HUSTmomentfocus/releases/tag/demo-video-20261130">完整演示视频（4 分 24 秒）→</a></p>

## 特点

- **地点就是入口。** 28 个校园地点既用来发布，也用来发现。地图显示今天新增的片段数，排行按当日片段、共鸣和回声合计热度。
- **回应有深有浅。** 共鸣、30 字公开回声、私聊邀请各有入口，读到一条片段的人可以停在任何一步。
- **私聊要双方同意。** 邀请 24 小时内有效，接受后重新计时，再有完整的 24 小时可以交流。结束、屏蔽和举报一直都在。
- **AI 学你的说法，不替你说。** 系统从本人的历史文字中统计句长、标点和语气词，用来生成文案与回复候选。最终发什么由用户修改和确认，没有配置模型时使用本地模板。
- **隐私默认收紧。** 使用匿名昵称，位置共享默认关闭，只对有效会话的对方可见，超过 30 分钟失效。

## 系统设计

### 系统架构

Web 与 Android 共用一套 Vue 前端和 FastAPI 服务。邮件、地图与模型按需调用。

<p align="center"><img src="docs/assets/architecture.png" alt="系统架构：客户端、共用前端、业务服务、数据与外部服务" width="100%"></p>

### AI 辅助表达

图片文案与聊天回复使用同一份表达档案。模型输出经过解析和内容检查，不可用时回退到模板。用户确认的终稿会进入下一次档案计算，模型参数保持不变。

<p align="center"><img src="docs/assets/ai-pipeline.png" alt="AI 双路径：图片发布与对话回复共用表达档案" width="100%"></p>

<details>
<summary><b>更多设计图</b>：表达习惯建模、热度与会话期限、数据库、安全与降级</summary>
<br>

**表达习惯建模**：从历史片段、本人消息和编辑终稿生成个人表达档案。

<p align="center"><img src="docs/assets/style-profile.png" alt="从历史文字到个人表达档案" width="100%"></p>

**热度与会话期限**：地图如何聚合内容，对话如何获得授权。图中数字为计算示例。

<p align="center"><img src="docs/assets/core.png" alt="地点热度计算与会话有效期限" width="100%"></p>

**数据库**：17 张业务表中的 10 个核心实体。

<p align="center"><img src="docs/assets/database.png" alt="数据库核心实体与关系" width="100%"></p>

**安全与可靠性**：哪些请求要拦截，哪些功能可以降级。

<p align="center"><img src="docs/assets/safety.png" alt="准入、授权、写入检查与外部依赖降级" width="100%"></p>

</details>

## 快速开始

需要 Python 3.11+、Node.js 22.12+ 和 npm。以下命令在 Windows PowerShell 中运行。

### 1. 获取源码

```powershell
git clone https://github.com/xkxasj/HUSTmomentfocus.git
cd HUSTmomentfocus
```

### 2. 启动后端

```powershell
cd backend
$env:PYTHONUTF8 = "1"   # 避免中文 Windows 上 pip 按 GBK 读取依赖清单而报错
.\start-backend.ps1
```

脚本会创建虚拟环境、安装依赖并启动服务，首次运行时自动建库并写入校园地点。接口文档位于 `http://localhost:8000/docs`。

### 3. 启动前端

另开一个终端，在项目根目录运行：

```powershell
cd frontend
.\start-frontend.ps1
```

浏览器打开 `http://localhost:5173`。

注册需要邮箱验证码，请先按[开发与运行手册](docs/DEVELOPMENT.md#真实邮箱验证码)配置发件邮箱。

### 4. 接入模型（可选）

把密钥写入 `backend/smtp.local.env`（可由同目录的 `smtp.local.env.example` 复制得到，已被 Git 忽略），再重启后端。不设置时使用本地模板，其他功能不受影响。

| 用途 | 默认模型 | 环境变量 |
|---|---|---|
| 聊天回复建议 | DeepSeek | `DEEPSEEK_API_KEY` |
| 图片文案 | Qwen3-VL-8B-Instruct（SiliconFlow） | `SILICONFLOW_API_KEY` |

### 5. 部署上线

使用 Docker Compose 与 Caddy，在单域名下提供 HTTPS 服务。先按 [deploy/README.md](deploy/README.md) 填写 `.env.production`，再运行：

```bash
cd deploy
docker compose --env-file ../.env.production up -d --build
```

## 测试

```powershell
# 后端：先安装 requirements-dev.txt，再在 backend 目录运行
python -m unittest discover -s tests -v

# 前端：在 frontend 目录运行
npm ci
npm run typecheck
npm run build
```

GitHub Actions 与 GitLab CI 会在提交和合并请求时运行同样的检查。

## 项目结构

```text
frontend/    Vue 3 + TypeScript + Vite，android/ 为 Capacitor 工程
backend/     FastAPI + SQLAlchemy + SQLite，tests/ 为后端测试
deploy/      Docker Compose、Caddy、备份脚本与部署说明
docs/        使用、开发、运营文档与配图
```

## 文档

| 想做什么 | 看这里 |
|---|---|
| 了解每个功能怎么用 | [使用指南](docs/USER_GUIDE.md) |
| 配置邮箱、管理员、Android 打包，查看功能范围 | [开发与运行手册](docs/DEVELOPMENT.md) |
| 参与开发 | [贡献指南](CONTRIBUTING.md) |
| 部署、备份与恢复 | [部署说明](deploy/README.md) · [Oracle 免费机部署](deploy/ORACLE_FREE.md) |
| 运营与上线记录 | [运营说明](docs/OPERATIONS.md) · [上线验证](docs/LAUNCH_TODO.md) |
| 追溯改动与问题 | [更新日志](CHANGELOG.md) · [问题处理索引](docs/ISSUE_LOG.md) |

项目处于校园内测阶段。图片内容识别、系统推送等尚未实现，完整清单见[开发与运行手册](docs/DEVELOPMENT.md#尚未包含)。

## 致谢

某刻的实现得益于这些开源项目与服务：[Vue](https://github.com/vuejs/core)、[Vite](https://github.com/vitejs/vite)、[MapLibre GL JS](https://github.com/maplibre/maplibre-gl-js)、[Capacitor](https://github.com/ionic-team/capacitor)、[FastAPI](https://github.com/fastapi/fastapi)、[SQLAlchemy](https://github.com/sqlalchemy/sqlalchemy)、[Caddy](https://github.com/caddyserver/caddy)。地图数据来自 [OpenStreetMap](https://www.openstreetmap.org/copyright) 贡献者，底图由 [OpenFreeMap](https://openfreemap.org/) 提供。

## 许可证

项目原创代码采用 [MIT License](LICENSE)。第三方组件、地图数据与配图来源见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
