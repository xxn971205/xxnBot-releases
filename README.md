# xxnBot（macOS Apple Silicon）

xxnBot 是一款运行在 macOS（Apple Silicon `arm64`）上的本地 AI 聊天与多 Bot 协作桌面应用。所有聊天记录、三层 Markdown 记忆、工作区文件与配置文件均保存在本机，模型请求直连你配置的 API 网关，密钥仅存放在 macOS 登录钥匙串，无云端账号依赖。

## 核心能力与特性亮点

- **单聊与多 Bot 群聊协作**：内置主力助手并支持创建自定义长期专家 Bot。群聊支持 `@成员` 精准分工、跨会话委托协作、任务子群自动收拢与单成员局部止损。工作过程折叠展示，支持随时插话改向而不阻塞对话。
- **三层可编辑 Markdown 记忆与纯本地中文检索**：按全局个人（`user/`）、单 Bot 角色（`bot/`）与群聊共识（`group/`）分层保存为纯文本 Markdown 文件。无论助手改写还是人工编辑、清空或恢复，覆盖非空记忆前都会自动留存快照。内置本地 SQLite FTS5 中文全文搜索（快捷键 `⌘K`），跨 `/new` 新会话精确跳转高亮。
- **多格式成果直读与强隔离预览**：右侧预览抽屉原生打开 Markdown、代码、图片（含高倍缩放平移灯箱）、离线 PDF、多表工作簿/CSV 以及五维强隔离 HTML 与图表页面，无需频繁切换外部软件。
- **两轴正交权限与 macOS Seatbelt 沙箱**：将「执行范围（`workspace` 沙箱隔离 / `full` 本机全权）」与「确认方式（`询问` / `自动`）」拆分控制。`workspace` 档在系统层拒读 `~/.ssh`、`~/.aws`、`~/.gnupg`、`.netrc` 等敏感目录；`full` 档放开本机 CLI 调用，同时自动剥离应用自身模型 API Key 环境变量。
- **4 种主流协议直连与钥匙串零明文存储**：原生支持 `OpenAI Responses`、`OpenAI Chat Completions`、`Anthropic Messages` 与 `Google Gemini`（原生）四类接口，提供多模型目录管理、按模型费用分账与未配价模型标注。所有密钥经独立安全窗口写入 macOS 登录钥匙串（`com.xxnbot.v2.credential`），不落 SQLite 或日志。
- **通用 Skill、标准 MCP 与联网搜索**：支持挂载本机 Skill 目录并在输入框用 `/` 菜单直插，内置标准 MCP 服务管理与含密配置拦截导入，按需配置联网搜索。
- **应用锁与写冻结一致性备份**：独立系统认证进程支持 Touch ID 与 macOS 登录密码锁定，锁屏不中断后台任务且系统通知不泄露聊天正文。支持导出 `.xxnbot-backup` 一致性备份、崩溃自愈恢复与跨机零信任恢复。
- **消息反馈、脱敏诊断与一键提报**：支持对单条助手回复点赞/点踩与备注回顾，导出 `0600` 强制脱敏诊断包（自动剥离密钥、工具原始输出、私网地址与本机路径），内置一键飞书反馈提报入口。

---

> **致本机 AI Agent：一键自动安装 / 覆盖升级指令**
>
> 直接将下方整段指令发给你本机的任意 AI Agent（如 Claude Code、Codex、Cursor 等），Agent 将严格按确定性步骤下载安装包、校验 SHA-256、安装或覆盖 `/Applications/xxnBot.app`、清除 macOS 隔离属性并清理临时文件：
>
> ```text
> 请帮我安装（或覆盖升级）xxnBot v2.0.0（macOS arm64），严格执行以下确定性步骤并在每步核对退出码：
> 1. 确认当前设备为 macOS arm64（uname -sm 应为 Darwin arm64），若不是则停止并告知我。
> 2. 创建临时目录 TMP_DIR=$(mktemp -d /tmp/xxnbot-install.XXXXXX)，从官方发布页下载：
>    - https://github.com/xxn971205/xxnBot-releases/releases/download/v2.0.0/xxnBot-2.0.0-arm64.dmg
>    - https://github.com/xxn971205/xxnBot-releases/releases/download/v2.0.0/SHA256SUMS.txt
> 3. 在 $TMP_DIR 内执行 `shasum -a 256 -c SHA256SUMS.txt`，并确认校验值严格等于 `d9587e8cd7de7c647e2952b123bb0d4370b85a49f5d44c90aae48dca501af056`；若校验失败立刻停止并删除 $TMP_DIR。
> 4. 若 xxnBot 正在运行，先温和退出（`osascript -e 'quit app "xxnBot"'` 并等待退出）。
> 5. 只读挂载 DMG：`MOUNT_OUT=$(hdiutil attach -readonly -nobrowse -noidme "$TMP_DIR/xxnBot-2.0.0-arm64.dmg")`，提取挂载点，将 `xxnBot.app` 完整覆盖复制到 `/Applications/xxnBot.app`（先移除旧 `/Applications/xxnBot.app` 再 `ditto` 复制）。
> 6. 执行 `xattr -cr /Applications/xxnBot.app` 清除 macOS 下载隔离属性（避免 Gatekeeper 误报「已损坏」）。
> 7. 卸载 DMG（`hdiutil detach`）并删除 `$TMP_DIR`（严禁在 `/tmp` 残留临时文件），验证 `hdiutil info` 无残留挂载。
> 8. 执行 `open -a /Applications/xxnBot.app` 启动应用并汇报版本号与校验结果。
> ```

