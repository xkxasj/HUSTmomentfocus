# 某刻 · 校园情境社交

基于华中科技大学地图的校园 AI 社交软件。围绕熟悉的校园地点记录生活，
通过匿名片段、共鸣和回声发现同伴，再自主决定是否展开交流。

主仓库：[华科 GitLab](https://git.hust.edu.cn/whogenius/HUSTmomentfocus/-/tree/main)。

## 文档导航

| 内容 | 文档 |
| --- | --- |
| 浏览、发布、回应与个人记录 | [使用指南](docs/USER_GUIDE.md) |
| 参与开发与提交检查 | [贡献指南](CONTRIBUTING.md) |
| 功能与版本变化 | [更新日志](CHANGELOG.md) |
| 问题修复与验证入口 | [问题处理索引](docs/ISSUE_LOG.md) |
| 部署、备份与恢复 | [部署说明](deploy/README.md)、[Oracle 部署](deploy/ORACLE_FREE.md) |
| 运营、数据维护与上线记录 | [运营说明](docs/OPERATIONS.md)、[上线验证](docs/LAUNCH_TODO.md) |
| 使用授权与资源来源 | [MIT 许可证](LICENSE)、[第三方说明](THIRD_PARTY_NOTICES.md) |

获取源码：

```powershell
git clone https://git.hust.edu.cn/whogenius/HUSTmomentfocus.git
cd HUSTmomentfocus
```

## 技术结构

- `frontend/`：Vue 3 + TypeScript + Vite
- `backend/`：FastAPI + SQLAlchemy + SQLite
- `backend/app/mouke.db`：首次启动自动创建并初始化校园地点

## 上线部署

单域名 HTTPS（Caddy/Nginx + Docker Compose）的部署步骤、备份恢复与排障见
[deploy/README.md](deploy/README.md)。没有服务器时，可按
[deploy/ORACLE_FREE.md](deploy/ORACLE_FREE.md) 用 Oracle Cloud 永久免费机 +
DuckDNS 子域名部署，现有 compose 不用改。举报值班、数据保留期与 ICP 清单见
[docs/OPERATIONS.md](docs/OPERATIONS.md)；上线改造项与压测结果见
[docs/LAUNCH_TODO.md](docs/LAUNCH_TODO.md)。

## 本地运行

### 后端

```powershell
cd backend
.\start-backend.ps1
```

如果手机无法访问后端，请以管理员身份打开 PowerShell，并运行以下脚本。它只允许本地子网访问 TCP 8000：

```powershell
cd backend
.\allow-mobile-firewall.ps1
```

脚本会依次寻找系统 Python、`py` 启动器和 Codex 内置 Python，自动创建虚拟环境、安装依赖并启动服务。

如果希望手动运行，PowerShell 中应使用：

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload --port 8000
```

如果 `python` 和 `py` 都不存在，需要先安装 Python 3.11 或更高版本，并勾选 **Add Python to PATH**。激活脚本前面的 `.\` 不能省略。

### 前端

```powershell
cd frontend
.\start-frontend.ps1
```

浏览器打开 `http://localhost:5173`。接口文档位于 `http://localhost:8000/docs`。

## Android 测试版

当前 Android APK 通过局域网访问电脑上的 FastAPI。手机与电脑需连接同一 Wi-Fi，电脑地址为 `192.168.43.162`。

```powershell
cd backend
.\start-backend.ps1
```

重新打包 APK：

```powershell
cd frontend
npm.cmd run apk:debug
```

生成文件位于 `frontend/android/app/build/outputs/apk/debug/app-debug.apk`。如电脑局域网 IP 变化，需更新 `frontend/.env.mobile` 后重新打包。

## 真实邮箱验证码

默认不显示开发验证码；没有发件服务时，注册页会明确提示暂时不能发送。正式启用步骤：

1. 将 `backend/smtp.local.env.example` 复制为 `backend/smtp.local.env`。
2. 使用专门的服务邮箱填写用户名和邮箱密码/应用密码，不要使用个人主账号，也不要把密码发到聊天或提交到版本库。
3. 保持 `MOUKE_DEV_EMAIL_CODES=0`，重新运行 `backend/start-backend.ps1`。

华科邮箱可使用 `mail.hust.edu.cn`、SSL 端口 `465`；实际部署更建议申请项目专用发件账号并设置发送频率限制。

登录页可使用“忘记密码”向绑定邮箱发送验证码。验证码有效期 10 分钟，最多尝试 5 次。重置后原登录会话全部失效。

## 管理员后台

管理员与普通用户使用同一套应用，服务端按账号角色隔离权限。后台入口为 `/#/admin`，普通账号无法读取管理接口。

首次设置或重置管理员账号：

```powershell
cd backend
.\setup-admin.ps1
```

脚本会把账号和密码写入被 Git 忽略的 `backend/smtp.local.env`，不会把密码提交到仓库。设置后重启后端，再从普通登录页面使用管理员账号登录；个人页面会显示“进入管理后台”。生产部署时应将 `MOUKE_ADMIN_STUDENT_ID`、`MOUKE_ADMIN_EMAIL`、`MOUKE_ADMIN_PASSWORD` 配置为云平台的私密环境变量。

## 当前范围

- 校园邮箱验证码注册、匿名昵称、登录和服务端注销会话。
- 校园动态首页（每页 20 条、加载更多）、28 个固定地点和真实校园地图；地点墙独立加载完整地点内容。
- 文字和单张图片发布；公开文字在服务端检查常见手机号、邮箱、身份证格式和隐私关键词。
- 每个账号对一条片段保留一份共鸣，可切换种类、取消；30 字公开回声及匿名回声列表。
- 个人发布记录、送出共鸣、公开回声和收到共鸣统计；今日统计按服务器当地自然日计算。
- 从公开片段发起邀请；邀请 24 小时内有效，接收方接受后可聊 24 小时。拒绝、主动结束、到期后保留记录，禁止继续发送。旧版会话保留历史，但升级后需要接收方重新接受邀请。
- 会话未读数和逐消息已读游标；前台会话列表每 5 秒刷新，聊天页每 3 秒拉取消息。只有正在查看的聊天页且窗口可见时才标记已读；当前没有系统推送通知。
- 屏蔽用户后双向禁止私聊及共鸣/回声互动，并结束双方已有会话；个人页可解除屏蔽，已结束的会话不会自动重开。同一片段结束后不能反复重新邀请。
- 位置共享默认关闭，只有双方接受且仍有效的会话可见；位置超过 30 分钟失效。
- 动态、公开回声、会话举报；管理员查看举报证据、隐藏内容或结束会话、填写处理说明和结案。会话举报会明确提示将最近 20 条消息提交给管理员，后台没有任意读取私人会话的接口。
- 运营埋点、管理员统计、用户停用、内容隐藏与操作审计。
- 图片文案与回复建议可接外部 AI；没有配置服务时退化为模板。
- 公开内容经过本地词表把关（`backend/app/moderation.py`）：动态正文、心情、公开回声命中即拒绝发布，AI 生成的文案与回复命中即整批丢弃并退化为模板。**不在把关范围内**：私聊消息、举报理由、管理端处理说明、以及图片内容本身（`upload_image` 只校验魔数）。词表是少量无争议的种子词，正式上线前必须从合规渠道获取并人工审校；隐私规则和图片格式校验不等于完整自动内容审核。
- 发布侧频控（`backend/app/ratelimit.py`）：动态 10 条 / 10 分钟、回声 20 条 / 10 分钟、AI 建议反馈 120 条 / 10 分钟，超出返回 429 且不写库。按账号计数、只用现有表，不改表结构、不需要 Redis；要调就改文件顶部那三个配额常量。**已知取舍**：`/api/ai/suggestion-feedback` 是前端即发即忘调用的（`void api.xxx()`），触发 429 时用户看不到提示，只会静默丢一次训练语料——所以这一档限额明显更宽。

## 受邀内测与站内消息

- 在后端环境设置 `MOUKE_ALLOWED_STUDENT_IDS`（英文逗号分隔的学号）并重启，即可限制验证码发送和新账号注册。留空时允许符合条件的华科邮箱注册。名单变化不会停用已有账号。
- “我的”页面提供互动通知和举报记录，支持分页、逐条已读及手动刷新。举报人可查看状态和处理时间。历史互动不会补发通知。

## 验证与升级

```powershell
cd backend
.\.venv-runtime\Scripts\python.exe -m pip install -r requirements-dev.txt
.\.venv-runtime\Scripts\python.exe -m unittest discover -s tests -v
cd ../frontend
npm.cmd ci
npm.cmd run typecheck
npm.cmd run build
```

首次运行按前面的步骤创建虚拟环境。GitLab CI 和 GitHub Actions 均配置后端测试、
前端类型检查和生产构建。GitLab 构建任务保留 `frontend/dist/` 作为可下载产物。
在 GitLab 项目设置中启用可用的 Runner 后，提交与合并请求会触发检查。

测试分两层，改内容把关时先跑快的那个：`tests/test_moderation.py` 是纯函数测试，毫秒级、不碰数据库；其余文件走 `TestClient`，约 10 秒。加词表规则的做法见 `backend/app/moderation.py` 顶部的「加词的纪律」。

改频控时看 `tests/test_ratelimit.py`：`QuotaConstantTest` 锁住三个限额常量的量级（手滑改成 `limit=1` 会红），其余用 `dataclasses.replace` 把限额临时改小来测机制，所以调整限额数字**不需要**改测试。

启动时会自动补充旧数据库的互动归属、回声隐藏、邀请状态和已读字段，并建立举报和屏蔽表；升级前请备份 `backend/app/mouke.db` 及 `uploads/`。历史共鸣和回声没有用户归属，继续保留但不计入任何人的“送出”统计。迁移可重复运行，不会删除历史消息。

## 内容自助管理

“我的”页面支持编辑自己片段的文字或删除片段，展开互动后可编辑或删除自己的回声。删除会从公开列表移除内容，保留已有聊天和管理员收到的举报证据。上传的图片文件暂不自动清理。

## 尚未包含

语音录制与转写、年度回顾、毕业声音地图、系统推送、图片内容识别、外接自动审核服务与人工复核队列、分布式限流（Redis 计数器 / 设备指纹 / 账号画像）、审核中状态机与分级处置、正式云部署和发布签名。当前适合局域网功能验证，图片仍保存在本地目录。
