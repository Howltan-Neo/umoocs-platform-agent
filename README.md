# UMOOCs 平台学习智能体

一个面向 UMOOCs 标准课程页面的 Agent Skill。它从实际目录识别章节、视频和考核项目，让你在开始前确认分工，并在运行后核对结果。

<p align="center">
  <img src="docs/readme/overview.png" alt="UMOOCs 平台学习智能体，右侧为任务分工面板模拟页面">
</p>

<p align="center">
  <a href="#快速开始"><img src="docs/readme/start.png" width="106" alt="查看快速开始"></a>
  <a href="#platform-preview"><img src="docs/readme/preview.png" width="106" alt="查看任务分工预览"></a>
  <a href="#只看视频"><img src="docs/readme/video.png" width="106" alt="查看仅连续播放视频的用法"></a>
</p>

[完整操作手册](docs/usage.md) · [测试记录](docs/validation.md)

<a id="platform-preview"></a>

<a id="功能预览"></a>

## 📸 功能预览

<p align="center">
  <a href="skills/umoocs-platform-agent/assets/task-picker-preview-utf8.png"><img src="skills/umoocs-platform-agent/assets/task-picker-preview-utf8.png" width="680" alt="任务分工面板，按模拟课程章节分别勾选作业与测验。"></a>
</p>

*模拟课程预览。实际使用时，面板根据当前课程目录列出章节和任务。*

<a id="快速开始"></a>

## 🚀 快速开始

先在 UMOOCs 将目标课程加入「我的课程」。准备一个支持浏览器操作、文件读写与持续执行的智能体，以及实际课程链接。

**安装技能**

```text
请从 https://github.com/Howltan-Neo/umoocs-platform-agent 安装
skills/umoocs-platform-agent，保留完整目录。
请读取 SKILL.md，检查环境是否支持浏览器操作、文件读写和持续执行。
```

**启动课程**

```text
使用 $umoocs-platform-agent 处理这门课：[我的课程链接]。
请先打开课程让我亲自登录，读取实际目录，再显示任务分工面板。
我会勾选并确认交给 AI 的项目。作业和测验先核对尝试规则，
在我授权的范围内开始与提交。结束后汇总实际结果和目录状态。
```

没有自动安装器时，可下载仓库 ZIP，把完整的 `skills/umoocs-platform-agent` 文件夹放入宿主的技能目录。安装细节与续接、换账号、停止用语见 [可复制指令](docs/prompts.md)。

<a id="你可以怎样分工"></a>

## 🧩 你可以怎样分工

| 用途 | 技能的处理方式 |
| --- | --- |
| 只连续播放视频 | 只处理所选视频，核对课程目录的完成状态。 |
| 按章节分配任务 | 按真实章节分别选择普通作业和单元测验。未勾选项目由自己完成。 |
| 独立安排考试 | 识别为期末、期中或结课测验的项目归入面板里的同一个独立选项，默认留给自己。全选单元项目不会选中它们。 |
| 核验成绩和任务状态 | 分别读回批阅结果与目录状态，状态修复按授权和适配条件执行。 |

新账号默认勾选视频与状态修复授权选项，可取消。确认分工后，开始与提交按你实际给出的授权执行。一次性测验提交结果不明时只查状态。

<a id="只看视频"></a>

## 🎬 只看视频

启动时说「这门课只连续播放视频，作业、测验和视频弹题由我自己完成」。智能体确认课程、账号与所选视频后再配置播放器。浏览器脚本安装后仍需要有效配置才能启动；自行安装请看[视频助手说明](skills/umoocs-platform-agent/references/video.md)和[脚本源码](skills/umoocs-platform-agent/assets/umoocs-video.user.js)。

视频脚本版本为 **2.0.0**。面板可调倍速。暂停串播会停止自动前进，当前媒体仍可继续播放。遇到未授权处理的弹题会等待人工处理。播放完成以服务器课程目录为准，另一门课的播放验证不可直接沿用。

<a id="适用范围与测试"></a>

## 🧪 适用范围与测试

| 已有记录 | 范围 |
| --- | --- |
| 标准课程 8339 | 识别目录、验证样本视频、两道弹题和一份普通作业。 |
| 标准课程 7822 | 识别目录、验证样本视频及一次单元测验，测验为 80/100。 |
| 模拟页面回归 | 覆盖动态目录、题型区分、分工与账号守卫、面板及视频配置。 |

这些是仓库已有的 [2026 年 10 月测试记录](docs/validation.md)。新增课程要先核对目录、播放器和题型。非标准类型如富文本、文件上传、音频，以及两门测试课程的期末考，未纳入这里的真实验证范围。

本地回归在仓库根目录运行，需要 Node.js、npm 和 Microsoft Edge：

```powershell
npm install
npm test
```

测试使用模拟课程页面。成功时终端会输出以 `PASS: syntax` 开头的结果。

<a id="更多入口"></a>

## 📚 更多入口

[完整操作手册](docs/usage.md) · [提示词](docs/prompts.md) · [适配机制](docs/architecture.md) · [技能入口](skills/umoocs-platform-agent/SKILL.md) · [8021 专用版](https://github.com/Howltan-Neo/unipus-course-assistant)

仓库暂无单独的许可证文件。
