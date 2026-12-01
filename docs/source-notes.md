# 文件来源与版本

## 两个技能

本包收录两个技能的公开版本：

- [`explore-together`](../skills/explore-together/SKILL.md)：共同探索。
- [`research-before-create`](../skills/research-before-create/SKILL.md)：先研后创。

每个技能均包含正文 `SKILL.md`、一个参考文件、`agents/openai.yaml` 和 `assets/icon.svg`。技能正文未改动；技能内的对话范例省略了原项目名和具体会话日期。

[`skill-snapshot.json`](skill-snapshot.json) 保存每个文件的相对路径、字节数与 SHA-256，便于确认分发包的内容。它证明的是文件快照一致性，不表示在每种宿主中都已实测。

`agents/openai.yaml` 是技能的宿主元数据。公开版精简了产品标签；保留的标签不是本仓库的兼容性测试结果。完整参考文件应与 `SKILL.md` 一起分发。

## 三篇文字案例

共同探索的参考文件明确区分历史片段、摘要与新写的续接示范。保持这些标注，不将任何摘要或示范重命名为历史原始回答。

本版按用户要求，以三篇文字替代原计划的截图：登月体验的历史摘要、促成技能的用户反馈与问题记录、按两个技能新写的方法示范。全文见 [`cases/README.md`](cases/README.md)。

前两篇依据共同探索已收录的参考材料整理。[登月体验](cases/01-moonshot-conversation.md)另收录了用户提供的 GPT 回顾：三种角色的提问和 Apple 开箱动作顺序来自这份补充。案例沿用补充材料所给的月日，没有附上原始会话。第三篇的提问、追问和回答均为新写的方法演示。三篇的类型、依据和文件哈希记录于 [`evidence/cases.json`](evidence/cases.json)。

## 许可与外部参考

本仓库内容按根目录 [MIT License](../LICENSE) 分发。技能参考文件中的外部链接指向各来源的原始页面；本包没有复制这些外部网页全文，外部内容的权利归其各自权利人。

本仓库由用户与 AI 协作整理，项目名称表达维护者希望恢复的协作体验，与模型服务商没有官方隶属关系。
