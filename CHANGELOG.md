# 更新记录

## 0.5.28 (2026-12-29)

- 升级共享更新组件至 0.2.14。在支持按包名筛选的 DSH 上，周期检查只读取受管插件，减少空闲时的主线程停顿。见 [dsh-suite#3](https://github.com/STARDUSTLC666/dsh-suite/issues/3)。
- Limit periodic update scans to managed bundles on hosts that support filtering by name.

## 0.5.27 (2026-12-27)

- 修复 DSH 0.3.0-rc.3 启动时更新组件读取未注入的 root 导致的崩溃。服务端和网页端均兼容 Cordis 4.1 和 4.2。
- Update the host and browser hooks to @stardustlc/dsh-updates 0.2.13 to avoid reading an undeclared root service on Cordis 4.2.

## 0.5.26 (2026-12-12)

- 关闭本插件的自动检查时，同时取消排队与进行中的后台检查，忽略迟到结果。手动检查和其他插件不受影响；重启时保留完整的插件更新缓存并跳过损坏记录。
- Cancel queued and in-flight background checks per plugin without interrupting manual checks or other plugins. Keep the complete update cache across restarts and skip malformed records.

## 0.5.25 (2026-11-28)

- 更新详情页现在会保留较新检查的结果，慢轮询返回时不再把版本或任务状态退回旧值。
- Keep newer update-check results and job status when an older background request finishes later.

## 0.5.24 (2026-11-25)

- 检测宿主截断的 stdout/stderr，显式拒绝不完整的 Docker 命令结果；`docker ps` 与 `docker images` 的 JSON 行损坏时报告行号，不再静默遗漏容器或镜像。
- Reject Docker command results when the host reports truncated stdout/stderr; report malformed `docker ps` / `docker images` JSON lines instead of silently omitting containers or images.

## 0.5.23 (2026-11-23)

- 将 `tools/pre-execute` 审批监听器纳入插件卸载清理（`disposers`），确保 `dispose` 与 `ctx.effect` 释放不残留，并补充对应单元测试。
- 修正中英文 `README` 对只读巡检字段（移除未实现的环境变量宣称）与审批范围（仅 `exec` 及 `stop`/`restart`/`rm` 需确认，`start` 直接放行）的表述；补充 `graceMs` 配置示例、更新 `docs/USAGE.en.md` 测试计数，并修正 `docs/REFERENCE.{zh,en}.md` 语言切换链接与更新说明。
- Track the `tools/pre-execute` approval listener disposer in `disposers` for clean `dispose`/`ctx.effect` teardown (with regression tests); align README claims with actual read-only inspect fields and `stop`/`restart`/`rm` approval scope; document `graceMs` and refresh `docs/USAGE.en.md` and `docs/REFERENCE.{zh,en}.md`.

## 0.5.22 (2026-11-20)

- 升级共享更新组件至 0.2.10，移除跨插件右下角浮动提醒，保留工作台及插件详情页更新控制。

- 正确解析 Docker inspect 的 NetworkSettings.Ports 对象，展示 IPv4/IPv6 和多条端口映射，并兼容原有数组输入。

## 0.5.21 (2026-11-20)

- 修复 `docker_logs` 丢弃容器 stderr 日志、误报日志为空的问题；保留 stdout 与 stderr，并补充双流回归覆盖。
- Preserve container stderr in `docker_logs` alongside stdout so application errors are no longer silently omitted or reported as empty logs.
- 同步共享更新组件 0.2.9，修复取消窗口和失败响应清理，并确保运行中旧协调器在空闲后接管修复。

## 0.5.20 (2026-11-20)

- 升级共享更新组件至 `@stardustlc/dsh-updates@0.2.7`：对话页「有新版本」提醒浮卡支持无交互 15 秒自动收起（悬停、聚焦、查看记录或确认弹窗时自动暂停，安装成功提示 6 秒收起，安装中/失败/需要重启仍保持常驻不隐藏）。
- Upgrade `@stardustlc/dsh-updates` to `0.2.7`: auto-dismiss idle update reminder cards after 15s and silent complete cards after 6s while pausing on hover/focus/notes/dialogs and keeping active, failed, or restart-required cards pinned.

## 0.5.19 (2026-11-20)

- 升级共享更新组件至 `@stardustlc/dsh-updates@0.2.6`：端到端验收修复浮卡与日历按钮重叠、详情页/工作台挂载时瞬时让位及 `package-moved` / 包管理器报错诊断文案，继续保持过期检查自动刷新与 `bundle-in-use` 指导。
- Upgrade `@stardustlc/dsh-updates` to `0.2.6`: E2E-verified fixes for floating Calendar FAB clearance, immediate reminder yield on native detail/workbench mount, and clearer `package-moved` / package-manager error messages, alongside auto-refresh and `bundle-in-use` guidance.

## 0.5.18 (2026-11-18)

- 升级共享更新组件至 `@stardustlc/dsh-updates@0.2.5`：独立安装插件详情页底栏去重（保留组合包组件委派与对话页热更新卡片），补齐 `bundle-in-use` 组合包占用提示说明，并在检查结果过期或远端版本变更时自动刷新元数据，彻底消除 `check-first` 卡顿。
- Upgrade `@stardustlc/dsh-updates` to `0.2.5`: deduplicate standalone native plugin detail footers while keeping Suite delegation and in-chat reminder cards, surface clear `bundle-in-use` guidance, and automatically refresh expired update checks without `check-first` stalls.

## 0.5.17 (2026-11-18)

- 升级共享更新组件至 `@stardustlc/dsh-updates@0.2.4`：对话页新增一键热更新提醒卡片，自动检查周期缩短至 6 小时，手动热更新后可顺手开启包含兼容功能小版本的空闲自动更新。
- Upgrade `@stardustlc/dsh-updates` to `0.2.4`: add an actionable in-chat hot-update reminder card, 6-hour background update checks, compatible minor+patch idle auto-updates, and a post-update opt-in prompt.

## 0.5.16 (2026-11-18)

- 同步 `@stardustlc/dsh-updates` 0.2.3：侧边栏工作台平时默认隐藏底部更新栏（零高度占用），仅在检测到兼容新版本或执行更新时浮现单行精简提示条；完整更新设置与检查入口统一保留在 DSH「插件」详情页底部。
- Sync `@stardustlc/dsh-updates` 0.2.3: keep the sidebar workbench update footer hidden by default when up-to-date, surfacing a single-line compact strip only for actionable updates or active jobs while retaining full controls in native Plugin Details.

## 0.5.15 (2026-11-18)

- 优化中英文使用流程：围绕「只读巡检拉日志 → 结合代码定位根因 → 宿主审批后重启验证」整理三步排障闭环与可直接复制的自然语言示例。
- Refine bilingual usage workflows around safe read-first container diagnosis, log root-cause analysis, and approval-gated lifecycle actions with copy-ready prompts.

## 0.5.14 (2026-11-18)

- 更新区底部新增克制、无打扰的 GitHub 点赞与问题反馈快捷链接，并完善中英文检索关键词。
- Add subtle, non-intrusive GitHub Star and issue feedback links in the update footer, and expand search keywords.

## 0.5.13 (2026-11-18)

- 同步 `@stardustlc/dsh-updates` 0.2.1：恢复 Suite 整包统一更新（移除独立拆包迁移），保留整包与独立插件的原地热更新与失败自动回滚。
- Sync `@stardustlc/dsh-updates` 0.2.1: restore unified Suite bundle updates (removing standalone conversion) while retaining in-place hot reload and automatic rollback.

## 0.5.12 (2026-11-18)

- 深度适配 DSH 0.2.2：补齐 manifestVersion 1 与双语元数据；改用 Cordis 4 `ctx.effect` 管理清理，兼容 `effectivePolicy` 审批策略、跳过非 Docker 工具预检并支持自定义工作目录与只读并发安全。
- Deeply adapt to DSH 0.2.2: add manifestVersion 1 and bilingual locale metadata; migrate cleanup to Cordis 4 `ctx.effect`, honor `effectivePolicy` in approval checks, fast-path non-Docker tool hooks, and mark read-only tools concurrency-safe.

## 0.5.11 (2026-11-17)

- 在原生插件详情页单独检查和安装兼容版本。自动安装默认关闭，可为该插件开启空闲时的稳定补丁更新。
- Check and install compatible versions separately from the native plugin details. Automatic installation is off by default. Enable it for this plugin to apply stable patches while idle.

## 0.5.10 (2026-11-14)

- 适配 DSH 0.2.2-rc.3：最低 Harness 版本声明提升至 0.2.2-rc.3，运行时代码未变。
- Support DSH 0.2.2-rc.3: raise the minimum Harness declaration to 0.2.2-rc.3; runtime code is unchanged.

## 0.5.9 (2026-11-04)

- 同步共享界面：嵌入设置时继承宿主底色，输入框跟随主题，空状态保持可读宽度；新版 DSH 可显示插件设置图标。
- Align embedded surfaces, themed inputs, readable empty states and optional native settings icons.


## 0.5.8 (2026-11-03)

- 按 daemon、权限、CLI、无容器、端口冲突、超时区分失败并给下一步；空容器与空日志补指引。
- Failures distinguish daemon, permission, CLI, missing container, port conflict and timeout with next steps; empty containers and logs are explained.

## 0.5.7 (2026-10-30)

- 重整中英文首页：用途、三步流程图、安装入口与操作示例；详细配置与边界集中到完整说明。
- 保留下载统计、独立更新选择、问题反馈和贡献入口；原封面与运行功能保留。
- Refresh bilingual landing pages, workflow artwork, quick starts and reference navigation.


## 0.5.6 (2026-10-30)

- 原生插件列表与详情新增专门生成的鲸鱼娘图标：大头像、独立功能符号、透明留白，适合 30 / 36 px 显示；原封面保留。
- Add purpose-made whale-girl artwork with a distinct function emblem, transparent padding and small-size readability; preserve the original cover.


[返回简介](README.md) · [使用说明](docs/USAGE.md) · [验证记录](docs/VALIDATION.md)

## 0.5.5 (2026-10-29)

- 补齐中英文使用流程：准备、入口、具体操作与结果核对；新增累计 npm 下载徽章并保留月统计。
- Add practical getting-started workflows and lifetime npm download badges alongside monthly counts.

## 0.5.4 (2026-10-29)

- 同步仓库与 npm 的简明介绍、中英文 README 和反馈入口；本次为文档与包元数据更新。
- Sync npm descriptions and both README guides with the repository, including issue and pull-request links.

## 0.5.3 (2026-10-27)

- 修复分批更新时的新旧更新控件混用：保留原页面、草稿与安装保护，空闲后接管旧控制器，兼容旧入口。

## 0.5.2 (2026-10-27)

- 更新控件移至原有工作台或原生插件详情页底部；更新记录与选项原地展开，移除独立更新菜单与页面。
- 保留原页面操作与草稿，自动安装默认关闭；安装前确认，遇到未保存修改或运行任务时暂停。

## 0.5.1 (2026-10-27)

- Keep this component's own update entry visible when installed transitively through Suite. Confirm whole-Suite update scope before opening its controls.
- Keep automatic installation off by default and preserve independent installation behavior.

## 0.5.0 (2026-10-26)

- Add this plugin’s own update controls and independent preferences. Automatic installation stays off until explicitly enabled.
- Confirm manual installs, preserve local sources and disabled state, pause for tasks or unsaved changes, and use native DSH recovery without forced restarts.
- Require the public DSH 0.2.1-rc.3 update APIs; Suite components remain managed through Suite.

## 0.4.3（2026-10-26）

- 确认门读取宿主当前会话的真实审批策略；never 模式不再被误报为用户拒绝，自检明确显示无法询问的原因与解决选项。默认确认保护保持启用。
- Windows 回归 41 项通过、0 项跳过；宿主与未验收范围见[本次记录](docs/validation-0.4.3.md)。

## 0.4.2（2026-10-17）

- 补 `publishConfig.access: "public"`：与其余 scoped 包保持一致，避免发布时因默认 restricted 访问级别失败（不影响运行时行为）。
## 0.4.1 (2026-10-05)

- 修复旧版 DSH 生成 PTC SDK 时不支持的数组约束；仍在执行前严格限制 argv 的 128 项与总长度，保留精确参数和审批。

## 0.4.0 (2026-10-05)

- docker_exec 增加 argv 精确参数数组，修复空参数、相邻引号与转义；拒绝未闭合命令，并在启动前处理取消。argv 同样显示完整审批内容。

## 0.3.4 (2026-09-28)

- 更新官方 Harness 0.2.0-rc.1 的兼容声明和共同加载验证；运行时代码未变。验证范围见[验证记录](docs/VALIDATION.md)。

## 更早的改动

完整历史可查阅 [GitHub 提交记录](https://github.com/STARDUSTLC666/dsh-docker/commits/master)。
