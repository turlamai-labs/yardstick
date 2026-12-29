# Yardstick

**[English](README.md)** · 简体中文

turlamai-labs 家族每个仓库都要对照的标准与模板：一个仓库必须带哪些文档、每份文档要回
答什么问题；Racket 与 C 怎么写；以及让新仓库看起来和其他仓库一致的 CI、ADR 与 README
模板。

**状态：可用。** 文档规范、代码规范和模板已就位。Anvil、Rosetta、Ledger 遵循它们；较
早的仓库在下一次改动时对齐。

## 内容

```
docs/documentation.md   每个仓库必须有的文件及各自回答的问题
docs/code.md            家族内 Racket 与 C 的写法
templates/README.md     README 的形状：状态行、证据、范围表、方向
templates/AGENTS.md     每个仓库都带的 agent 约定
templates/CONTRIBUTING.md、SECURITY.md、CHANGELOG.md、HISTORY.md
templates/adr/          ADR 模板
templates/ci/           Racket 包的 CI，以及由 Racket 工具构建的 C 项目的 CI
```

## 怎么用

把模板复制进新仓库，把 `PACKAGE` 替换成仓库名，删掉不适用的行。当
`docs/documentation.md` 列出的每个文件都存在并回答了它的问题，仓库就算对齐。

## 范围与边界

| 领域 | 当前证据 | 边界 |
|---|---|---|
| 文档规范 | Anvil、Rosetta、Ledger 已应用 | 较早的仓库在下次改动时对齐 |
| 代码规范 | Racket 规则与 Lemma、Jose 一致；C 规则与 Anvil 一致 | 除 `raco fmt` 外没有 lint 工具 |
| CI 模板 | Racket 模板是 Lemma 工作流的泛化 | 只用 GitHub 托管运行器，公开仓不用自托管 |

## 方向

只有当读者不问作者就能拿标准去检查一个仓库时，标准才算是尺子。所以每个模板都写明其
章节要回答的问题，而不是给出一段让人模仿的文字。

[MIT](LICENSE)。
