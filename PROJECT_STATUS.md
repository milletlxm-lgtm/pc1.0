# PROJECT_STATUS.md

## 当前项目

项目名称：PC规范-1.0 Copy  
Figma 文件：https://www.figma.com/design/3jLA6QJj9LwYrexKVP3bAv/PC%E8%A7%84%E8%8C%83-1.0--Copy-

---

## 已完成基础工作

1. Basic 已新增：
   - Neutral-dark 1-10
   - White 0%-100%
   - Black 24%-60%

2. Token 双 Mode 已完成：
   - Token 集合已有 Light / Dark
   - Light 保持原 alias
   - Dark 已按映射引用新增 Basic
   - fill填充 / line线条 / text文字 / Icon图标 共 25 个映射成功

---

## Button 当前状态

组件集：按钮页 / Button 按钮  
组件集 ID：3691:24664  
备份位置：Backup / Button 按钮 / 迁移前  
备份 ID：6164:59432

### Button 第一轮颜色清理

已完成：

- fills：3990 / 3990 已绑定变量
- strokes：1139 / 1140 已绑定变量
- 剩余 1 个 stroke #7B61FF 是组件集外框标识，可忽略
- 外部颜色样式：0
- 直接色值基本清完
- 外部 textStyle：1520 个，暂缓处理

### Button primary text / icon 修复

已完成：

- 新增 `button按钮/primary主按钮/text文字色`
- 新增 `button按钮/primary主按钮/icon图标色`
- 两个变量 Light / Dark 都 alias 到 `基础 basic/White 100%`
- primary 文本替换数量：72
- primary icon 替换数量：63
- primary icon 不再使用 `fill填充/1-白色`
- 未修改 Basic
- 未处理 textStyle
- 未影响页面引用

### Button disabled 禁用态修复

已完成：

- 新增 `button按钮/disabled禁用/bg背景色`
- Light / Dark alias：`Token/fill填充/2-浅、禁用`

- 新增 `button按钮/disabled禁用/text文字色`
- Light / Dark alias：`Token/text文字/2-置灰信息`

- 新增 `button按钮/disabled禁用/icon图标色`
- Light / Dark alias：`Token/text文字/2-置灰信息`

- 新增 `button按钮/disabled禁用/border描边色`
- Light / Dark alias：`Token/line 线条/3-深、悬浮`

替换结果：

- disabled 背景替换数量：252
- disabled 文本替换数量：384
- disabled icon 替换数量：288
- disabled border 替换数量：299
- disabled icon 不再使用 `fill填充/1-白色`
- disabled icon/text 不一致已清零
- disabled 弱层级问题从 285 降到 0
- disabled 低对比数量从 525 降到 324
- 未修改 Basic
- 未处理 textStyle
- 未影响页面引用

### Button outline primary hover / active 修复

已完成：

- 新增 outline primary text / icon / border Button Token
- 当前 Light / Dark alias 已按色阶规则纠正为 `基础 basic/Brand 5`

替换结果：

- outline primary text 替换数量：48
- outline primary icon 替换数量：36
- outline primary border 替换数量：60
- 本范围内低对比降为 0
- icon/text 同层级一致
- 未修改 Basic
- 未处理 textStyle
- 未影响页面引用

### Button ghost primary hover / active 修复

已完成：

- 新增 `button按钮/ghost幽灵按钮/primary主状态/text文字色`
- 新增 `button按钮/ghost幽灵按钮/primary主状态/icon图标色`
- 新增 `button按钮/ghost幽灵按钮/primary主状态/bg悬浮背景色`
- ghost primary text / icon 当前 Light / Dark alias 已按色阶规则纠正为 `基础 basic/Brand 5`
- ghost primary bg Light / Dark alias：`基础 basic/Brand 1`

替换结果：

- ghost primary text 替换数量：48
- ghost primary icon 替换数量：36
- ghost primary bg 替换数量：60
- 复查时目标范围内 Basic Brand 5 / 6 / 7 直接绑定为 0
- 未修改 Basic
- 未处理 textStyle
- 未影响页面引用

### Button dash primary hover / active 修复

已完成：

