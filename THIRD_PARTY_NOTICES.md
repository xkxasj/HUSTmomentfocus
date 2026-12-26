# 第三方组件与资源

项目原创代码使用 [MIT License](LICENSE)。依赖包及外部资源保留各自的许可证、版权和署名。

## 软件组件

| 用途 | 组件 | 清单位置 |
| --- | --- | --- |
| 前端界面、路由、类型与构建 | Vue、Vue Router、TypeScript、Vite、Vue 插件 | `frontend/package.json`、`frontend/package-lock.json` |
| 校园地图渲染 | MapLibre GL JS | `frontend/package.json` |
| Android 容器与工具链 | Capacitor、Android SDK、Gradle | `frontend/package.json`、`frontend/android/` |
| HTTP API 与数据校验 | FastAPI、Pydantic、Uvicorn | `backend/requirements.txt` |
| 数据持久化 | SQLAlchemy、SQLite、可选 PostgreSQL 驱动 psycopg | `backend/requirements.txt` |
| 测试 | Python unittest、HTTPX | `backend/tests/`、`backend/requirements-dev.txt` |
| 服务部署 | Docker、Caddy、可选 Nginx | `deploy/` |

完整直接依赖见上述清单，前端传递依赖及版本见锁文件。分发依赖包时保留包内的许可证文件。

## 地图数据与底图

- OpenStreetMap 数据与署名说明：https://www.openstreetmap.org/copyright
- OpenFreeMap 底图服务：https://openfreemap.org/
- MapLibre GL JS：https://maplibre.org/maplibre-gl-js/docs/

地图页面保留 OpenStreetMap contributors 和 OpenFreeMap 来源署名。

## 外部 AI 服务

图片文案与回复建议通过可配置接口接入，服务地址、模型与密钥通过环境变量设置。
接口实现属于项目代码，模型与服务按照提供方的使用条款使用。

## 文档配图

- `docs/assets/` 中的架构图由项目团队绘制，线性图标来自 Phosphor Icons（MIT）。
- 技术标识来自 Devicon（MIT）、LobeHub Icons（MIT）与 Simple Icons（CC0），商标归各自权利人所有。
- 水彩插画由 AI 根据校园实景绘制；截图与动图来自演示账号，地图数据署名同上。

## 生成文件与用户内容

Android 工具链生成文件沿用原有声明；用户上传的图片和发布内容按应用协议与数据策略管理。
第三方依赖、地图资源、构建产物和工具链生成文件不计入项目原创有效代码统计。
