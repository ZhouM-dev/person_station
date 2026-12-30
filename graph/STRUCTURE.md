# Graph Studio · 结构索引

> 本文件是**开发用索引**（非用户手册，用户手册见 `MANUAL.md`）。
> 用途：快速定位改动区段，避免每次通读全文件。
> **行号快照日期：2026-08-19**（触摸模式连续输入节点编号加入，函数行号较上一快照有偏移，定位请以 grep 为准）。

---

## 一、项目固定约定（缓存前缀）

- **项目**：个人工作站 `person_station` 中的 Graph Studio（图数据可视化工具，纯前端）。
- **两个版本**：
  - `index.html` — 桌面版，`<link styles.css>` + `<script src="app.js">`，非单文件。
  - `mobile.html` — 移动版，**单文件全内联**（CSS 10–720，HTML 722–~990，JS ~990–5904）。
- **改动双同步**：`app.js` 与 `mobile.html` 内联 JS 是**同一套代码副本**，功能改动几乎总需两处同步（mobile 行号≠app 行号，以 grep 为准）。
- **数据模型**（2026-08-17 起，2026-08-18 加 `weight` 点权）：
  - `node = { id: uid(唯一, 内部定位), label: 编号(可重复, 显示用), x, y, weight(点权, 可 null) }`
  - `edge = { source: uid, target: uid, weight }`
  - 布局/选择/拖拽/删除用 `id`(uid)；显示/导出/比较用 `label`。
  - `nodeLabelOf(uid)` 取显示编号；`compareNodeUids(a,b)` 按 label 排序 uid。