- 新增 `button按钮/dash虚边按钮/primary主状态/text文字色`
- 新增 `button按钮/dash虚边按钮/primary主状态/icon图标色`
- 新增 `button按钮/dash虚边按钮/primary主状态/border虚线色`
- 当前 Light / Dark alias 已按色阶规则纠正为 `基础 basic/Brand 5`

替换结果：

- dash primary text 替换数量：48
- dash primary icon 替换数量：36
- dash primary border 替换数量：60
- 复查时目标范围内 Basic Brand 5 / 6 / 7 直接绑定为 0
- 未修改 fill
- 未修改 Basic
- 未处理 textStyle
- 未影响页面引用

### Button outline danger hover text / icon 一致性修复

已完成：

- 新增 `button按钮/outline描边按钮/danger危险状态/text文字色`
- 新增 `button按钮/outline描边按钮/danger危险状态/icon图标色`
- 当前 Light / Dark alias 已按色阶规则纠正为 `基础 basic/Red 5`

替换结果：

- outline danger hover text 替换数量：24
- outline danger hover icon 替换数量：18
- 未修改 border
- 未修改 fill
- Red 6 text / Red 2 icon 不一致已清零
- 未修改 Basic
- 未处理 textStyle
- 未影响页面引用

### Button token alias 色阶纠正

本轮发现之前部分 Button 专用 Token 使用了 Brand 6 / Brand 7、Red 6 / Red 7 作为 Light / Dark alias。已确认项目规则应以 5 作为语义基准色，且 5 不允许修改。

修正原则：

- Brand 5 是主品牌基准色，不动。
- Red 5 / Warning 5 / Success 5 是语义基准色，不动。
- Button 组件 Token 不得擅自跳到 6 / 7。
- 如 Dark 对比不足，后续通过 Basic 1-4、6-10 色阶校准解决，而不是修改 5 或组件 Token。

已纠正的 Button Token：

- outline primary text / icon / border：Light / Dark → `基础 basic/Brand 5`
- ghost primary text / icon：Light / Dark → `基础 basic/Brand 5`
- dash primary text / icon / border：Light / Dark → `基础 basic/Brand 5`
- outline danger text / icon：Light / Dark → `基础 basic/Red 5`

### Button 阶段性轻量复查

本轮因账号额度较低，未继续执行 Figma 全量深扫，仅基于已完成修复结果和已读取的阶段性数据整理。

已读取到的分块统计：

- Button 组件集直接子组件总数：1920
- 已完成只读分块：0-480、480-960
- 分块 0-480：
  - fills：1108，总绑定 1105，未绑定 3
  - strokes：342，总绑定 342，未绑定 0
  - 未绑定 fill 样本为 `Plus` 图标白色填充
  - textStyle：480 个文本节点，465 个外部或未知 textStyle
- 分块 480-960：
  - fills：890，总绑定 890，未绑定 0
  - strokes：330，总绑定 330，未绑定 0
  - textStyle：272 个文本节点，271 个外部或未知 textStyle

注意：

- 本轮未完成 Button 全量 1920 个子组件深扫。
- 之前完整统计仍以“fills 3990 / 3990 已绑定变量、strokes 1139 / 1140 已绑定变量、剩余 1 个 stroke #7B61FF 可忽略”为阶段性基线。
- 本轮未发现需要立即写入的 P0 阻断，但 Dark 下 Brand 5 / Red 5 对比风险需要后续 Basic 色阶只读审计评估。

### Button P0 阻断轻量复查结果

Button P0 阻断轻量复查已完成。

结论：

- 只复查 Button 组件集 `3691:24664`。
- 未扫描设计图。
- 未进入表格。
- 未修改任何内容。
- primary 无 P0。
- disabled 无 P0。
- outline primary hover / active 无 P0。
- ghost primary hover / active 无 P0。
- dash primary hover / active 无 P0。
- outline danger hover 无 P0。
- 直接色值 P0 为 0。
- 未发现违反 Brand 5 / Red 5 锚点规则的 Button Token。
- 未写入 Figma。
- 未修改 Basic / Token / 组件。
- 未处理 textStyle。

