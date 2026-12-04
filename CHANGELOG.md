# Changelog

## 未发布

- v0.1.1：首个对齐四环的公开版本（内容与 0.1.0 完全一致，仅重发以让 npm gitHead 与 tag/Release 对齐）。

- v0.1.0：首个公开版本（已发，但 npm gitHead 指向发版前提交，四环不齐）。

  ### 新增

  - 设置页「SnowLuma 控制台」：一键**启动 / 停止 / 重启** SnowLuma QQ 机器人进程，无需再开终端跑 `launcher.bat`
  - 状态徽章实时显示 `已停止 / 启动中 / 运行中 / 停止中 / 残留进程 / 异常退出`，副行显示 WebUI 与 OneBot 就绪位、pid
  - 安装目录「自动识别」：候选来自运行中进程 > 插件同级目录 > 常见安装位置，每个候选标置信度（strong / medium / weak）
  - 「打开 WebUI」：在宿主右栏 Browser 标签打开日志里解析出的真实端口（WebUI 端口会随占用静默顺延，不写死）
  - 日志滚动环：2 秒轮询，可一键清空
  - 三段式停止：先杀 launcher 让 child 靠 IPC `disconnect` 优雅退出 → 等最多 15 秒 → 还活着才 `taskkill /T /F` 整树强杀
  - 孤儿对账：宿主被强杀后遗留的 SnowLuma 进程，下次开面板识别为「残留进程」，允许一键强制停止（判定同时过 pid 存活、启动时间吻合与命令行匹配）

  ### 说明

  - 平台：Windows。停止走 `taskkill`，进程查询走 `powershell.exe`，Node 探测走 `where.exe`
  - 零第三方依赖：只用 `node:*` 标准库 + 宿主机 React
  - QQ 登录由 SnowLuma 自身负责，本插件不接管
