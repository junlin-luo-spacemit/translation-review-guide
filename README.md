# 技术文档审阅指南

按审阅任务选择一份指南：

- [审阅中文文档](./zh-review-workflow.md)：检查中文是否易读、步骤能否照做、技术细节是否准确。不需要英文译文。
- [核对中译英译文](./zh-en-review-workflow.md)：对照中文原文，检查英文是否完整、准确、自然。

## 编写依据

- **翻译审阅经验：**[本仓库早期的中译英审阅流程](https://github.com/junlin-luo-spacemit/translation-review-guide/blob/49c1730/zh-en-review-workflow.md)是逐段核对的起点。现行指南保留了其中的关键检查，例如不漏译限制条件，不把接口报告的状态写成已经验证的硬件行为。
- **可读性研究：** 预印本 [Why is AI-generated language so hard to understand?](https://arxiv.org/abs/2610.29162) 比较了模型和人类写作中的名词堆叠、句法依赖距离等特征。两份指南据此提醒审阅者留意难读的结构，而不是按字数判断句子好坏。
- **审阅方法的启发：**[随机比特对这项研究的解读](https://rbits.uk/2026-10-25-ai-language-comprehension-length-penalty)讨论了过度压缩的技术说明如何迫使读者回头找线索。两份指南把这个观察变成一个问题：读到哪里需要回头看？先从那里改起。
