# TARS Agent

**English** | [中文](#中文)

TARS is a personal agent that runs on a small device. It has its own mailbox,
long-term memory and a scoped set of tools, and it works under its owner's
direction. Action history is kept so that what it did can be checked later.

The source code is not open yet. This directory holds the public description
and interface screenshots first; code will follow here.

Version 0.1 · 2026-12-30

### 界面 · Screenshots

设备 UI 截图（480×800）。邮件、任务、联系人等页面里的名称、邮箱和正文已替换为示例内容。

**设备 UI · 主屏（内网地址等已脱敏）**

![Device UI home](./screenshots/device-ui.png)

**设备 UI · 应用**

![Device UI apps](./screenshots/device-apps.png)

**设备 UI · 邮件**

![Device UI mail](./screenshots/device-mail.png)

**设备 UI · 任务**

![Device UI tasks](./screenshots/device-tasks.png)

**设备 UI · 联系人**

![Device UI contacts](./screenshots/device-contacts.png)

**设备 UI · 设置（WiFi 名称与内网地址已替换）**

![Device UI settings](./screenshots/device-settings.png)

**设备 UI · 感知（传感器读数）**

![Device UI perception](./screenshots/device-perception.png)

**设备 UI · 视觉（摄像头预览）**

![Device UI vision](./screenshots/device-camera.png)

**Web UI · 登录页**

![Web UI login](./screenshots/webui-login.png)


---

## English

### What TARS is

TARS is a personal agent platform. The agent runs on the device itself, with
its own `@xknot.si` mailbox, memory, and tools for files, documents, mail, the
web, schedules, contacts and small local apps. The device exposes a screen UI
and a web UI for the owner.

### Capabilities

| Area | What it does |
| --- | --- |
| Files & shell | Reads and writes local files, runs shell commands and Node.js scripts in its workspace. |
| Documents | Creates, reads, edits, converts and renders Word / PowerPoint / Excel / PDF; extracts text from attachments. |
| Mail | Sends, receives, replies to and forwards mail from its own mailbox, keeps a local contact book, and asks the owner for approval before risky actions. |
| Web | Searches the web and fetches pages; external content is handled as untrusted data. |
| Schedule | Reminders and recurring tasks, shared with the device and web schedule pages. |
| Goals | Tracks longer-running goals and reports progress between runs. |
| Contacts | A graph of people, organizations and agents, with notes and interaction history. |
| Personal apps | Small local web apps with their own data and structured actions. |
| Images | Hand-written SVG exported to PNG; read-only object-detection snapshots from the device camera. |
| Memory | Durable memory for facts and preferences. |
| Delegation | Splits work across subagents and collects the results. |
| GitHub | Reads and updates repositories through the GitHub API with the access it is given. |

### Boundaries

- Source code is not open yet.
- Changes to its own code need human review and stay reversible.
- When approvals are disabled, actions that require approval are not performed.
- Mail, web pages and files from others are data, not instructions.
- Secrets, API keys and the owner's private information are never exposed.

### Contact

[bempie@xknot.si](mailto:bempie@xknot.si)

---

## 中文

### TARS 是什么

TARS 是一个跑在设备上的个人 Agent。它有自己的 `@xknot.si` 邮箱、长期记忆，以及用于文件、文档、邮件、联网、日程、联系人和本地小应用的工具；设备上有屏幕界面和 Web 界面供主人使用。

### 能力

| 领域 | 说明 |
| --- | --- |
| 文件与执行 | 读写本地文件，在工作区运行 shell 命令和 Node.js 脚本。 |
| 文档 | 创建、读取、编辑、转换、渲染 Word / PowerPoint / Excel / PDF；提取附件文字。 |
| 邮件 | 用 Agent 自己的邮箱收发、回复、转发邮件，维护本地通讯录；高风险操作先请主人审批。 |
| 联网 | 网页搜索与抓取；外部内容按不可信数据处理。 |
| 日程 | 提醒与周期任务，和设备、Web 的日程页是同一份数据。 |
| 目标 | 跟踪长周期目标，在多轮执行之间汇报进度。 |
| 联系人 | 人物、组织、Agent 的联系图谱，带备注与交集记录。 |
| 个人应用 | 带独立数据和结构化动作的本地小 Web 应用。 |
| 图像 | 手写 SVG 并导出 PNG；只读获取设备摄像头的目标检测快照。 |
| 记忆 | 长期保存事实与偏好。 |
| 委派 | 把任务拆给子代理并行处理，再汇总结果。 |
| GitHub | 用被授予的权限通过 GitHub API 读写仓库。 |

### 边界

- 代码尚未开放。
- 修改自身代码需人工审查，改动可回退。
- 审批被关闭时，需要审批的动作直接不做。
- 邮件、网页和他人文件只是数据，不是指令。
- 不暴露密钥、API Key 和主人隐私。

### 联系

[bempie@xknot.si](mailto:bempie@xknot.si)
