# 问题处理与验证索引

下表将问题、处理代码和回归验证对应起来，提交号均可在仓库历史中查看。

| 问题或需求 | 处理方式 | 提交与代码 | 验证入口 |
| --- | --- | --- | --- |
| MapLibre 无法解析相对资源地址 | 地图资源请求使用绝对地址 | `1718fd7`；`frontend/src/api.ts` | 启动前后端，进入地图并检查道路、地标与地点内容 |
| 内容通过间隔符、零宽字符等方式绕过匹配；跨句拼接导致误拦截 | 构造归一化匹配文本，按句切段后处理段内间隔符 | `ef93c9a`；`backend/app/moderation.py` | `test_moderation.py`、`test_moderation_api.py` |
| AI 候选包含不合适内容或隐私信息 | 检查候选，命中后丢弃并回退模板 | `ef93c9a`；`backend/app/main.py`、`moderation.py` | `test_prompt_safety.py`、`test_moderation_api.py` |
| 单账号密集发布和重复调用 | 按操作与时间窗口计数，在业务写入前拒绝超额操作 | `306de2d`、`e2b32d3`；`ratelimit.py`、`auth_security.py` | `test_ratelimit.py`、`test_auth_security.py` |
| 找回密码后旧会话仍需统一处理 | 邮箱验证码重置密码并撤销旧会话 | `5d0caf0`、`4f83de0`；`password_recovery.py` | 后端全量回归中的密码找回测试 |
| 用户需要管理自己的片段与回声 | 服务端检查归属，支持编辑和删除 | `f6982f7`、`49d661a`；`content_management.py` | 后端全量回归中的内容管理测试 |
| 发布后的互动与举报结果缺少回访入口 | 持久化通知，个人页展示本人举报状态与时间 | `4abc7e6`、`79a2c16`、`89eb872`；`social.py`、`InboxPanel.vue` | `test_social.py`；两账号验证通知归属、已读及分页 |
| 内测需要按受邀范围开放注册 | 发放验证码和注册提交均校验学号名单 | `cea90ab`、`4c3f105`；`registration.py` | `test_auth_security.py`；受邀与未受邀学号验证 |
| 升级与维护需要保存数据 | SQLite 在线备份、恢复检查、保留期清理与生产配置自检 | `e2b32d3`；`deploy/backup.py`、`backend/scripts/retention.py` | [部署说明](../deploy/README.md)、[上线验证记录](LAUNCH_TODO.md) |

## 复核方式

在后端目录运行 `python -m unittest discover -s tests -v`；前端运行
`npm run typecheck` 和 `npm run build`。涉及界面的修复同时按
[用户指南](USER_GUIDE.md)完成对应操作。

## 新问题的记录

在 GitLab Issue 中记录复现步骤和预期行为；修复后关联 Merge Request、测试与提交号。
对影响安装、数据或用户操作的修复，同步更新本表与 [更新日志](../CHANGELOG.md)。
