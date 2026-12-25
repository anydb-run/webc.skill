# WebC 组件开发规范

配套规范：[JS 规范](./js.md)、[模块拆分与复用](./reuse.md)、[文档与演示](./uiDoc.md)、[三维资产与工具](./3d.md)。

## 分层与挂载

- `pkg/` 放原语与构建工具，`ui/` 放可分发模块，`site/` 只拼装；演示共用代码放 `ui/_demo/`。
- 新分组在 [proto.js](../site/proto.js) 追加编号与 `T_KEY_LI`（原编号不变），同步 [context.js](../site/entry/context.js) 与 [中文词典](../site/i18n/zh/_.nt)。
- 交互组件 `ui/<Comp>/_.js` 导出挂载函数，内嵌与弹窗共用挂载逻辑；`Box.js` 用 [boxDialog](../ui/Box/_.js) 返回业务结果，`boxOpen` 通过返回 `true`、取消或关闭返回 `false`。
- 未注册入口隐藏，单选项直接进入；实体用稳定业务 ID。同步文案与数据用 `init` 原地更新，独立状态用 `setActive` 等方法，换语言用 `$i18n` 并保留输入、焦点、选择与进度。
- 节点与事件复用 [dom](../ui/dom/_.js)，用 `$unPush`、`$un` 或 `$unRoot` 幂等清理并释放临时 URL。

## 指针输入

- 指针移动统一从 [dom/point.js](../ui/dom/point.js) 默认导入 `pointOn`：全页用 `pointOn(document, move)`，局部用 `pointOn(host, move)`；两者都需要时只订阅全页并在回调内判断区域。
- 拖拽复用 [dom/pointer.js](../ui/dom/pointer.js)。回调读取 `clientX`、`clientY` 与 `pointerId`，动画每帧只换算一次坐标；注销函数交给 `$un` 或 `$unRoot`。

## 按需加载与样式

- 最小入口追踪静态依赖，纯计算、状态订阅与视图分离；只读标题用 [mdBrief](../ui/markdown/_.js)。
- 并发加载用 [loadOnce](../ui/preload/_.js)，预热用 `onIntent`，等待用 [Load](../ui/Load/_.js)，延迟内容与弹窗用 [lazyView、lazyDialog](../ui/lazyMount/_.js)。换源或卸载时取消旧请求，已提交的账号操作完成后通知订阅方，禁止回写已关闭视图。
- 样式限定在组件根类下，局部差异用 CSS 变量，保留原生嵌套并用 `:is()` 合并。单轴用 Flex 与 `gap`（可收缩项 `min-width: 0`，图标 `flex: none`），多列用 Grid 与 `minmax(0, 1fr)`，方向与缩进用逻辑属性，固定比例用 `aspect-ratio`，显隐优先用状态选择器。

## 业务适配

- 先用演示与本地数据跑通正式回调，视图只调用注入的业务回调；地址、凭证、协议转换与 SDK 留在适配层。
- `higen -j ui` 生成 `ui/<Comp>.hix/api.js` 与 `api.d.ts`，同目录 `_.js` 注册回调；生成代码共用 [hix](../ui/hix/_.js)。
- `default.js` 只相对导入本模块或其他模块的 `_.js`；站点按需绑定或在入口调用一次 `api.init(url)`。
- 验证码发送与校验传 `AbortSignal`，关闭时取消，答案随原 RPC 提交，网络异常直接抛出。

## 验收与 Safari 排查

- [组件测试](../test/ui.component.test.js)只验证行为、状态、数据流与清理，不断言具体译文、静态标记或内部实现。依赖边界与体积预算写入 [分发测试](../test/dist.test.js)。
- 运行 `bun test` 与 `bun run check`；用 `bun dev <Comp>` 检查 `1280×800`、`390×844`、断点两侧与 RTL。
- 冷启动读取 `getComputedStyle` 时等待样式表就绪或回退；`Range` 驱动动效监听 `ResizeObserver`、`document.fonts` 与字号变化；`background-clip: text` 同时兼容 `-webkit-background-clip: text`；圆帽描边配 `stroke-dasharray: '1 2'` 并在进度为 0 时置透明。
