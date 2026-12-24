# 下游站点开发规范

本文档适用于基于 WebC 构建的下游站点。通用代码与组件规则见 [JS 规范](./js.md)、[组件规范](./webc.md) 与 [3D 资产规范](./3d.md)。

## 目录结构

- `site/`：站点配置 `site.nt`、入口 `entry/app.js`、本地覆写模板 `pug/` 与视图 `view/`、全局样式 `style/`、内容 `doc/`、词条 `i18n/`、`logo.svg`
- `site/.gen/`：由 `@webc.site/site` 自动生成的胶水代码，已忽略，禁止手改
- `ui/`：站点私有组件与私有 3D 资产
- `ext/webc/`：通过 `webc link` 软连接或 `webc add` 下载的公共组件
- `public/`：静态资源与自动生成的 favicon
- `dist/`：构建产物，已忽略
- `skill/`：指向共享 `webc.skill` 的软连接文件，禁止在其中写入项目私有约定

## 开发流程

- 优先判断归属：跨站可复用组件与底层引擎放 `webc/ui`，站点私有组件与品牌资产放本站 `ui/`
- 用相对路径引用 `../../ext/webc/<Comp>/_.js`，执行 `bun run link` 自动同步软连接与传递依赖
- 需要定制内置模板、视图或样式时，用 `bunx webc eject <path>` 拷贝到本地 `site/` 覆写
- 运行 `bun dev` 调试，访问 `http://127.0.0.1:3000` 检查桌面端与移动端
- 运行 `bun run check`（`knip`）与 `bun run build` 验证依赖边界与构建产物
- 提交钩子自动执行 `webc hook pre-commit`（格式化、样式单位、SVG 压缩、软连接校验与 `knip`）

## 私有组件创建

- 在 `ui/` 下运行 `webc new <Comp>` 创建自包含目录（`_.js`、`_.styl`、`i18n/`、`demo/`）
- 依赖公共组件时用相对路径 `../../ext/webc/<Dep>/_.js`，再执行 `bun run link`
- 样式限定在组件根类下，颜色读取 `site/style/theme.styl` 中的 CSS 变量，长度统一用 `px`
- 默认导出挂载函数并返回幂等卸载回调

## 外部组件软连接

- `bun run link`：扫描 `site/`、`ui/` 以及 `site.nt` 启用的内置视图，自动同步软连接与传递依赖
- `webc link <Comp>...`：显式连接指定组件及其依赖
- `webc link --list`：列出已连接组件
- `webc link --check`：校验悬空或冲突软连接
- `webc link --prune`：清理未被引用的软连接

## 样式与多语言

- 全局样式顺序在 `site/site.nt` 的 `style:` 中声明；可按需引入 `@webc.site/site/style/base.styl`
- `Lg/_.styl` 默认变量位于 `@layer base`，站点 `:root` 可直接覆盖
- 禁止使用 `rem`、`em` 等非 `px` 长度单位
- 源语言文案放在 `site/doc/<lang>/` 与 `site/i18n/<lang>/_.nt`，站点默认语言与排序在 `site/site.nt` 的 `lang:` 下配置
- 确认中文文案后再运行 `i18n-site` 翻译其他语种

## 构建与预览

- `bun run gen`：刷新 `site/.gen/`
- `bun run build`：构建静态站点到 `dist/`
- `bun run preview`：预览构建产物
- `bunx webc eject --list`：列出可弹出的内置模板、视图与样式