- **近期行为约定**：
  - 2026-12-30 删除工具 #deleteTool 分为 select（点删和长按框选）与 eraser（按下、移动、松手调用 eraseStrokesAlong）。橡皮擦按 pointerId 跟踪，一次手势首次命中记录一次撤销，finishDeleteGesture 跳过框选提交。
  - 2026-12-30 画笔工具（brush）保持等宽圆头圆角描边（`.canvas-stroke.brush-stroke`，CSS 默认 2.8px，略细于直线/箭头的 3.5px），拖动轨迹由 `continueBrushStroke` 读取合并指针事件采样，并用 `buildSmoothBrushPath` 的二次贝塞尔中点平滑生成 `d`，替代逐段折线；`state.brushPoints` 在取消、恢复快照、切换模式和抬笔时清空。新增「画笔粗细」滑块 `#brushWidth`（1–12px，步进 0.2，默认 2.8；输出 `#brushWidthValue`）：`clampBrushWidth/currentBrushWidth/syncBrushWidthUI` 负责取值与 UI，`beginCanvasAction` 把当时线宽写入新笔迹的行内 `style.strokeWidth`（只影响之后新画的笔迹，旧笔迹与撤销快照保持原宽）；`saveSettings/restoreSettings` 读写 `brushWidth`。两版同步，未改动圈选/删除等既有逻辑。
  - 2026-12-30 表格绘制功能**暂时关闭**（代码保留）：HTML 删除 `#canvasTool` 的 `table` 选项、收起态 `data-value="table"` 快捷按钮及快捷键提示中的 G / Ctrl+Enter 项，`#tableSettings` 加 `hidden` 属性；脚本恢复设置时不再接受 `canvasTool: "table"`（旧设置回退到默认画笔），键盘 `toolShortcuts` 去掉 `g`，其余表格实现（`beginCanvasAction` 的 table 分支、`table*` 状态/函数、`#tableSettings` 内输入与样式）原样保留。恢复时还原上述 HTML 项并把 `g: "table"` 加回 `toolShortcuts`、`restoreSettings` 白名单加回 `"table"`。
  - 2026-12-30 触摸模式节点/边选中**跨模式保持**：`setMode` 不再清空 `boxSelectedNodeIds` / `selectedEdges` / `.graph-node.selected`，改为调用 `syncTouchSelectionClasses()` 按 `state.selectedNode`、`boxSelectedNodeIds`、`selectedEdges` 重新同步高亮（同时清掉绘制模式残留的 `edgeStart` 高亮）；状态栏在模式提示后追加「已保留选择：n 个节点 · m 条边」（`touchSelectionCounts`）。桌面版触摸模式下单击空白由 `finishCanvasSelectionInteraction` 改为保留框选并提示「已保留选择」。`cancelMobileNodeSelection` 被通用 `clearTouchSelection` 取代：Esc 键与收起侧栏「退出」按钮统一调用它清除节点/边选中（含 `selectedNode`、`boxSelectedNodeIds`、`selectedEdges`、`edgeStart`、待处理选择），再 `setMode("touch")`；两版同步。
  - 2026-12-30 再次单击已选节点取消选中，同时保留原双击多选：桌面触摸模式节点按下时先按原逻辑检查 `lastTouchNodeTap`（同节点 500ms 内再次按下 → `selectComponentOfNode` 选中连通块/子树并返回）；非双击时记录 `state.nodeSelectionClick = { nodeId, wasSingleSelected, wasBoxSelected }`（已选中节点不立即改变选中态，保留拖动能力），抬起时若未移动（`!moved && pointerup`）调用 `cancelSelectedNodeOnClick` 移除单选的 `.selected` / `selectedNode` 或将节点移出 `boxSelectedNodeIds`，`cancelPointerInteraction` 与 `endPointer` 清理该状态；取消选中时清除 `lastTouchNodeTap`，避免取消后立刻再点被误判为双击。边仍是 `toggleEdgeSelection` 单击切换；移动版保持原 `mobileNodeSelectionPending` 计时：普通再次单击 `toggleNodeBoxSelection` 取消，快速双击选中连通块/子树。`canvasWrap` 的 `dblclick` 事件只负责 draw 模式打开节点编辑。两版同步。
  - 2026-12-30 绘制模式长按空白建点连线（支持拖动预览）：`DRAW_BLANK_LONG_PRESS_MS=420`、`DRAW_BLANK_LINK_DISTANCE_LIMIT=180`（图坐标中心距）。`beginDrawCanvasInteraction` 记录 `state.drawCanvasPending`（含 `previewPoint`）并启动计时；`activateDrawCanvasLongPress` 设 `previewPoint=startPoint` 并调用 `refreshDrawLinkPreview`，后者用 `nearestNodeForPoint` 取限制内最近节点、更新 `nearest/nearestDistance`，由 `renderDrawLinkPreview` 在 `#viewport` 末尾追加 `.draw-link-preview`（`<line.draw-link-preview-edge>` 虚线 + `.draw-link-preview-node` 节点轮廓 + `.draw-link-preview-label` 下一个节点编号），`drawLinkPreviewStatus` 生成状态栏提示。超时生效后 `updateDrawCanvasInteraction` 在指针移动时更新 `previewPoint = toGraphPoint(event)` 并调用 `refreshDrawLinkPreview`：预览节点/编号/虚线实时移动重算，最近节点可随拖动切换，拖出限制虚线消失、拖回恢复。松手时 `finishDrawCanvasInteraction` 移除预览，按最终指针位置重新取最近节点，再 `addNodeAt(finalPoint, {fromLongPress:true, connectTo:最近节点})` 一次性创建节点与边并只压入一次撤销快照；超距时 `connectTo=null` 只建节点。超时前移动超过阈值仍取消计时并转为平移；`pointercancel`/模式切换通过 `cancelDrawCanvasPending` 清理计时与预览。两版同步，样式含浅色主题覆盖。
  - 2026-12-30 删除模式长按框选批量删除（取代旧的长按清扫笔迹 / 删除模式移动节点）：`state.deleteBoxSelection` 保存已提交选区（`rect` 在 `#viewport`、`bounds` 图坐标、`nodeIds`、`strokes`），`state.deleteBoxPreview` 保存在拖框选。`beginDeleteGesture` 420ms 后创建 `.delete-box-rect` 并进入框选；指针移动由 `updateDeleteBoxPreview` → `deleteBoxBounds`/`setDeleteBoxRect` 更新矩形，`collectDeleteBoxItems` 收集中心在框内的节点和采样点落在框内的 `.canvas-stroke`，`applyDeleteBoxHighlight` 加 `.delete-box-selected`（先 `getDrawingMarkup()` 缓存干净 markup，防止高亮 class 混入撤销快照）；松开 `commitDeleteBoxPreview` 保留选区并提示「已选中 n 个节点、m 条笔迹 · 再次点击选中区域一次性删除」，空选区直接清理。删除模式 pointerdown 先判断 `pointInDeleteBox`：点在选区内则 `deleteDeleteBoxSelection` 一次性移除节点、相关连边和笔迹并只压入一次撤销快照；点选区外则 `clearDeleteBoxSelection` 后走原短按单删/新长按框选流程。`cancelPointerInteraction` 开头调用 `clearDeleteBoxSelection`，Esc/切模式/撤销恢复都会清选区；`finishDeleteGesture` 负责提交或 `cancelDeleteBoxPreview`。旧 `eraseStrokesAlong/eraseStrokesAt/distanceToStroke` 与 `.stroke-sweep-active` 样式保留但不再调用。两版同步，样式含浅色主题覆盖。
  - 2026-12-30 调色盘保存自定义颜色：HTML 调色盘内新增 `#savedColors` / `#savedColorList`（「我的颜色」区域，空时 hidden）；`state.savedColors` 通过 `saveSettings/restoreSettings` 读写为 `savedColors`（桌面 `graph-studio-settings` / 移动 `graph-studio-mobile-settings`），`toolColors` 仍按工具记忆当前色。`normalizeHexColor` 校验颜色、`renderSavedColors` 生成 `.saved-color-swatch` 动态色块并同步选中高亮、`rememberSavedColor` 在 `#brushColor` 的 `change` 时把非基础色去重插到最前并截断到 `MAX_SAVED_COLORS=12`（`BASE_COLOR_SWATCHES` 为六个基础色，不重复写入）、`collectSavedColors` 在恢复时过滤非法/基础/重复值并合并旧缓存 `toolColors` 中的自定义色；`syncActiveToolColorUI` 改为遍历 `elements.colorPalette` 下全部 `.color-swatch`，点击动态色块通过 `setActiveToolColor` 选用。CSS 新增 `.saved-colors` / `.saved-color-list` 及浅色、窄屏适配。两版同步。
  - 2026-12-30 工具专属左侧设置：`#brushWidthRow` / `#textSizeRow` 默认 `hidden`，`updateCanvasToolUI` 按 `state.mode === "canvas"` 且当前 `#canvasTool` 值切换显示（`brush` 显示画笔粗细，`text` 显示文字大小，`line`/`arrow` 及其他模式两者均隐藏）；CSS 加 `.brush-width-row[hidden] { display: none; }`。文字大小常量 `CANVAS_TEXT_SIZE_DEFAULT=16`、`MIN=8`、`MAX=72`、`STEP=1`；`clampCanvasTextSize` / `currentCanvasTextSize` / `syncTextSizeUI` 管理 `#canvasTextSize` 与 `#textSizeValue`，`saveSettings/restoreSettings` 读写 `canvasTextSize`（桌面/移动各自设置键）。`insertTextAt` 给新 `.canvas-text-editor` 写入 `style.fontSize = 当前字号`；`state.activeTextEditor` 由 `insertTextAt` 与 `focusin` 维护，`applyTextSizeToActiveEditor` 在滑块 input/change 时即时改当前文字字号并 `resizeCanvasTextEditor`；对已有文字在首次调整时捕获 `state.textSizeEditSnapshot`，change 时 `pushUndoSnapshot`（新插入尚未提交的待定文字不记独立快照）；切离 canvas / 切到非 text 工具、`restoreSnapshot` 会清理 `activeTextEditor` 与 `textSizeEditSnapshot`。两版同步。
  - 2026-12-30 随机图更趋于随机：`buildFixedLengthRandomGraph` 内 `findPlacement` 不再按中心距离评分，而是从所有可用生长点等概率随机选取（`maxChildren` 只限制父节点已分配子树数量，候选为空时用任意边界空位 + 仍有容量的随机父节点兜底，保证节点数）；普通图/DAG 先随机生长连通生成树，`addRandomDirectionPair` 为普通图随机边方向、DAG 强制低序号→高序号；自动模式从所有非树节点对中洗牌并随机抽取随机数量 `1..floor(n*(0.25..0.60))` 的额外边形成更不规则的环（`edgeCount` 自定义分支保持精确边数并从全节点对随机无放回抽取）；节点在 `latticePoint` 基础上随机镜像、随机旋转 `0..2π` 并叠加每轴 ±0.16×`generatedEdgeLength` 抖动，保留 `latticeQ/latticeR` 使 `organizeGraphOnLattice` 仍可整理回网格。树：多叉树 `maxChildren` 随机 3–5，二叉树固定 2，边方向保持父→子、`binarySide` 规则不变。`generateRandomGraph` 状态栏改为「…· 随机拓扑与随机布局」，不再显示固定边长；类型循环、自定义边数校验、`nextGraphKind/nextTreeKind` 推进规则保持不变。两版同步，无头 Chrome 批量验证 120+ 次生成全部约束通过。
  - 2026-12-30 整理防重合（已撤销边权标签避让）：`organizeGraphOnLattice` 末尾调用 `optimizeGraphLatticeLayout`。`segmentLayoutRelation` 判断两线段共线重叠长度与内部交叉；`evaluateLatticeLayoutCost` 计算总代价（共线重叠长度×140 + 边穿节点数×110 + 交叉数×28 + 边长超额×1.5）；`collectLatticeRepairSwaps` 收集重叠/交叉边端点互换、边穿过节点时问题节点与端点互换，以及问题节点与附近节点（≤20 节点可与任意节点、更大图取轴向距离≤2）互换；`optimizeGraphLatticeLayout` 每轮选择使总代价最低的交换（最多 80/45/24 轮、候选上限 240/150/70），在保持网格单元不重复的前提下降低边重合/穿节点/交叉。边权文字已恢复原逻辑：仅由 `positionEdgeLabel` 放在边中点（或多重边各自曲线的中点、自环上方/下方），不再做碰撞避让/到处偏移。两版同步；无头 Chrome 测试随机图整理后共线重叠归零。
  - 2026-11-27 表格预览在 `continueCanvasAction` 用同一行列计算更新网格和尺寸文字。`finishPendingTableSelection` 用短按记录区分全选内容和双击定位光标，兼容指针捕获下的鼠标及触摸。
  - 2026-11-08 mobile.html 移除右侧镜像 CSS，复用左侧栏基础布局（宽屏网格、窄屏左抽屉/收起入口、箭头及顶栏留白），保留移动端专用设置和视口补偿逻辑。
  - 2026-09-30 两版新增 `#randomEdgeCount`，留空自动；`buildFixedLengthRandomGraph(count, type, treeKind, edgeCount = null)` 在自定义时从全部节点对无放回抽样，精确边数且 DAG 维持索引递增方向。自定义图允许不连通和非等长边，范围 0..n(n−1)/2；生成前校验，树忽略并禁用输入。saveSettings/restoreSettings 保存恢复边数，支持 Enter。
  - 2026-09-05 输入数据 `draw` 解析成功后无条件执行一次整理：森林调用 `organizeTreeForest(false)`，普通图调用 `organizeGraphOnLattice` 后渲染；不通过 `organizeLayout` 切换开关，不额外记录撤销快照，保留原有开关 UI 适用性规则。
  - 2026-09-05 生成二叉树保存 `graph.treeKind = "binary"` 和子节点 `binarySide`；`centeredTreeXPositions` 为单子节点补空槽，确保左右偏移且重新整理稳定。`organizeAsTree` 的长链蛇形布局跳过生成的二叉树；复制节点保留 binarySide，JSON 撤销快照保留元数据。普通文本导出不保存这些布局属性。
  - 2026-09-05 生成类型合并为普通图 / 树（两版同步）。`state.nextGraphKind` 在普通图成功生成后内部交替 graph/dag，每次打开页面从 graph 开始，不改变菜单或有向开关；树保持原循环。`buildFixedLengthRandomGraph` 复用普通图网格布局，DAG 边从低索引指向高索引保证无环，支持 1–100 点。点权 `.node-weight` 深色主题为 #5eead4，浅色为 #0f766e。下方旧行号快照以函数名搜索定位为准。
  - 点权：节点可选数值属性，输入格式 `label:weight`（单列冒号）或首行 `n m` + 第二行 n 个点权值（点权行，`parseGraph` 的 `nodeWeightValues`）+ 第三行起边；「显示点权」开关 `#nodeWeightInput`（默认开）控制节点下方 `.node-weight` 小字；导出时全部节点带点权则输出点权行格式（`updateDataInput` 的 `allWeighted`/`weightLine`）；双击节点（绘制模式）打开「编辑节点」对话框 `#nodeIdDialog` 可同时改编号与点权（`#nodeWeightEdit`）；随机生成与绘制建节点自动带点权（1–10，绘制按「图内已有带点权节点则新节点带权」规则）。
  - mobile 独有：双指同时点击（快速且无缩放移动）触发撤销（`finishPinchZoom` 里 `wasTwoFingerTap` 判断，仅 mobile.html，app.js 不同步）。
  - 「返回主页」按钮：侧栏底部（`.home-link`），带文字，指向 `../`。
  - 侧栏收起：`toggleSidebar` 通过 `preserveViewportAroundLayoutChange` 补偿画布左上角变化，不再自动 `fitGraph`；`.app-shell` 无列宽过渡，避免视口缩放和抖动。
  - 「清除」按钮：任何模式下始终显示（`.brush-tools` 不再整体隐藏，只隐藏 select/.color-palette）；若有圈选笔迹则只清圈选笔迹，若有多选节点则删多选节点，二者同时存在时圈选笔迹优先；无选择时保留原单击清画布、双击清全部。桌面版 `Del` 等价点击清除。
  - 表格：单元格宽/高/字号三设置；拖拽绘制实时预览网格；松手按单元格尺寸自动算行列。
  - 节点重编号：允许重复（对话框放开「编号已存在」校验）；保存时用 uid 定位当前节点，重复 label 不会联动修改；触摸模式选中单点可连续输入当前模式字符改编号（如 `1`+`0`+`0` => `100`），数字图只接收数字、字母图只接收字母，刚选中 `1` 输入 `A` 当前连通块转字母，刚选中 `A` 输入 `1` 当前连通块转数字；模式切换按所在连通块内旧 label 分组映射，保留重复编号关系；输入数据仍默认去重。
  - 双击选择与复制：`nodeDoubleClickSelection` 按所在连通块判断树，普通图选整块，树沿已整理根（无布局取最上方、同高最左节点）选当前节点及后代；`selectComponentOfNode` 应用选择。右上角 `#duplicateBtn` 复制选中节点及内部边（`duplicateSelectedComponent`，编号与原块相同，新副本被选中）。两版同步，按 uid 遍历以支持重复编号。
