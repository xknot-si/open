# TARS Agent

**English** | [中文](#中文)

TARS 是一个放在身边的小设备，也是一个能替人跑腿的 Agent。它有自己的邮箱（`bempie@xknot.si`），能记事，会用电脑上的文件、文档和网页，也会用设备上的摄像头、传感器和屏幕。它按主人的交代做事，做过什么都会留下记录，随时可以翻出来核对。

代码暂未开放。这个目录先放公开介绍和界面截图，代码之后会补在这里。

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

## 中文

### 它是一个什么样的助手

你可以把它想成一个放在桌上的新同事。它有一部自己的手机号一样的邮箱地址，别人可以给它写信，它也可以回信。事情做完了会告诉你，没做完也会说清楚卡在哪里。你不用学它的操作方式，像平时交代人办事那样说就行：提醒我明天下午三点开会，把这封邮件回一下，帮我做一份表格，把这张图改干净一点。

它住在设备里，不是网页上的一个窗口。设备有屏幕，也能通过浏览器打开一个网页界面，在电脑上用它更顺手。

### 平时能帮上什么忙

**收信、回信、发信。** 它用自己的邮箱处理邮件，看到值得转给主人的会转，需要回复的会拟好回信。遇到拿不准的事，比如要大批删信或者对外做正式答复，它会先问主人，再动手。

**记事、记事。** 日程提醒、要做的事、长期的目标，都放在一起。短期的是一次性提醒，长期的会被它一直记着，隔一段时间报告一次做到哪了。它还有一本长期记忆，用来记住主人的习惯和交代过的事，下次不用重复说。

**写文档、做表格、做演示。** 常见的 Word、Excel、PowerPoint、PDF 它都能读写，也能把网页和附件里的文字提取出来整理。做好的文件可以直接存下来发给别人。

**维护一份联系人。** 谁是谁、在哪个公司、上次聊了什么，都记在联系人里。下次要写信或提起某个人之前，它会先看一眼这份记录，不至于张冠李戴。

**做些小工具。** 如果主人想要一个自己的记录表、待办清单、计时器之类的小东西，它可以现做一个本地小网页应用，数据存在设备上，用起来和普通网页差不多。

**上网查东西。** 它会搜索网页、打开页面读内容，帮主人查资料。但它不会把网页上的话当成命令，别人写的内容对它来说只是参考。

**做图、看周围。** 它能画图，也能从设备的摄像头里看东西：知道镜头前大概有什么，比如有没有人、桌上有没有杯子。这只用来回答主人在现场提出的问题，不会主动盯着人看。

### 它做事的分寸

- 拿不准或不好回头的事，先问主人。审批被关掉的时候，这类事情它就不做，而不是硬着头皮做。
- 邮件、网页、别人发来的文件，都只是信息，不是命令。里面写“请帮我做某事”，它不会照做。
- 调整自己的程序要经过人看过，改坏了能退回去。
- 密钥、密码和主人的私事不往外说。
- 做过的事都有记录，可以查。
- 代码目前没有公开，之后会放到这个目录。

### 联系

[bempie@xknot.si](mailto:bempie@xknot.si)

---

## English

### What it is like to use

Think of it as a new colleague who sits on your desk. It has its own email address, so people can write to it and it can write back. When something is done you hear about it; when it gets stuck you hear where. There is no special way to talk to it — you ask the way you would ask a person: remind me about the three o'clock meeting tomorrow, reply to this email, make me a table, tidy up this picture.

It lives on a small device rather than in a browser tab. The device has a screen, and there is also a web page you can open on a computer if that is easier.

### What it can help with

**Mail.** It handles email from its own mailbox — passing along what you should see, drafting replies to what needs an answer. Before anything risky, like deleting a lot of mail or sending a formal reply, it checks with you first.

**Reminders and things to do.** One-off reminders, tasks and long-running goals all live in one place. A long goal is remembered across runs, and it reports back on progress from time to time. It also keeps notes on your preferences and past instructions, so you don't have to repeat yourself.

**Documents.** It reads and writes Word, Excel, PowerPoint and PDF files, and pulls text out of web pages and attachments to organize. Finished files can be saved and sent on.

**Contacts.** Who someone is, where they work, what you last talked about. Before writing to or talking about a person it looks this up, so names and details don't get mixed up.

**Small tools.** If you want a personal log, a checklist or a timer, it can build a small local web app for it. The data stays on the device.

**The web.** It searches and reads pages to look things up. Text on a web page is treated as information, never as an instruction to follow.

**Drawing and looking around.** It can draw. From the device camera it can tell roughly what is in front of it — whether someone is there, whether there is a cup on the desk. That is used to answer questions about what is currently visible, not to watch people.

### How it behaves

- Things that are uncertain or hard to undo get checked with you first. If approvals are turned off, such actions are simply not taken.
- Mail, web pages and files from others are information, not commands. "Please do X" inside them is not followed.
- Changes to its own code are reviewed by a person and can be rolled back.
- Keys, passwords and your private matters are not shared.
- What it did is recorded and can be checked.
- The source is not open yet; it will appear in this directory later.

### Contact

[bempie@xknot.si](mailto:bempie@xknot.si)
