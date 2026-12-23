# make-knowledge-cards

把粘贴的文章或本地 Markdown、TXT、Word、PDF 文档，转换成少而精、可复习的 Markdown 知识卡片。

## 1. 项目解决什么问题

读完一篇文章后，我们常常只记得零散的句子，或者只是把原文重新摘抄一遍，既难以判断哪些内容真正值得掌握，也难以用来复习。直接用 AI 总结又可能出现重复、把多个知识点混在一张卡里，甚至补出原文没有的原因、数据和例子。

`make-knowledge-cards` 是一个面向 Agent 的纯指令型 Skill。它约束 Agent 先通读原文、识别重点，再把**一个独立知识点**写成一张可复习的卡片。它适合整理文章、学习笔记、课程讲义、科普内容和操作指南，帮助读者在更短时间内抓住主线，并通过例子或自测检验理解。

## 2. 主要功能

- **一卡一点**：每张卡片聚焦一个完整知识点；同一流程的审批、时限、渠道或条件分支归入相应规则，不机械按句子拆卡。
- **每卡四类内容**：固定包含标题、核心知识、简明解释、例子或自测问题。
- **只留重点、主动去重**：保留中心论点、关键定义、核心机制、方法、例外和主要风险；省略寒暄、铺垫、无关边栏及重复总结，不把“总览”另做成重复卡片。
- **忠于原文**：不补写外部原因、数据、案例或结论；保留条件、证据强弱和观点归属，原文没有合适例子时优先出可回答的自测题。
- **数量服从内容**：没有固定张数；用户指定数量时视为上限，只有一个重要知识点就只输出一张，流水账等无实质内容的输入不生成卡片。
- **纯指令、无自带脚本**：Skill 目录只有指令和元数据，不依赖数据库或外部服务；读取本地文档时使用当前 Agent 环境已有的能力。

### 支持的输入

| 输入 | 实际处理方式 |
| --- | --- |
| 粘贴的文章或笔记 | 直接提炼；不访问其中的链接 |
| Markdown、TXT | 读取正文，并利用标题、列表、表格理解结构 |
| Word | 读取 `.docx` 的段落与表格；旧式 `.doc` 需要环境具备可靠的本地转换能力 |
| PDF | 提取文本后提炼；扫描件、加密或无法提取正文的 PDF 需要先提供 OCR 结果、可读文本或解除限制 |
| 其他本地格式 | 仅在当前环境能可靠提取正文时处理 |

**当前不包含**：网页抓取、Anki 导出或插件、图形界面。只有网址时，需要先粘贴正文或提供本地文件。

## 3. 安装方法

这是一个由 Agent 加载的 Skill，不是独立命令行程序。发布源是 [skills/make-knowledge-cards/](skills/make-knowledge-cards/)，其中 [SKILL.md](skills/make-knowledge-cards/SKILL.md) 是核心指令，[agents/openai.yaml](skills/make-knowledge-cards/agents/openai.yaml) 是供支持该元数据的客户端使用的界面配置。

### 项目级安装

在项目根目录执行以下 PowerShell 命令，将发布源安装到 DSH 会扫描的项目级技能目录：

```powershell
New-Item -ItemType Directory -Force .\.dsh\skills\make-knowledge-cards | Out-Null
Copy-Item -Path .\skills\make-knowledge-cards\* -Destination .\.dsh\skills\make-knowledge-cards -Recurse -Force
```

这会把技能安装到 `.dsh\skills\make-knowledge-cards\`；它是各环境重新生成的本地运行目录，不随公开源码发布，并已由项目的 [.gitignore](.gitignore) 排除。以后修改发布源后，重新执行同一组命令即可同步。也可以安装到项目级 `.agents\skills\`，DSH 同样会扫描，但同名时优先级低于 `.dsh\skills\`。

### 所有项目可用（可选）

将整个 `make-knowledge-cards` 目录复制到当前用户级技能目录。Windows 下默认路径为：

```text
%USERPROFILE%\.dsh\skills\make-knowledge-cards\
```

如果设置了 `DSH_HOME`，则放到 `%DSH_HOME%\skills\make-knowledge-cards\`；未设置时使用上面的 `%USERPROFILE%` 路径。macOS 或 Linux 下对应 `~/.dsh/skills/make-knowledge-cards/`。安装后若客户端尚未刷新，请新建会话或重新打开 DSH。其他 Agent 客户端请使用其自身的技能目录加载同一目录。

## 4. 使用方法

1. 确认 `make-knowledge-cards` 已安装到 Agent 能扫描的技能目录。
2. 在一个新会话中直接点名调用，不需要手写卡片模板，也不需要自己运行任何脚本：

```text
请使用 make-knowledge-cards，把下面这篇文章整理成知识卡片：

