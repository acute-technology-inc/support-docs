# 触发介绍

触发决定分析仪何时开始采集。条件是在硬件里以并行方式判断的，所以跟得上总线的速度。每一份有 **Trigger & settings** 段落的协议说明，底层都建立在本章描述的这套机制上。

本章涵盖：

- [协议触发](https://acute-technology-inc.github.io/support-docs/zh/trigger/introduction/protocol-trigger/index.md)：前置触发、后置触发、触发延迟、Pass Count，以及如何从工具栏选择条件。
- [Parallel Clause Trigger](https://acute-technology-inc.github.io/support-docs/zh/trigger/introduction/parallel-clause-trigger/index.md)：同时比对数个互相独立的条件。
- [Clause Trigger](https://acute-technology-inc.github.io/support-docs/zh/trigger/introduction/clause-trigger/index.md)：一连串的状态，每个状态在自己的条件成立时往下走。

所有协议触发页共用的惯例请见[触发设置参考](https://acute-technology-inc.github.io/support-docs/zh/trigger/settings/index.md)。哪些协议可以触发请见[触发支持](https://acute-technology-inc.github.io/support-docs/zh/trigger/index.md)。
