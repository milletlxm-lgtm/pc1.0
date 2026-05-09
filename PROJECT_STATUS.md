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
- Light alias：`基础 basic/Brand 6`
- Dark alias：`基础 basic/Brand 7`

替换结果：

- outline primary text 替换数量：48
- outline primary icon 替换数量：36
- outline primary border 替换数量：60
- 本范围内低对比降为 0
- icon/text 同层级一致
- 未修改 Basic
- 未处理 textStyle
- 未影响页面引用

---

## Button 剩余事项

待处理：

1. ghost primary hover / active
2. dash primary hover / active
3. outline danger hover text/icon 不一致
4. 其他 Basic Brand / Red 直接绑定残留，属于 P1 后续清理
5. Button 外部 textStyle 1520 个暂缓，不处理

下一步建议：

先做 `Button ghost primary hover / active` 小步修复。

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