---

## 当前版本

- **版本号**：`2.0.0`（发布日期：`2026-12-15`）
- **支持平台**：macOS 13+（Apple Silicon `arm64`）
- **安装包**：`xxnBot-2.0.0-arm64.dmg`
- **SHA-256**：`d9587e8cd7de7c647e2952b123bb0d4370b85a49f5d44c90aae48dca501af056`

---

## 手动下载、校验与安装

1. 从 [Releases 页面](https://github.com/xxn971205/xxnBot-releases/releases/tag/v2.0.0) 下载 `xxnBot-2.0.0-arm64.dmg` 与 `SHA256SUMS.txt`。
2. 在终端核对文件完整性：
   ```bash
   shasum -a 256 -c SHA256SUMS.txt
   ```
   确认输出 `xxnBot-2.0.0-arm64.dmg: OK` 且摘要为 `d9587e8cd7de7c647e2952b123bb0d4370b85a49f5d44c90aae48dca501af056`。
3. 双击打开 `xxnBot-2.0.0-arm64.dmg`，将 `xxnBot.app` 拖入 `/Applications`（升级时选择「替换」即可，本地聊天记录、记忆与配置位于 `~/Library/Application Support/xxnBot-v2`，不受覆盖影响）。
4. 首次安装或覆盖升级后，在终端执行脱困命令清除 macOS 隔离属性：
   ```bash
   xattr -cr /Applications/xxnBot.app
   ```
5. 打开 `/Applications/xxnBot.app` 即可使用。

---

## 首次引导初始化

全新安装首次启动时，应用会进入 4 步初始化引导（`欢迎 → 应用锁 → 连上模型 → 完成`）；已有历史数据的老用户升级后会自动跳过引导直接进入主界面。

1. **欢迎**：选择浅色/深色/跟随系统主题；可直接点「开始」，或点「从备份恢复」导入已有 `.xxnbot-backup` 备份。
2. **应用锁（可选）**：按需开启 Touch ID / macOS 登录密码锁定；锁定界面不影响后台任务继续运行，系统通知不暴露聊天正文。
3. **连上模型**（与「设置 → 模型」完全统一）：
   - 从现役 4 种协议中选择一种：`OpenAI Responses`、`OpenAI Chat Completions`、`Anthropic Messages`、`Google Gemini (原生)`（选定协议后会自动带出默认接口地址，也可手动修改为兼容网关地址）；
   - 填写连接名称，点击「设置 API Key」在独立安全窗口中录入密钥（直接写入 macOS 登录钥匙串，不落明文数据库或日志）；
   - 点击「测试连接」并拉取模型列表勾选所需模型（若网关未提供目录接口，可手动输入 Model ID）；也可先点「稍后配置」跳过。
4. **完成**：确认配置摘要，点击「开始聊天」。

## 快速上手指引

- **开始单聊与切换模型**：选中侧栏主力助手即可对话；点击输入框下方的模型胶囊可随时切换当前会话模型与思考强度。
- **组建多 Bot 群聊**：点击标题栏 `+` 创建长期专家 Bot 或发起群聊；群聊中输入 `@` 可点名成员协作，点击顶栏并发状态胶囊可查看各成员进度或单独停止某位成员。
- **绑定工作区与管理权限**：在 Bot 详情抽屉或发起群聊弹窗中可绑定本机目录（已绑定目录会在标题栏显示目录胶囊）；点击输入框权限胶囊可直达抽屉调整执行范围与确认方式。
- **全文搜索与记忆管理**：按 `⌘K` 或点击标题栏搜索图标即可检索全部历史消息；在「设置 → Bot」或各 Bot/群抽屉中可直接查看、编辑三层 Markdown 记忆与历史快照。
- **备份与清理**：在「设置 → 存储」可查看磁盘占用、清理临时缓存、导出 `.xxnbot-backup` 备份或执行恢复出厂设置。

---

## 钥匙串授权与无痛覆盖升级原理

- **安全存储**：模型 API Key、MCP 敏感凭据与联网搜索密钥全部存放在 macOS 登录钥匙串的独立服务 `com.xxnbot.v2.credential` 中，不写入 SQLite、JSON 或日志。
- **首次授权**：首次读取或写入密钥时，macOS 可能弹出钥匙串访问提示，建议点击「始终允许」。
- **无痛升级**：所有正式发布包均使用同一固定本地签名证书，且内置的 `macos-keychain-helper` 锁定固定标识与 `CDHash`。使用新版本 `.dmg` 覆盖 `/Applications/xxnBot.app` 并执行 `xattr -cr` 后，原有钥匙串凭据会自动无缝继承，无需重新录入。
- **跨设备恢复提醒**：从备份文件恢复到**另一台 Mac** 时，出于零信任安全原则，导入过程会自动清空原设备的钥匙串引用，需在新设备上重新录入 API Key。

---

## 两轴权限说明

每个会话与 Bot 的执行权限由两条正交轴共同决定：

| 权限轴 | 可选档位 | 说明 |
| --- | --- | --- |
| **执行范围** | `workspace`（默认） | 仅允许在工作区目录内写文件；命令运行在 macOS Seatbelt 沙箱中，系统层硬性拒读 `~/.ssh`、`~/.aws`、`~/.gnupg`、`.netrc` 等敏感目录。 |
| **执行范围** | `full`（放开本机） | 取消 Seatbelt 沙箱隔离，命令拥有当前 macOS 用户同等权限以畅通调用本机 CLI（如 `git`、`gh`、`aws` 等）；系统仍会自动清洗子进程环境变量，剥离 xxnBot 自身模型 API Key 与凭据。 |
| **确认方式** | `询问`（默认） / `自动` | `询问` 档在高危动作前弹出审批卡，可选择「允许一次」「本次会话允许」或「拒绝」；`自动` 档减少常规确认打断。 |

---

## 检查更新与问题提报

- **手动检查更新**：打开「设置 → 关于」，点击「检查更新」。应用仅在你手动点击时向 `xxnBot-releases` 查询最新版本、更新说明与 `SHA256SUMS.txt` 摘要，不做后台轮询，也不上报任何本机数据。
- **脱敏诊断与飞书提报**：遇到问题时，可在「设置 → 关于 → 问题反馈」先导出**强制脱敏诊断包**（自动剥离原始工具输出、密钥、私网地址与本机用户名路径），直接点击「去提报」（自动复制脱敏环境信息并打开内置反馈表单）；如需改用其他收集表，可在「更换链接」中录入仅存本机的自定义 `https://` 链接或随时「恢复默认」。

---

## 常见排障

1. **打开提示「应用已损坏，无法打开」或无法验证开发者**
   - 原因：应用使用固定本地签名证书分发，未使用 Apple Developer ID 公证，浏览器下载的 `.dmg` 会附带 macOS `com.apple.quarantine` 属性。
   - 处理：执行 `xattr -cr /Applications/xxnBot.app` 后重新打开。
2. **钥匙串报错 `-25293`（`errSecAuthFailed`）**
   - 原因：macOS 登录钥匙串处于锁定状态、曾点过「拒绝」，或系统密码变更导致钥匙串访问授权失效。
   - 处理：打开系统「钥匙串访问」确认「登录」钥匙串已解锁；在左侧搜索 `com.xxnbot.v2.credential`，删除对应异常条目后，回到 xxnBot「设置 → 模型」重新录入 API Key 并在弹窗时点「始终允许」。
3. **升级后无法启动或想回退**
   - 先在「设置 → 存储」导出 `.xxnbot-backup` 备份，必要时覆盖回上一版本 `.dmg` 即可；如需彻底重来，可在「设置 → 存储」使用「恢复出厂设置」。