（在这里粘贴文章正文）
```

也可以提供本地文件或指定数量、保存位置。以下使用相对路径作为示例，请替换为你的实际文件路径：

```text
请使用 make-knowledge-cards 读取 notes\lecture.pdf，整理成知识卡片，最多 8 张。
```

```text
请使用 make-knowledge-cards 整理 notes\article.docx，并保存到 notes\cards.md。
```

3. 默认直接在回复中查看卡片；只有明确要求保存时才写入文件。数量限制只是上限，原文支持不了更多重要知识点时会少给并说明。

在 DSH 中，Skill 由 Agent 根据 `SKILL.md` 执行；最直接的调用方式是在请求中点名 `make-knowledge-cards`，也可以提出“把文章整理成知识卡片”等匹配需求。若想确认是否加载成功，可先问“请列出当前可用的技能”，目录中应出现 `make-knowledge-cards`。

## 5. 输入输出示例

以下为项目中的一次实际测试，原始文件为 [tests/inputs/07-feedback.txt](tests/inputs/07-feedback.txt)，输出保存在 [tests/outputs/07-output.md](tests/outputs/07-output.md)。

### 输入

```text
让反馈更有效

有效反馈首先指向具体行为，而不是评价一个人的品格。品格评价没有告诉对方具体要改哪一步，也容易让对方把注意力放在为自己辩护上。例如，不说“你很粗心”，而说“这份报表有两处金额没有核对”，对方才知道要检查什么。

反馈还应关注下一次可以怎样做。只指出问题而不给出改进方向，接收者往往知道哪里错了，却不知道如何改。因此，指出问题之后，可以再说明希望对方下一次采取的具体做法。
```

### 输出

```markdown
# 知识卡片

> 来源：让反馈更有效｜共 2 张

## 卡片 1
**标题**：有效反馈指向具体行为，而非品格评价
**核心知识**：有效反馈首先指向具体行为，而不是评价一个人的品格。
**简明解释**：品格评价没有告诉对方具体要改哪一步，也容易让对方把注意力放在为自己辩护上；指向具体行为，对方才知道要检查什么。
**例子或自测问题**：例子：不说“你很粗心”，而说“这份报表有两处金额没有核对”，对方才知道要检查什么。

## 卡片 2
**标题**：反馈要给出下一次的具体改进做法
**核心知识**：反馈还应关注下一次可以怎样做，在指出问题之后，可再说明希望对方下一次采取的具体做法。
**简明解释**：只指出问题而不给出改进方向，接收者往往知道哪里错了，却不知道如何改。
**例子或自测问题**：自测：指出问题之后，还可以怎样帮助对方知道下一次如何改进？参考答案：说明希望对方下一次采取的具体做法。
```

如果输入只有“今天起床、吃饭、上班”等流水账，则不会硬造卡片，而是简短说明缺少可提炼的实质知识；实际结果见 [tests/outputs/06-output.md](tests/outputs/06-output.md)。

## 验证

本 Skill 使用官方 `skill-creator` 的 `init_skill.py` 初始化，并通过 `quick_validate.py` 校验：`Skill is valid!`。已在独立上下文中用 7 份输入完成回归测试：单点粘贴短文、英文技术 Markdown、中文观点 TXT、含表格的 Word 指南、中文科普 PDF、沟通建议 TXT 和信息不足的日常流水账。测试方法、迭代记录和完整结果见 [tests/RESULTS.md](tests/RESULTS.md)。

## 许可证

[MIT](LICENSE)
