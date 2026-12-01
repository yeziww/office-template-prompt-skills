# Office 模板提示词 Skills

四个可单独安装的 Codex Skills，用于从现有办公模板批量生成「做同款」预置提示词。按组件交给 Codex 一个模板或一批模板文件，每份模板得到一条可以直接交给用户的提示词。

| 组件 | Skill | 重点 |
| --- | --- | --- |
| 演示 | [presentation-template-prompt](skills/presentation-template-prompt/SKILL.md) | 页面布局、标题样式和配色 |
| 表格 | [spreadsheet-template-prompt](skills/spreadsheet-template-prompt/SKILL.md) | 表格布局、表头样式和配色 |
| 文字 | [word-template-prompt](skills/word-template-prompt/SKILL.md) | 页面版式、标题层级和段落样式 |
| PDF | [pdf-template-prompt](skills/pdf-template-prompt/SKILL.md) | 页面尺寸、版面布局和字体样式 |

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

每个模板得到一条可复制的提示词，批量处理时按上传顺序返回。四个组件的提示词均固定为三段，依次说明模板用途、以原件为底稿的修改范围和可编辑字段。

第三段列出用户可改的字段，每个字段列一次。月份、数量和阈值等带上已核实的实际值，短枚举或规则映射作为一项配置。名单和明细只列名称与必要字段。没有可靠值的可编辑字段只列名称。用单反引号标出实际值，例如「统计月份为 `2026年9月`，预警阈值为 `超过3天`。」

演示模板先按使用价值筛选，第三段最多展示 10 个字段。四个组件均从整条提示词中省略敏感个人信息及其填写字段，组织、日期、统计口径等业务信息可正常展示。

手动试跑时，上传同类模板，再把对应 `SKILL.md` 标题下的正文粘贴到会话。执行「做同款」时，将生成的提示词和对应的模板原件一起发送给 Agent。

上线前先只用「模板 + 预置提示词」试跑，核对提示词是否说清用途和可调整字段，并打开首轮文件，检查其是否基于原件且保留原有内容、空白、样式和功能。再只改一个行内值或提供一组部分更新的材料，确认变化应用到对应位置，其他内容、空白、结构、样式和功能按模板保留。两种情况都不应把填写提示写进成品。
