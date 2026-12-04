# 写作技能

用于撰写中文非虚构书籍章节的三个独立技能。按题材选择；各技能目录内的 `SKILL.md` 可单独使用。

| 技能 | 适用场景 | 重点 | 入口 |
| --- | --- | --- | --- |
| 数字作家叶永烈 | 科学家、经济学家、投资家等人物传记 | 以具体事件、行动和选择推进叙述，解释必要背景，保留事实与不确定性 | [digital-biographer-ye-yonglie](digital-biographer-ye-yonglie/SKILL.md) |
| 创业类书籍写作 | 创业故事、经营案例、管理与决策章节 | 写清困境、经营机制、选择、代价与有依据的建议 | [startup-book-writing](startup-book-writing/SKILL.md) |
| 技术类书籍写作 | 软件原理、系统设计、工程实践等技术章节 | 以连续中文论述展开工程判断与方案取舍，代码按需辅助 | [technical-book-writing](technical-book-writing/SKILL.md) |

## 使用

将对应目录安装到支持技能的写作工具中，或将 `SKILL.md` 作为写作指导提供给模型。提供主题、读者、篇幅和已有资料。

在 Codex 中安装后，可用以下名称调用：

- `$digital-biographer-ye-yonglie`
- `$startup-book-writing`
- `$technical-book-writing`

例如：使用 `$technical-book-writing`，根据提供的材料写一节“服务重启为什么不等于业务恢复”，读者为有编程基础的后端工程师，约1500字。

这些技能提炼的是可迁移的写作方法，并不复刻参考作者的个人口吻。写作时仍需核对事实、资料来源和适用条件。源码书籍、EPUB与实验原文不包含在本目录中。
