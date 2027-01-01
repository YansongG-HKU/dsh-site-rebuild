# 变更日志（Changelog）

本项目遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [0.2.9] — 2027-01-01

- 对齐 DeepSeek Harness 0.4.0-rc.2（Desktop）：`engines.dsh` 由 `^0.3.0-rc.2` 升到 `^0.4.0-rc.2`，package.json 与运行时版本常量同步到 0.2.9；0.4.0-rc.2 桌面运行时该插件行 active（rows>0、fiberPhase=active），本地回归 57/57 通过。
- 版本常量与客户端产物同步重建（client.js 92786 字节）；本插件未使用 0.4.0 移除的旧会话搜索接口。
- 同步远端许可证变更：LICENSE、README 与 package.json 的 license 更新为 MITNC-1.0（`SEE LICENSE IN LICENSE`）。

## [0.2.8] — 2026-12-15

- 对齐 DeepSeek Harness 0.3.0-rc.2（Desktop）：`engines.dsh` 由 `^0.3.0-rc.1` 升到 `^0.3.0-rc.2`，版本常量与客户端产物同步到 0.2.8；0.3.0-rc.1 → 0.3.0-rc.2 的唯一升级项是自动电脑操作从可选组合包移入内置插件设置（cua-bundle-retired），本插件未使用该组合包或相关配置，其余公开扩展点无变化；0.3.0-rc.2 桌面运行时该插件行 active，本地回归 57/57 通过。

## [0.2.7] — 2026-12-13

- 对齐 DeepSeek Harness 0.3.0-rc.1（Desktop，React 19 Client）：`engines.dsh` 收紧为 `^0.3.0-rc.1`，运行时常量与 README 兼容性说明同步到本版；Host/Client 公开扩展点在 0.2.2-rc.5 → 0.3.0-rc.1 之间没有本插件依赖的破坏性变化，本地回归 57/57 通过。

## [0.2.6] — 2026-12-02

- 新增 `.github/workflows/release-gate.yml` 与 `scripts/verify-release.mjs`：tag 推送时校验 package.json / 运行时常量 / CHANGELOG 三处版本一致。
- 新增 `npm run verify:release` 本地入口；无行为变更。
## [0.2.5] — 2026-12-02

- 面板文件路由与预览共用同一张 MIME 表：`lib/preview.js` 导出 `MIME_TYPES` 与 `mimeFor`，`lib/panel.js` 删掉重复的 `BINARY_TYPES`，并补 `.bmp` 类型；未知扩展名仍回落到 `application/octet-stream`。
- 面板版本号同步为 `0.2.5`；工作流与工具契约不变，57/57 单元测试、1/1 集成测试通过。
## [0.2.4] — 2026-11-19

- 对齐 DeepSeek Harness 0.2.2-rc.5：`engines.dsh` 提升至 `>=0.2.2-rc.5`，面板版本号同步为 `0.2.4`；Host 版本上报与工作流/工具契约不变，56/56 测试通过。

## [0.2.3] — 2026-11-15

- 对齐 DeepSeek Harness 0.2.2-rc.3：`engines.dsh` 提升至 `>=0.2.2-rc.3`，面板版本号同步为 `0.2.3`；工作流与工具契约不变，56/56 测试通过。

## [0.2.2] — 2026-11-12

- 删除项目与同项目研究、校验互斥，覆盖任务取消后的清理阶段。删除失败后可重试。[Issue #3](https://github.com/YansongG-HKU/dsh-site-rebuild/issues/3)

## [0.2.1] — 2026-11-10

- 取消、超时和卸载会向后台任务发出中止信号。取消和超时状态保留到后台退出，同一项目在清理完成前保持忙碌。见 [#1](https://github.com/YansongG-HKU/dsh-site-rebuild/issues/1)。

## [0.2.0] — 2026-11-07

更名与首次公开发布：造物 / `dsh-craft-anything` → 网站复刻 / `dsh-site-rebuild`。

### 更名

- 插件包名、cordis 插件行 `id`/`name`、client 模块 id、locale 命名空间 → `dsh-site-rebuild`。
- 面板路由前缀 `/dsh-craft-anything` → `/dsh-site-rebuild`；请求头 `x-dsh-craft-anything` → `x-dsh-site-rebuild`；语言缓存键同步。
- 中文名「造物」→「网站复刻」，英文名「Craft Anything」→「Site Rebuild」：locale `zh/en`、面板标题与侧边栏标签、系统提示词段、tool 描述、图标 `aria-label` 同步。
- 数据目录默认值 `%DSH_HOME%/craft-anything` → `%DSH_HOME%/site-rebuild`（可用 `dataDir` 覆盖）。
- 浏览器环境变量 `CRAFT_ANYTHING_BROWSER` → `SITE_REBUILD_BROWSER`；临时目录前缀、日志前缀、effect 标签同步。
- README / docs 重写：去掉本机绝对路径，补充公开仓库信息与安装方式；新增本文件、`LICENSE`（MIT）与 `.gitignore`。

### 保持稳定（未改名）

- 工具名 `craft_study` / `craft_brief` / `craft_check` / `craft_projects` / `craft_evidence` / `craft_serve`。
- 项目记录文件名 `craft.json` 与项目 id 前缀 `craft-`（schemaVersion=1 未变）。
- 功能、评分模型、限额、面板交互均未变。

### 发布

- 仓库：<https://github.com/YansongG-HKU/dsh-site-rebuild>（public，首次发布）。
- 校验：`node --test test/unit/*.test.mjs` 51/51 通过；`node --check index.js`；`node scripts/build-client.mjs --check`；集成测试见 docs/VERIFICATION.md。

## [0.1.0] — 2026-11-06

- 首个内部版本：研究 → 简报 → 建造 → 校验 → 可用 工作流；六个智能体工具 + 侧边栏面板；纯 Node CDP / PNG / 像素差 / SSIM / 设计令牌实现。
