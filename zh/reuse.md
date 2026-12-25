# 模块拆分与复用

开发组件、纯脚本或三维资产前，先用 `codegraph explore "<符号名或问题>"` 查现有实现，按四层决定归属：

- 纯算法、动画曲线、无设备状态机：小驼峰 `ui/<name>/`（归 `cat_js`，或扩展 `ui/ease/` 等现有模块）
- WebGPU 运行时与共享 WGSL 片段：`ui/wgpu/`
- 通用交互或三维展示组件：大驼峰 `ui/<Comp>/`（三维组件归 `cat_3d`）
- 单站专属叙事、品牌网格与色板常量：留在对应站点目录

同一逻辑出现两次或可脱离品牌独立运行时即应拆出；仅服务单站创意的不强拆。三维资产把时间轴、叠压物理与网格生成拆为纯计算模块，便于单测与 `webc-3d mesh` 校验。

## 常用命令

- 新建模块：`bun new <name> [--cat <cat>]`。小驼峰默认归 `cat_js`，大驼峰加 `--cat` 自动登记 `site/compGroup.js`；生成文档自带 `publish: false`。
- 下游同步：`bun run add` 同步软链与传递依赖，`bun run add --check` 校验。
- 统一检查：`bun run check` 执行样式单位、仓库守卫、软链校验与 `knip`。

## 文档与翻译

拆出或扩充模块后先补中文文档，拆分阶段不要运行 `bun run tran` 或 `i18n-site`。交付时列出待审中文文档，人工确认后再翻译并移除 `publish: false`。