- **协作协议**：我是 `graph` 执行者，只改 `person_station/graph/` 及本人汇报文件；每轮只认领一个任务。

---

## 二、index.html（桌面版，~298 行）

| 锚点 | 行号 | 说明 |
|---|---|---|
| 移动跳转 script | 11–16 | UA/宽度检测跳 mobile.html |
| `<aside class="sidebar">` | 20 | |
| `.brand` | 21–32 | logo+标题；`#sidebarToggle`(29) |
| `.collapsed-shortcuts` | 34–51 | 收起态快捷按钮 |
| `.editor-section` | 53–66 | `#exampleBtn`(59), `#dataInput`(61) |
| `.settings-section` | 68–108 | `#directedInput`(76), `#weightInput`(84), `#mobilePenOnlyInput`(92), `#rootInput`(104), `#organizeBtn`(105) |
| `.shortcuts-section` | 110–128 | 快捷键说明 |
| `.home-link` | 130–133 | 返回主页 |
| `.workspace-header` | 137–222 | `#graphStatus`(140), `.mode-switch`(142), `#brushTools`(163), `#canvasTool`(164), `#colorPalette`(171), `#colorPaletteToggle`(172), `#brushColor`(183), `#clearDrawingBtn`(187), `#tableSettings`(188), `#tableCellWidth/Height/FontSize`(189–191), `.header-actions`(196), `#undoBtn`(197), `#redoBtn`(200), `#themeToggle`(203), `.top-random`(207), `#randomNodeCount`(209), `#randomType`(210), `#randomBtn`(214), `.toolbar`(216), `#zoomOutBtn`(217), `#zoomLabel`(218), `#zoomInBtn`(219), `#fitBtn`(221) |
| `#canvasWrap` | 228–257 | `#graphCanvas`(229), `#viewport`(238), 图层 `#guidesLayer/#edgesLayer/#labelsLayer/#nodesLayer/#drawingLayer`(239–243), `#emptyState`(246), `#errorToast`(257) |
| footer | 261–263 | `#selectionInfo`(262), `#graphCount`(263) |
| 对话框 | 268–295 | `#edgeWeightDialog`(268), `#edgeWeightInput`(276), `#nodeIdDialog`(284), `#nodeIdInput`(292) |
| `<script src="app.js">` | 296 | |

