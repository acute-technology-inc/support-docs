# 觸發介紹

觸發決定分析儀何時開始擷取。條件是在硬體裡以並行方式判斷的，所以跟得上匯流排的速度。每一份有 **Trigger & settings** 段落的協定說明，底層都建立在本章描述的這套機制上。

本章涵蓋：

- [協定觸發](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/introduction/protocol-trigger/index.md)：前置觸發、後置觸發、觸發延遲、Pass Count，以及如何從工具列選擇條件。
- [Parallel Clause Trigger](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/introduction/parallel-clause-trigger/index.md)：同時比對數個互相獨立的條件。
- [Clause Trigger](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/introduction/clause-trigger/index.md)：一連串的狀態，每個狀態在自己的條件成立時往下走。

所有協定觸發頁共用的慣例請見[觸發設定參考](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/settings/index.md)。哪些協定可以觸發請見[觸發支援](https://acute-technology-inc.github.io/support-docs/zh-TW/trigger/index.md)。
