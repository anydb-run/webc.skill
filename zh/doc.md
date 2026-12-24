请按以下流程，创建项目文档

在 crate 的 i18n/zh/README.md 创建中文文档（首次创建时，请在 Cargo.toml 写英文描述和关键词）

注意：英文是翻译工具翻译，不改（除非是工具翻译之后，修订译文错误）

中文标题不要写英文备注，可以用中文的地方，避免用英文。

不写许可证、版本、构建状态等信息，在 `README.mdt` 开头用 svg 徽章表达。

徽章放第一行、语言导航之前。多个徽章用空格分隔，写法为 `[![说明](图片地址)](跳转地址)`。

默认徽章（把 `crate_name` 换成实际 crate 名）：

- crates.io 版本：`[![crates.io](https://img.shields.io/crates/v/crate_name.svg)](https://crates.io/crates/crate_name)`
- docs.rs 文档：`[![docs.rs](https://img.shields.io/docsrs/crate_name)](https://docs.rs/crate_name)`
- 许可证：`[![license](https://img.shields.io/badge/license-MulanPSL--2.0-blue.svg)](https://license.coscl.org.cn/MulanPSL2)`

按需追加：

- 只发布到 npm 的包：`[![npm](https://img.shields.io/npm/v/@scope/name.svg)](https://www.npmjs.com/package/@scope/name)`
- 未发布到 `crates.io` 的 crate 清理 crates.io 与 docs.rs 徽章。

文档信息要简洁，不给重复信息。同样的话，不写两遍。

要炼字，用最少的文本，精准传递表达信息（而不是重复写 AI 味道的车轱辘话）。但也忌讳过于精简，导致难以理解。信息要完整，表达要流畅。

从产品经理的角度思考，如何向用户介绍它，解决了什么问题。标题下面，先用用几行文字，快速概述。

多换行，降低阅读压力。

用词要克制，避免使用形容词，慎用加粗。

如果有性能对比评测，紧接着产品概述用单独一章展示，完整流程与文档规范见 [性能评测文档规范](./bench.md)。

## 性能评测章节结构

性能数据分两层展示，**概述在前，明细在文末**——明细表格不能淹没产品介绍与使用说明：

- **概述**（紧跟产品概述）：一句话总览（覆盖场景数 + 几何平均加速比）+ 竞品对比 SVG 图 + 竞品几何平均表
- **明细**（文档末尾独立章节「性能评测明细」）：按平台分组的场景表格、原始数据链接

这条规则同时适用于两类文档：

1. bench 自己的总览文档：正文放总览，文末放按平台分档明细
2. 每个被评测 crate 的 README：用 mdt include 引入两个分离的片段文件——`${ ./bench.md }` 放概述，`${ ./bench/detail.md }` 放明细，两段 include 之间是 crate 的接口/使用/特性章节

如果 crate 没有明细（比如纯基线参考实现），可以只放概述一个 include。

## 多语言文档的 include 规范

`README.mdt` 与 `i18n/zh/README.md` 中用 `${ ... }` 引用的文件，**路径不能含 `zh` 或任何具体语言标记**，否则翻译工具生成其他语言版本时，引用的依然是中文版片段。

正确做法：

- 把被引用的片段放在 crate 自己的 `i18n/zh/` 目录下（与 `README.md` 同级）
- 引用时用相对路径 `${ ./片段名.md }`，不带任何语言目录
- 翻译工具会基于 `i18n/zh/片段名.md` 自动生成 `i18n/<lang>/片段名.md`
- mdt 在生成 `i18n/<lang>/README.md` 时，`${ ./片段名.md }` 解析到对应语言的片段

反例（错误）：

```
${ ../../../bench/i18n/zh/bench/crate/buf.md }     ← 路径含 zh，跨 crate
```

正例（正确）：

```
${ ./bench.md }     ← buf/i18n/zh/README.md 引用 buf/i18n/zh/bench.md
```

跨 crate 共享的片段（如 `bench/i18n/zh/bench/overview.md` 只被 bench crate 自己引用），保留在 bench crate 的 `i18n/zh/bench/` 子目录中即可——bench crate 的 README 用 `${ ./bench/overview.md }` 引用，符合同一规则。

要避免表格列过多，可以拆分多个表格，分章节写场景。

如果是命令行，写安装、使用。先给最基本的用法，要简洁。如有更多参数、配置文件，在最后拆分章节单独介绍。参数用无序列表，一个一个参数介绍。配置先给演示的配置，然后用无序列表，介绍配置项。

如果是库，不写安装章节，直接写使用与接口。在 examples 创建使用演示，文档给出使用演示的代码。如函数多，每个函数一个三级小章节。如函数少，一个加注释代码块即可。要保证文档和 examples 的代码逻辑一致，文档中演示代码的注释要和文档语言一致（如：中文文档中用中文注释）。

依赖声明、cargo install 等安装步骤只在命令行工具或需要宿主包管理的绑定时出现；其他库不重复写版本号。

crate 暴露的接口，要极简主义，清理不必要的 pub。

介绍依赖、相关库，用绝对链接，不用相对链接。

写完后汇报工作小结，让用户审查，审批后，再

1. 运行 i18n-site 生成其他语言的翻译。
2. 运行 bun x mdt 从 `README.mdt` 生成新的 README.md