## 三、styles.css（桌面版样式，~730 行）

| 区段 | 行号 |
|---|---|
| `:root` 变量 | 1–44 |
| 侧栏 `.sidebar/.brand/.brand-mark/.sidebar-toggle/.home-link/.collapsed-shortcuts` | 45–91 |
| 输入/设置 `.editor-section/.settings-section/.toggle-row/.tree-tools/.shortcuts-section` | 92–153 |
| 顶栏 `.workspace-header/.header-actions/.theme-toggle/.undo-button/.top-random/.toolbar` | 154–171 |
| 模式/工具 `.mode-switch/.brush-tools/.color-palette/.table-settings` | 172–213 |
| 画布 `.canvas-wrap/#graphCanvas/.empty-state/.error-toast/.canvas-footer` | 214–283 |
| 边 `.graph-edge/.graph-edge-flow/.graph-edge-hit/.edge-label` | 227–260 |
| 节点 `.graph-node/.node-*/.node-selection-*/.node-label` | 261–282 |
| 笔迹/圈选/文本/表格 `.canvas-stroke/.lasso-*/.canvas-text-editor/.canvas-table-editor` | 284–326 |
| 浅色主题 `:root[data-theme="light"]` | 348–457 |
| 响应式 `@media` | 459, 469, 503, 642, 654, 685, 694, 713 |

