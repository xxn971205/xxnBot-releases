<h1 align="center">xxnBot</h1>
<p align="center"><strong>在 Mac 上和 Xxn 聊天，让多个 Bot 分工，把结果直接带回你的文件。</strong></p>
<p align="center">
  <code>v2.4.0</code> · <code>macOS 13+ · Apple Silicon arm64</code> · <code>本地优先</code> · <code>钥匙串 · 密钥零明文存储</code>
</p>
<p align="center">
  <a href="#一键安装">一键安装</a>　·　<a href="#版本速览图解">版本速览图解</a>　·　<a href="#图解手册">图解手册</a>　·　<a href="#核心能力">核心能力</a>　·　<a href="#权限与安全">权限与安全</a>　·　<a href="#常见排障">常见排障</a>
</p>

## 一键安装

**[下载 xxnBot v2.4.0 ↗](https://github.com/xxn971205/xxnBot-releases/releases/download/v2.4.0/xxnBot-2.4.0-arm64.dmg)**　 · 　[校验文件](https://github.com/xxn971205/xxnBot-releases/releases/download/v2.4.0/SHA256SUMS.txt)　 · 　[手动安装](#手动安装)

### 致本机 AI Agent：一键自动安装 / 覆盖升级指令

把下面整段复制给这台 Mac 上的 AI Agent，安装或升级后请它报告校验结果。

```text
请帮我安装（或覆盖升级）xxnBot v2.4.0（macOS arm64），严格执行以下确定性步骤并在每步核对退出码：
1. 确认当前设备为 macOS arm64（uname -sm 应为 Darwin arm64），若不是则停止并告知我。
2. 创建临时目录 TMP_DIR=$(mktemp -d /tmp/xxnbot-install.XXXXXX)，从官方发布页下载：
   - https://github.com/xxn971205/xxnBot-releases/releases/download/v2.4.0/xxnBot-2.4.0-arm64.dmg
   - https://github.com/xxn971205/xxnBot-releases/releases/download/v2.4.0/SHA256SUMS.txt
3. 在 $TMP_DIR 内执行 `shasum -a 256 -c SHA256SUMS.txt`，并确认校验值严格等于 `4db5c7aef9a76bb4b99f3210b69ca3fa8e15096d36474b9e6e872e44daeac907`；若校验失败立刻停止并删除 $TMP_DIR。
4. 若 xxnBot 正在运行，先温和退出（`osascript -e 'quit app "xxnBot"'` 并等待退出）。
5. 只读挂载 DMG：`MOUNT_OUT=$(hdiutil attach -readonly -nobrowse -noidme "$TMP_DIR/xxnBot-2.4.0-arm64.dmg")`，提取挂载点，将 `xxnBot.app` 完整覆盖复制到 `/Applications/xxnBot.app`（先移除旧 `/Applications/xxnBot.app` 再 `ditto` 复制）。
6. 执行 `xattr -cr /Applications/xxnBot.app` 清除 macOS 下载隔离属性（避免 Gatekeeper 误报「已损坏」）。
7. 卸载 DMG（`hdiutil detach`）并删除 `$TMP_DIR`（严禁在 `/tmp` 残留临时文件），验证 `hdiutil info` 无残留挂载。
8. 执行 `open -a /Applications/xxnBot.app` 启动应用并汇报版本号与校验结果。
```

### 当前版本与校验信息

| 版本 | [v2.4.0 · 查看发布说明](https://github.com/xxn971205/xxnBot-releases/releases/tag/v2.4.0) |
| :--- | :--- |
| 发布日期 | 2026-12-29 |
| 安装包 | `xxnBot-2.4.0-arm64.dmg` |
| SHA-256 | `4db5c7aef9a76bb4b99f3210b69ca3fa8e15096d36474b9e6e872e44daeac907` |

### 手动安装

1. **下载**上面的安装包和 `SHA256SUMS.txt`，放在同一目录。
2. **核对文件**。在该目录打开终端，执行 `shasum -a 256 -c SHA256SUMS.txt`。确认输出 `xxnBot-2.4.0-arm64.dmg: OK`，并核对校验文件中的摘要与上表一致。任一项不符就停止安装。
3. **退出旧版**，双击打开安装包，把 `xxnBot.app` 拖到「应用程序」。升级时选「替换」，聊天记录、记忆和配置保留在本机。
4. **清除下载隔离属性**。本应用使用固定本地签名，未经 Apple 公证。仅在确认来源和校验结果后，执行 `xattr -cr /Applications/xxnBot.app`。
5. **打开 xxnBot**。第一次使用请跟随[首次引导](#首次引导)，升级后可直接回到原会话。

## 版本速览图解

<p align="center">
  <a href="assets/guide/release-v2.4.0.png"><img src="assets/guide/release-v2.4.0.png" alt="xxnBot v2.4.0 新功能一览" width="720" /></a>
</p>

## 图解手册

从第一句对话到自动提醒，点击任意图解查看 **2× 高清原图**。

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>01 上手篇 · 和 Xxn 聊第一句</strong><br><br>
      <a href="assets/guide/guide-onboarding.png"><img src="assets/guide/guide-onboarding.png" alt="上手篇 · 和 Xxn 聊第一句" width="100%" /></a>
    </td>
    <td width="50%" align="center" valign="top">
      <strong>02 常驻篇 · 菜单栏与快速聊天</strong><br><br>
      <a href="assets/guide/guide-companion.png"><img src="assets/guide/guide-companion.png" alt="常驻篇 · 菜单栏与快速聊天" width="100%" /></a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>03 干活篇 · 让 Bot 在哪儿动手</strong><br><br>
      <a href="assets/guide/guide-permissions.png"><img src="assets/guide/guide-permissions.png" alt="干活篇 · 让 Bot 在哪儿动手" width="100%" /></a>
    </td>
    <td width="50%" align="center" valign="top">
      <strong>04 记忆篇 · 一句偏好，谁该记住</strong><br><br>
      <a href="assets/guide/guide-memory.png"><img src="assets/guide/guide-memory.png" alt="记忆篇 · 一句偏好，谁该记住" width="100%" /></a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>05 协作篇 · 把任务交给合适的帮手</strong><br><br>
      <a href="assets/guide/guide-collab.png"><img src="assets/guide/guide-collab.png" alt="协作篇 · 把任务交给合适的帮手" width="100%" /></a>
    </td>
    <td width="50%" align="center" valign="top">
      <strong>06 外挂篇 · 给 Bot 添方法和工具</strong><br><br>
      <a href="assets/guide/guide-extensions.png"><img src="assets/guide/guide-extensions.png" alt="外挂篇 · 给 Bot 添方法和工具" width="100%" /></a>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>07 自动篇 · 让消息在合适的时候来</strong><br><br>
      <a href="assets/guide/guide-automation.png"><img src="assets/guide/guide-automation.png" alt="自动篇 · 让消息在合适的时候来" width="100%" /></a>
    </td>
    <td width="50%" align="center" valign="middle">
      <kbd>?</kbd>
      <h3>应用内使用与排障小助手</h3>
      <p>点侧栏左下角的 <strong>?</strong>，随时打开同一套图解。<br>没连上模型，也能查本地手册。</p>
      <p><strong>试着问</strong><br>“快捷键被占用了，怎么换？”<br>“为什么看不到所有思考档位？”</p>
      <p><strong>脱敏自查</strong><br>选取与问题相关的诊断摘要，<br>预览后再决定是否发送。</p>
      <sub>小助手不能改设置、读写文件或执行命令。</sub>
    </td>
  </tr>
</table>

## 核心能力

| 在对话里完成任务 | 在本机掌握细节 |
| :--- | :--- |
| **随时接着聊**<br>点菜单栏猫头查看进度和今日用量。开启桌面挂件，或按 `⌥Space` 打开快速聊天，单聊和群聊共享主窗口的历史。 | **把成果放大看**<br>预览文档、代码、图片、PDF 和隔离的 HTML。按 `⇧⌘F` 聚焦放大，在支持的内容上划词批注，直接发回原会话。 |
| **按任务选思考强度**<br>点模型名切换。拉取模型目录时读取远端能力，从关闭到最高 7 档按实际支持情况显示。 | **离线核对 Excel**<br>在预览抽屉切换工作表，查看合并单元格、配色和数字格式。每张表最多预览前 1,000 行、50 列，不重算公式。 |
| **多人分工，随时看进度**<br>在群聊按顺序 `@` 成员接力。工作过程条显示当前步骤，展开看详情，结束后可看快速摘要。 | **看清用量与费用**<br>按模型查看用量，选择「补齐参考单价」估算费用，也可手动改价。未配置单价不代表免费。 |
| **记住不同场合的约定**<br>个人、Bot 和群聊各有一层 Markdown 记忆。常用规则写在 `MEMORY.md`，长资料分专题按需读。 | **找回旧对话**<br>按 `⌘K` 搜索本机历史消息。用 `/rotate` 把未完的任务交给新会话，记忆被改写前会保留快照。 |
| **扩展助手**<br>输入 `/` 选用 Skill，连接 MCP 工具，或开启联网搜索查公开资料。 | **安排提醒**<br>用定时任务安排例行工作，用关注雷达收每日简报，也可让本机工具通过回调推送事件。 |
| **直连四种协议**<br>支持 OpenAI Responses、OpenAI Chat Completions、Anthropic Messages 和 Google Gemini。密钥存入钥匙串，不在配置和日志中留明文。 | **分开控制两轴权限**<br>独立选择文件范围和确认方式。默认工作区用 macOS Seatbelt 沙箱限制命令访问。 |
| **反馈到单条消息**<br>给回复点赞、点踩或备注。遇到异常，先用小助手自查，再按需导出脱敏诊断包。 | **保护隐私与备份**<br>锁屏时通知隐藏正文，快聊浮层收起。在「设置 → 存储」导出 `.xxnbot-backup`，附件原件和密钥需另行保管。 |

## 首次引导

1. **欢迎**　选浅色、深色或跟随系统。已有备份可点「从备份恢复」。
2. **连上模型**　按服务商说明选协议，核对地址、填写连接名称，点「设置 API Key」在独立窗口录入密钥。测试连接后拉取模型列表，或手动填入 Model ID。也可点「稍后配置」，从「设置 → 模型」继续。
3. **完成**　核对配置，点「开始聊天」。已有本机数据的用户升级后自动跳过引导。

### 快速上手

- **试一句话**　选侧栏的 Xxn，发「把周五晚七点的读书会写成一条通知，提醒大家带一本书」。
- **试一份文件**　在 Bot 详情中绑定工作区，放入一份表格副本，请它核对金额。点成果卡预览，选中文字后点「引用批注」继续改。
- **试一次接力**　点 `+` 创建专长不同的 Bot 并发起群聊。先 `@` 一位整理材料，再 `@` 另一位核对。点顶栏进度可单独停止某位成员。

## 权限与安全

聊天记录、记忆和配置留在 Mac 上，无需注册 xxnBot 账号。**发问时，回答所需的内容会发给你配置的模型服务**。启用联网搜索或远端工具后，相应请求会发往所选服务。

### 两轴权限

| 选择 | 档位 | 操作时会发生什么 |
| :--- | :--- | :--- |
| 执行范围 | **工作区** `workspace`（默认） | 只在工作区内写文件。命令受 Seatbelt 沙箱限制，不能读取 `~/.ssh` 等敏感目录。 |
| 执行范围 | **放开本机** `full` | 退出工作区沙箱，命令拥有当前 Mac 用户的权限。应用仍会从子进程环境中移除自身模型密钥。 |
| 确认方式 | **询问**（默认） | 需要审批时先看对象和动作，再选「允许一次」「本次会话允许」或「拒绝」。 |
| 确认方式 | **自动** | 减少确认打断，文件访问范围保持不变。 |

### 钥匙串与覆盖升级

- **首次授权**　模型、MCP 和搜索密钥由 macOS 登录钥匙串保管，服务名为 `com.xxnbot.v2.credential`。确认请求来自 xxnBot 后可选「始终允许」。
- **同一台 Mac 升级**　正式版沿用固定签名和钥匙串助手。按上方步骤替换应用，通常无需重填密钥。数据保存在 `~/Library/Application Support/xxnBot-v2`。
- **换一台 Mac**　恢复备份时会清除旧设备的钥匙串引用，请在新设备上重新录入密钥。

## 检查更新与问题提报

- **检查更新**　在「设置 → 关于」点击「检查更新」才会向公开发布仓查询版本、说明和校验信息，无后台轮询。
- **飞书反馈**　在「设置 → 关于 → 问题反馈」可导出脱敏诊断包，移除密钥、原始工具输出、私网地址和本机用户路径。点「去提报」复制脱敏环境信息并打开表单，补充操作步骤和实际结果后再提交。也可在「更换链接」设置自己的 HTTPS 表单或恢复默认。

## 常见排障

<details>
<summary><strong>打开时提示「应用已损坏」或无法验证开发者</strong></summary>

先确认下载来自本页的正式发布链接，并完成[手动安装](#手动安装)第 2 步校验。核对无误后，按第 4 步清除下载隔离属性，再重新打开应用。

</details>

<details>
<summary><strong>钥匙串报错 <code>-25293</code>，模型无法连接</strong></summary>

在「钥匙串访问」中解锁「登录」钥匙串，搜索 `com.xxnbot.v2.credential`。若此前拒绝访问，先在「设置 → 模型」重新录入对应密钥，确认系统授权提示后再测试连接。

</details>

<details>
<summary><strong>快速聊天快捷键没有反应</strong></summary>

点菜单栏猫头打开快速聊天。在「设置 → 通用 → 桌面陪伴与快速聊天」查看快捷键是否启用或被占用，必要时换一组按键。隐藏挂件不会关闭快捷键。

</details>

<details>
<summary><strong>升级后无法启动，或需要回退</strong></summary>

升级前可在「设置 → 存储」导出备份。若新版无法启动，保留本机数据，先核对安装包和签名提示。需要回退时从 [历史版本](https://github.com/xxn971205/xxnBot-releases/releases) 下载上一版，核对对应校验文件后再覆盖安装。

</details>

<p align="center"><a href="#一键安装">返回下载</a>　·　<a href="#图解手册">查看图解</a></p>