当前阶段结论：

- Button 可以阶段性收口。
- 结论为：主要小步修复已完成 + 暂无已确认 P0 + 剩余 P1/P2 风险记录。
- 不等同于完整最终验收通过。

---

## Button 剩余事项

待处理：

1. Brand 5 / Red 5 在 Dark 下可能存在对比风险，只记录，不跳到 6 / 7。
2. ghost primary bg 使用 Brand 1，Dark 下状态层级需要后续视觉确认。
3. 其他 Basic Brand / Red 直接绑定残留，属于 P1 后续清理，需只读审计后再决定。
4. Button 外部 textStyle / typography / 非颜色切换问题暂缓。

下一步建议：

进入「设计图 / ⭐️数据治理 / 数据治理 / Main Content」来源与换绑路径判断。先只读判断，不写入，不直接迁移表格，不直接替换按钮。

---

## 表格当前状态

### 表格页结构审计已完成

结论：

1. 「表格」页顶层对象大多是普通 Frame，组件集和组件在 Frame 内部。
2. 表格页存在大量直接色值、外部 color style、外部 textStyle、外部组件引用。
3. 表格内混有：
   - 当前 Button 组件
   - 旧 button
   - Button(FRAME) 假按钮
   - 图标按钮
   - radio / 筛选控件
4. 不能根据表格页名称判断新版 / 旧版 / 真实使用。
5. 最终迁移优先级必须以「设计图」真实引用为准。

### 表格页样式风险

已知统计：

- fills 总数：22136
- fills 已绑定变量：3585
- fills 直接色值：18551
- strokes 总数：12661
- strokes 已绑定变量：1824
- strokes 直接色值：10837
- 外部 color style 引用：28600，其中外部引用 27552
- 外部 textStyle 引用：7404，其中外部引用 7363
- 外部组件引用：抽样 1800 个实例中发现 566 个
- Basic 绑定：2500
- Token 绑定：7877

### 设计图真实引用扫描阶段性结果

任务 3 因额度原因已中途停止，只形成阶段性结果。

已深扫：

- ⭐️资源管理

已发现：

- `资源管理-资源分配-弹窗` 中存在真实业务表格 / 列表结构
- 该结构更像普通 Frame 拼出来的表格 / 列表
- 行操作区包含 `PencilSimpleLine`、`Trash/Weight7` 等 icon，不是当前 Button 组件
- 发现名称为 `Button 按钮` 的实例，但 componentSet ID 未完全确认
- 本轮账号额度较低，未继续执行表格 Figma 扫描；表格任务 3-1 状态无新增写入、无新增迁移。

未深扫：

- ⭐️上传节点
- ⭐️空间管理
- ⭐️项目管理
- ⭐️代码仓库
- 业务罗盘
- ⭐️工程标注
- ✈️代码编辑器
- 智能问库
- ⭐️知识库
- ⭐️系统管理
- ⭐️本体
- 血缘图
- ⭐️数据治理
- ⭐️首页

---

## 后续表格策略

表格后续只做分区扫描，不要全量扫。

优先顺序：

1. ⭐️本体
2. ⭐️数据治理
3. ⭐️资源管理补扫
4. ⭐️首页
5. ⭐️项目管理
6. 其他 section

每次只扫 1-2 个 section。

---

## 当前禁止事项

1. 不要修改 Basic。
2. 不要删除变量。
3. 不要处理 Button textStyle。
4. 不要全量迁移表格。
5. 不要按名字判断表格新旧。
6. 不要替换表格内按钮，除非后续单独小步确认。
7. 不要 detach 实例。
8. 不要修改页面引用。
9. 不要重建组件。
10. 不要同时执行多个写入任务。

---

## 2026-05-09 本地交接文件更新

本次仅完成当前项目根目录交接文件整理：

1. 已创建并写入 `AGENTS.md`。
2. 已创建并写入 `PROJECT_STATUS.md`。
3. 已确认两个交接文件均已写入完成。
4. 本次未修改 `src`。
5. 本次未执行 Figma 操作。
6. 本次未删除任何文件。

当前交接文件已可作为后续任务恢复上下文使用。