## 四、app.js（桌面版逻辑，~4889 行）

| 区段 | 函数（行号） |
|---|---|
| 常量/elements/state | 1–165 |
| 数据解析 | `parseGraph`(167), `isIntegerToken`(238) |
| 布局/力导向 | `layoutGraph`(240), `runForceLayout`(263), `resolveNodeOverlaps`(309), `resolveEdgeNodeCollisions`(360), `wrapLongChains`(415), `foldChain`(455), `buildEdgeLayouts`(493) |
| 渲染 | `renderGraph`(526), `renderLayerGuides`(583), `updateAllEdges`(601), `positionEdgeLabel`(617), `updateEdge`(640) |
| 基础工具 | `nodeRadius`(687), `svgElement`(691), `captureSnapshot`(742), `pushUndoSnapshot`(783), `readLocalJSON`(760) |
| 内容编辑/撤销 | `beginContentEditSession`(791), `commitContentEditSession`(799), `cancelPointerInteraction`(818), `undoLastOperation`(924), `redoLastOperation`(932), `restoreSnapshot`(940) |
| 图绘制/清空 | `draw`(988), `clearGraph`(1030), `clearAllContent`(1062), `clearCanvasContent`(1094), `clearSelectedLassoStrokes`(1115), `clearSelectedNodes`(1133), `clearActiveSelection`(1157), `requestClearAllContent`(1163), `scheduleAutoDraw`(1192), `updateGraphCount`(1203), `updateEmptyState`(1209), `updateTransform`(1223), `zoomAt`(1231), `fitGraph`(1242) |
| 树/整理 | `organizeAsTree`(1254), `layoutPathSerpentine`(1362), `centeredTreeXPositions`(1380), `graphCenter`(1400), `organizeGraphOnLattice`(1422), `updateOrganizeToggleUI`(1545), `organizeLayout`(1562), `isTreeGraph`(1596), `isForestGraph`(1617), `treeComponents`(1639), `layoutTreeComponent`(1671), `organizeTreeForest`(1709), `setMode`(1732) |
| 工具/颜色 UI | `activeToolColorKey`(1788), `syncActiveToolColorUI`(1795), `setActiveToolColor`(1806), `updateCanvasToolUI`(1813) |
| 选择/框选 | `applyBoxSelectionClasses`(1828), `clearBoxSelection`(1839), `toggleNodeBoxSelection`(1890), `selectedNodeDragGroupFor`(1904), `selectComponentOfNode`(1917), `duplicateSelectedComponent`(1931), `activateCanvasSelection`(1971), `finishCanvasSelectionInteraction`(2043) |
| 圈选 lasso | `beginLasso`(2210)…`duplicateLassoSelection`(2352) |
| 画布工具 | `beginCanvasAction`(2498), `continueCanvasAction`(2550), `insertTextAt`(2599), `resizeCanvasTextEditor`(2621), `selectTextObject`(2689) |
| **平滑画笔** | `buildSmoothBrushPath`(2466), `continueBrushStroke`(2482), `clampBrushWidth`(1856), `currentBrushWidth`(1864), `syncBrushWidthUI`(1868) |
| **选中保持** | `touchSelectionCounts`(1877), `syncTouchSelectionClasses`(1883), `clearTouchSelection`(1910), `finishCanvasSelectionInteraction`(2148), `setMode`(1760) |
| **绘制长按建点** | `addNodeAt`(3147), `cancelDrawCanvasPending`(3358), `nearestNodeForPoint`(3367), `renderDrawLinkPreview`(3382), `drawLinkPreviewStatus`(3412), `refreshDrawLinkPreview`(3418), `activateDrawCanvasLongPress`(3426), `beginDrawCanvasInteraction`(3436), `updateDrawCanvasInteraction`(3462), `finishDrawCanvasInteraction`(3489) |
| **删除框选** | `pointInDeleteBox`(3795), `deleteBoxBounds`(3801), `setDeleteBoxRect`(3810), `collectDeleteBoxItems`(3817), `clearDeleteBoxHighlight`(3833), `applyDeleteBoxHighlight`(3840), `updateDeleteBoxPreview`(3850), `clearDeleteBoxSelection`(3863), `cancelDeleteBoxPreview`(3872), `commitDeleteBoxPreview`(3881), `deleteDeleteBoxSelection`(3896), `beginDeleteGesture`(3934), `finishDeleteGesture`(4035), `cancelPointerInteraction`(832) |
| **调色盘缓存** | `syncActiveToolColorUI`(1831), `normalizeHexColor`(1842), `renderSavedColors`(1846), `rememberSavedColor`(1868), `collectSavedColors`(1881), `setActiveToolColor`(1894), `saveSettings`(4419), `restoreSettings`(4451) |
| **工具字号设置** | `updateCanvasToolUI`(1917), `clampCanvasTextSize`(1955), `currentCanvasTextSize`(1964), `syncTextSizeUI`(1968), `applyTextSizeToActiveEditor`(1977), `insertTextAt`(2713), `saveSettings`(4476), `restoreSettings`(4509) |
| **随机生成** | `buildFixedLengthRandomGraph`(4263), `generateRandomGraph`(4429), `organizeGraphOnLattice`(1470) |
| **整理避让（边权保持中点）** | `segmentLayoutRelation`(1467), `pointToLayoutSegmentDistance`(1491), `buildLatticeSegments`(1499), `evaluateLatticeLayoutCost`(1518), `collectLatticeRepairSwaps`(1561), `optimizeGraphLatticeLayout`(1622), `organizeGraphOnLattice`(1672), `positionEdgeLabel`(682), `renderGraph`(588), `updateAllEdges`(666) |
| **表格** | `insertTableAt`(2629), `finalizePendingTableInsertion`(2668), `tableCellPosition`(2690), `clearOtherTableSelections`(2697), `activateTableSelectionDrag`(2728), `beginTableSelectionHold`(2762), `startPendingTableObjectDrag`(2778), `updateTableSelectionDrag`(2842), `focusTableCell`(2850), `orderedSelectedTableCells`(2862), `restoreTableCellSelection`(2869), `scheduleTableCellFocus`(2877), `finishTableSelectionDrag`(2892), `fillSelectedTableCells`(2912), `clampInteger`(2957) |
| 绘制/连线/删除 | `nextNodeId`(2962), `addNodeAt`(2977), `selectNodeForEdge`(3017), `handleDrawNodeTap`(3045), `beginDrawNodeHold`(3057), `updateDrawNodeHold`(3113), `finishDrawNodeHold`(3145), `beginDrawCanvasInteraction`(3167), `deleteNode`(3212), `deleteEdge`(3223), `deleteCanvasObject`(3231), `openEdgeWeightEditor`(3257), `saveEditedEdgeWeight`(3272) |
| 节点重编号 | `openNodeIdEditor`(3309), `alphabeticNodeId`(3330), `graphLabelMode`(3346), `applyNodeRelabels`(3354), `relabelGraphSequentially`(3368), `saveEditedNodeId`(3389), `relabelSelectedNodeFromInput`(3457) |
| 删除手势 | `beginDeleteGesture`(3500), `eraseStrokesAlong`(3551), `eraseStrokesAt`(3567), `distanceToStroke`(3581), `finishDeleteGesture`(3618), `commitGraphEdit`(3647) |
| 导出/比较/随机 | `updateDataInput`(3673), `nodeLabelOf`(3704), `compareNodeUids`(3708), `compareNodeIds`(3712), `latticeKey`(3722), `latticePoint`(3724), `buildFixedLengthRandomGraph`(3731), `generateRandomGraph`(3833), `randomInteger`(3869) |
| 设置/主题/移动 | `preserveViewportAroundLayoutChange`(3873), `toggleSidebar`(3886), `saveSettings`(3897), `restoreSettings`(3926), `applyTheme`(3987), `toGraphPoint`(4004), `mobilePenOnlyEnabled`(4009), `beginStylusPageDelete`(4027), `finishStylusPageDelete`(4040), `resetMobileInputState`(4053) |
| 指针/触摸事件 | `endPointer`(4387)…`isTypingTarget`(4870) |

