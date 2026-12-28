# 代码规范

**[English](code.md)** · 简体中文

## Racket

- 除非模块需要 `racket`，否则用 `#lang racket/base`。
- 不可变数据进，不可变数据出。修改要注释，并用一句话说明理由。
- 每个公共函数带合约。结构体字段通过合约或构造函数约束类型。
- 错误抛出项目自己的异常类型并携带位置或违规输入；公共入口绝不泄漏宿主异常。
- 注释用英文，在维护不变量的循环或分支旁边重述该不变量。
- 构建只用 Racket。不用 make、cmake、Python、shell 或 npm。
- 测试放在 `PACKAGE-test/`，用 `raco test -p PACKAGE` 运行。每个文档示例都有对应
  测试。
- 格式由 `scripts/fmt-check.rkt` 门禁；CI 运行它。

## C

- `-std=c2x -Wall -Wextra -Werror`。警告即失败。
- 使用 `<stdint.h>` 类型与 `<inttypes.h>` 格式宏；不假设 `int` 的宽度。
- 内核中静态分配。除拥有并文档化分配器的那一层外，不出现 `malloc`。
- CPU 相关代码只放在 `hal/` 与 `boards/`：其他地方没有内联汇编、没有寄存器地址、
  没有针对板子的 `#ifdef`。
- 唯一的 Racket 工具负责构建、运行、测试；它自己查找工具链。

## 仓库

- `main` 始终可发布。改动通过 PR 在 CI 通过后合入。
- 每次改动同时交付代码、测试、手册文字和 CHANGELOG 条目。
- `docs/HISTORY.md` 是"不做的事"清单；要加一条，需要一份取代该条目的 ADR。
