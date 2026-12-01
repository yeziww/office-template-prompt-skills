# Office 模板提示词 Skills

四个可单独安装的 Codex Skills，用于从现有办公模板批量生成「做同款」预置提示词。按组件交给 Codex 一个模板或一批模板文件，每份模板得到一条可以直接交给用户的提示词。

| 组件 | Skill | 重点 |
| --- | --- | --- |
| 演示 | [presentation-template-prompt](skills/presentation-template-prompt/SKILL.md) | 页面顺序、关键页面、版式和图表 |
| 表格 | [spreadsheet-template-prompt](skills/spreadsheet-template-prompt/SKILL.md) | 固定任务句、样式约束和可编辑字段 |
| 文字 | [word-template-prompt](skills/word-template-prompt/SKILL.md) | 章节、标题、关键表格和语气 |
| PDF | [pdf-template-prompt](skills/pdf-template-prompt/SKILL.md) | 固定版面填充、样式复用和分页 |

## 安装

在 Codex 里发送下面的指令，即可从 GitHub 安装。只需要某个组件时，保留对应的一行路径即可。

```text
$skill-installer 从 yeziww/office-template-prompt-skills 的 main 分支安装：
skills/presentation-template-prompt
skills/spreadsheet-template-prompt
skills/word-template-prompt
skills/pdf-template-prompt
```

解压后，把 `skills/` 下所需的 Skill 目录整体复制到 `~/.codex/skills/`。如果设置过 `CODEX_HOME`，请复制到该目录下的 `skills/`。每个 Skill 目录中应直接包含一个 `SKILL.md`。复制完成后，在新的 Codex 会话中调用对应的 Skill。

## 使用

上传同一组件的原始模板文件，在 Codex 中调用对应的 skill。

```text
用 $spreadsheet-template-prompt 读取这批表格模板，为每个模板生成一条「做同款」预置提示词。
```

每个模板得到一条可复制的提示词，批量处理时按上传顺序返回。表格提示词固定为三段，依次为任务句、简短的样式约束和可编辑字段。

提示词用单反引号标出可以直接修改的值，如「学校班级为 `XX小学三年级（2）班`，学生人数为 `40人`」。缺少可用示例时，值写成「填写」加字段名，如 `填写月份`。

手动试跑时，上传同类模板，再把对应 `SKILL.md` 标题下的正文粘贴到会话。生成的预置提示词适用于「做同款」时能读取所选模板文件的流程。

上线前先只用「模板 + 预置提示词」试跑，核对正文能否一眼看出可替换的位置，以及首轮是否交付可下载的初稿并保留模板原有内容和空白。再只改一个行内值并提供一组部分更新的材料，确认更新的值写入对应位置，其他内容、空白、结构、样式和功能按模板保留。两种情况都不应把填写提示写进成品。