## 五、mobile.html（移动版，~5904 行）

- 内联 CSS：`:root`(11)，`.mode-switch`(185)，`.brush-tools`(190)，`.table-settings`(208)，`.canvas-table-editor`(325)，`light`(351)，`</style>`(720)。
- HTML：`<body data-mobile-standalone>`(722)，`#dataInput`(765)，`.home-link`(834)，`.mode-switch`(846)，`#tableCellWidth`(893)。
- 内联 JS 关键锚点：`elements`(1033)，`state`(1094)，`parseGraph`(1188)，`buildEdgeLayouts`(1542)，`renderGraph`(1575)，`draw`(2005)，`clearSelectedLassoStrokes`(2132)，`clearSelectedNodes`(2150)，`requestClearAllContent`(2180)，`setMode`(2749)，`insertTableAt`(3654)，`addNodeAt`(4002)，`graphLabelMode`(4363)，`applyNodeRelabels`(4371)，`relabelGraphSequentially`(4385)，`saveEditedNodeId`(4406)，`relabelSelectedNodeFromInput`(4474)，`updateDataInput`(4690)，`nodeLabelOf`(4721)，`buildFixedLengthRandomGraph`(4748)，`generateRandomGraph`(4850)，`preserveViewportAroundLayoutChange`(4890)，`toggleSidebar`(4903)，`</script>`(5902)。

> 定位技巧：mobile.html 内联 JS 是 app.js 副本，但行号偏移随函数不同而不同；改 mobile 时先用 Grep 在该文件内找函数名拿真实行号，不要用 app.js 的行号直接套。

---

## 六、改动后维护

- 每次对本项目文件做结构性改动（新增/删除 id、函数、CSS 选择器）后，**顺手更新本文件对应行号**，保持索引有效。
- 大段插入/删除会让本文件行号整体偏移——此时对受影响区段重跑一次 Grep 更新即可，无需重读全文件。
