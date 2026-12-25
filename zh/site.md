# 下游站点工具手册

配套规范：[JS 规范](./js.md)、[模块拆分与复用](./reuse.md)、[组件规范](./webc.md)、[三维资产与工具](./3d.md)。

## 目录结构

- `site/`：站点配置 `site.nt`、入口 `entry/app.js`、覆写模板 `pug/` 与视图 `view/`、样式 `style/`、内容 `doc/`、词条 `i18n/`、`logo.svg`
- `site/.gen/`：自动生成胶水代码，禁止手改
- `ui/`：站点私有组件与品牌三维资产
- `ext/webc/`：`webc add` 软链的公共组件
- `skill/`：指向共享 `webc.skill` 的软链文件，勿写入私有约定

## 常用命令

- 开发与构建：`bun dev`、`bun run gen`、`bun run build`、`bun run preview`
- 检查与钩子：`bun run check`（调用 `webc check` 执行样式单位、仓库守卫、软链校验与 `knip`）；提交钩子自动运行 `webc hook pre-commit`
- 覆写内置文件：`bunx webc eject --list`、`bunx webc eject <path>`
- 私有组件：`webc new <Comp>`，依赖公共组件时引用 `../../ext/webc/<Dep>/_.js` 并运行 `bun run add`
- 外部软链：
  - `bun run add`：同步父目录 `webc` 并按引用自动软链及补全传递依赖
  - `webc add <Comp>...`：显式连接指定组件
  - `webc add --no-pull`：跳过 `git pull` 复用本地 `webc`
  - `webc add --list` / `--check` / `--prune`：列出、校验、清理未引用软链

## 多语言

源文案放 `site/doc/<lang>/` 与 `site/i18n/<lang>/_.nt`，默认语言与顺序在 `site/site.nt` 的 `lang:` 下配置；审阅定稿后运行 `i18n-site`。
