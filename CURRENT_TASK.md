# CURRENT_TASK.md

## 当前正在执行的任务

进入「设计图 / ⭐️本体」分区 Light / Dark 换绑路径判断。

本任务下一步只做只读判断，不写入，不直接迁移组件，不直接替换按钮。

## 已完成

1. Button P0 阻断轻量复查已完成。
2. 本次只复查 Button 组件集 `3691:24664`。
3. 未扫描设计图。
4. 未进入表格。
5. 未修改任何内容。
6. 复查结论：
   - primary 无 P0
   - disabled 无 P0
   - outline primary hover / active 无 P0
   - ghost primary hover / active 无 P0
   - dash primary hover / active 无 P0
   - outline danger hover 无 P0
   - 直接色值 P0 为 0
   - 未发现违反 Brand 5 / Red 5 锚点规则的 Button Token
7. Button 当前阶段结论：
   - Button 可以阶段性收口
   - 结论为：主要小步修复已完成 + 暂无已确认 P0 + 剩余 P1/P2 风险记录
   - 不等同于完整最终验收通过

## 剩余 P1 / P2

1. Brand 5 / Red 5 在 Dark 下可能仍有对比风险，只记录，不跳到 6 / 7。
2. ghost primary bg 使用 Brand 1，Dark 下状态层级需要后续视觉确认。
3. Button 外部 textStyle / typography / 非颜色切换问题暂缓。

## 下一步

1. 进入「设计图 / ⭐️本体」分区做 Light / Dark 换绑路径判断。
2. 先只读判断，不写入。
3. 不直接迁移组件。
4. 不直接替换按钮。
5. 判断内容应包括：
   - 哪些问题应修源组件。
   - 哪些问题应修页面 override。
   - 哪些问题属于普通 Frame 直接换绑。
   - 哪些外部组件需要暂缓。
   - 是否存在当前 Button、旧 button、Frame 假按钮、图标按钮等不同来源。
   - 如需换绑，先输出路径和风险，不执行替换。

## 禁止事项

1. 不执行写入型 Figma 操作。
2. 不修改 Basic。
3. 不修改 Token。
4. 不新增变量。
5. 不换绑颜色。
6. 不处理 textStyle。
7. 不 detach 实例。
8. 不重建组件。
9. 不修改页面引用。
10. 不直接迁移组件。
11. 不直接替换按钮。
12. 不调整 Brand 1-10 / Red 1-10 色值。
13. 不修改 `src`。
14. 不删除文件。

## 下次继续提示词

```text
请先读取 AGENTS.md、PROJECT_STATUS.md、CURRENT_TASK.md。
从当前进度继续，不要让我重新解释前面的内容。
Button P0 阻断轻量复查已完成，无已确认 P0。
下一步不是数据治理，而是进入「设计图 / ⭐️本体」分区做 Light / Dark 换绑路径判断。
本步只读，不写入，不直接迁移组件，不直接替换按钮，不处理 textStyle。
重点判断哪些应修源组件、哪些应修页面 override、哪些是普通 Frame 直接换绑、哪些外部组件暂缓；如需换绑，先输出路径和风险。
```
