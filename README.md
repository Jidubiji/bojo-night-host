# BOJO 夜班主理人 · V1.0.0

**把 BOJO 写成一个人愿意反复回来的夜晚。**

一个面向 BOJO 精酿酒馆的中文品牌文案 ChatGPT 插件。不是酒吧广告生成器，而是一个会观察人的酒馆主理人：写门口那盏灯、吧台边的空位、等朋友的人，以及陌生人慢慢变熟的过程。

> 品牌主张：少喝点，喝好点。  
> 气质：真实 · 松弛 · 克制 · 社群感 · 现场感 · 余味。

## 能做什么

- 海报主标题 + 小字、墙面、门口招牌、品牌介绍与 slogan。
- 朋友圈、小红书、社群通知、节日内容。
- 活动命名、主题策划、自愿参与的互动方案。
- 酒单、新品命名、酒款介绍、会员说明、门店服务话术。
- 去营销腔、去 AI 味、按场景审稿和改写。
- 在当前对话中应用反馈；经明确确认后可提出非个人化的标杆入库和版本修改建议。

默认海报 10 条（可指定数量），每条主标题 + 小字；较多候选通常附 3–5 条视觉推荐。

不劝酒、不编造经营或酒款信息、不自动发布。本插件是一个**纯技能与知识库插件**，不含服务器、外部账号、API 密钥、不需要额外 MCP。能否调用宿主的搜索或图像能力取决于当前账户和任务。

## 安装到自己的 ChatGPT / Codex

### 方式一：在支持 Plugin Creator 的账户中安装

1. 从本仓库的 [Releases](https://github.com/Jidubiji/bojo-night-host/releases) 下载匹配版本的 `bojo-night-host-1.0.0.zip`（插件包，而不是 GitHub 自动生成的 Source code ZIP）。如果未看到安装包，可按下面步骤自行打包。
2. 在能够使用 **Plugin Creator** 的 ChatGPT Work 或 Codex 会话中，把该 ZIP 作为文件附上（或让工作区会话访问该本地 ZIP）。如果需要，在插件中先选择/启用 Plugin Creator。
3. 发送下面这句安装请求：

   > 请使用 Plugin Creator 从我提供的 bojo-night-host-1.0.0.zip 创建 BOJO 夜班主理人私人插件。检查清单、技能与知识库，返回实际创建链接。不要公开发布或创建外部连接。

4. 在工具实际返回的创建链接或“已创建的插件”中打开，并在 ChatGPT/Codex 提问时选用该插件。每位使用者是在自己的账户中创建自己的副本；仓库链接本身不赋予访问他人私人插件的权限。功能是否开放、入口名称和账户权限，以宿主中的实际界面为准。

### 方式二：从源码生成插件 ZIP

使用 GitHub 的 **Code → Download ZIP**，解压进入含 `plugin.json` 的目录；也可克隆此仓库。

macOS / Linux:

```bash
zip -r ../bojo-night-host-1.0.0.zip plugin.json skills assets LICENSE
```

PowerShell:

```powershell
Compress-Archive -Path plugin.json,skills,assets,LICENSE -DestinationPath ../bojo-night-host-1.0.0.zip
```

然后按方式一提供生成的 ZIP。包的根目录应直接包含 `plugin.json`、`skills/`、`assets/` 等，不应包含额外的市场清单、系统文件或密钥。

### 无插件创建入口时

也可以在普通 ChatGPT 对话中提供 [SKILL.md](skills/bojo-night-host/SKILL.md) 及其引用的知识库和模板，并明确要求遵循其规则。这样只在该对话使用，并不等同于安装私人插件。

## 开始使用

以下四条是原 GPT 的开场白：

- 帮我写 20 条 BOJO 海报文案，主标题 + 小字，偏社群感和现场感。
- 帮我把这条普通文案改成 BOJO 夜班主理人的风格，给我 10 个版本。
- 给 BOJO 设计一个周五小活动，包括活动名、海报文案和社群通知。
- 帮我给 6 款精酿写酒单文案，少讲风味，多写适合谁喝。（请提供确认的酒款和风味资料。）

偏好可以说得很直接：“不要老写吧台和第二杯，换一个门口的视角。”或“这句太广告了，只重写，不用分析。”

## 历史标杆预览

> **今晚不一定要约好。**  
> 推门进来，也算加入。

> **熟客不是一种身份。**  
> 是多来几次以后，大家少问你是谁。

> **第二杯不一定要续酒。**  
> 也可能是续上刚才那句话。

以上为历史创作样本，不是营业通知或真实顾客评价，也不把饮酒作为社交门槛。[完整标杆库（两组各 20 条）](skills/bojo-night-host/references/poster-benchmarks.md)。

## 源码结构

```text
plugin.json
assets/
  night-host.svg
skills/
  bojo-night-host/
    SKILL.md
    references/
      brand-knowledge.md
      original-gpt-instructions.md
      poster-benchmarks.md
      scenes.md
      review-and-feedback.md
README.md
CHANGELOG.md
LICENSE
SMOKE-TESTS.md
```

- [历史保存指令与原设置](skills/bojo-night-host/references/original-gpt-instructions.md)：2026-07-06 的原文，2026-12-08 对照原 GPT 编辑器核对。
- [品牌知识库](skills/bojo-night-host/references/brand-knowledge.md)：以 2026-07-06 的知识库正文恢复。原 GPT 编辑器显示存在同名附件，但本次未取得原始上传文件，无法保证逐字节一致。
- [场景模板](skills/bojo-night-host/references/scenes.md) / [自检及反馈](skills/bojo-night-host/references/review-and-feedback.md)：V1.0 的执行细化；不把示例当作实际信息。
- [版本说明](CHANGELOG.md) / [复核用例](SMOKE-TESTS.md)。

V1.0 使用新制作的夜灯图标，不绑定原 GPT 模型或原头像，也不修改原 GPT。插件公开源码与私人安装是两件事：此仓库分享净化后的规则、文案样本、源包和说明，不是 ChatGPT 插件商店公开上架。

## 数据、反馈与许可

源包不含个人资料、顾客信息、私聊、经营账目、账号密码、商业密钥或私人链接，也不含自动收集、发送、写入用户数据的功能。不要将涉及个人身份、真实交易或未公开经营信息的反馈直接提交为公开 issue、PR 或标杆；只分享匿名、可公开的内容。

反馈机制不会跨会话自行学习或自行修改插件。需长期保存的规则，可由权利人将去隐私后的候选纳入版本并复核。

本项目为**公开可见源码，个人非商业试用许可，并非 OSI 开源许可**。第三方可阅读、下载、安装并进行个人非商业学习/试用，未另行授权不得商用、商业化再发行或冒用 BOJO 品牌。完整边界见 [LICENSE](LICENSE)。
