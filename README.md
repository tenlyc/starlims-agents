# starlims-agents

Agent instructions for STARLIMS development in Cursor, VS Code, and similar coding assistants.

STARLIMS 在 Cursor、VS Code 等环境中给 AI Agent 使用的工作区指令。

[English](#english) | [中文](#中文)

Repository: https://github.com/tenlyc/starlims-agents

---

## 中文

### 这是什么

本仓库存放 STARLIMS 开发用的 Agent 规则，核心文件是 [`AGENTS.md`](./AGENTS.md)。把它放到 Cursor / VS Code 工作区根目录后，Agent 会按这些规则改脚本、查数据、同步 STARLIMS 服务器，而不会擅自 Check In。

适用场景：

- 在 Cursor 里编写或排查 SSL / 表单 / 数据源
- 通过 STARLIMS MCP 执行服务器脚本、查询数据
- 用共享草稿数据源 `TENOSQL` 做临时 SQL 测试

### 如何使用

1. 克隆本仓库，或直接复制 [`AGENTS.md`](./AGENTS.md)。
2. 将 `AGENTS.md` 放到 STARLIMS VS Code 工作区根目录（与 `Default Server` 同级）。
3. 在 Cursor 中打开该工作区。Agent 会自动读取 `AGENTS.md` 作为始终生效的指令。
4. 本地规则有更新时，把工作区里的 `AGENTS.md` 同步回本仓库，保持两边一致。

不需要把整个 STARLIMS 工作区提交到本仓库。这里只维护 Agent 指令和说明文档。

### `AGENTS.md` 里有什么

| 主题 | 规则要点 |
| --- | --- |
| Check In | 不要自动 Check In。改完并 Save 后保持检出，由人工 Check In。 |
| Save | 每次改 STARLIMS 对象后必须 Save 到服务器，并汇报是否成功。不要只改本地文件就结束。 |
| 表单语言 | 仅在新检出表单时默认用 `CHS`。编辑或保存已检出表单前，必须从服务器源代码管理状态确认实际签出语言，并核对本地 XML 的 `languageID`；不得根据页面名称、描述或默认配置推断。 |
| 表单多语言资源 | 页面按钮、校验、确认、成功/失败、异常及流程提示不得硬编码，统一通过 Resource ID 引用并同时维护 `CHS`、`ENG`。每次新增或修改提示词后，提供仅包含本次变更项的中英文两份可导入 Resource XML，并说明是否已同步到服务器。 |
| 已引用对象 | 用户在对话里 @ 了页面/表单/脚本/数据源时，视为已检出，直接改本地并 Save，不要重新 checkout（会覆盖本地修改）。 |
| 编码 | 不要给工作副本写 UTF-8 BOM。Windows 上 PowerShell `Set-Content -Encoding UTF8` 会加 BOM，导致 Check In 失败。 |
| SSL 注释 | 块注释里不能出现 `;`，注释在第一个分号处结束。写成 `/*text*/;`（分号在 `*/` 后面）。 |

### SSL 语言参考

本地找不到内置函数、类、关键字、运算符或类型时，查阅非官方 STARLIMS v11 SSL 参考：

https://mahoskye.github.io/starlims-ssl-reference/

工作区代码和服务器实际行为若与文档不一致，以现场为准。

### TENOSQL 草稿数据源

日常测试查询、排查问题，优先用共享草稿数据源 `TENOSQL`，不要为此新建一次性数据源。

- 本地文件：`Default Server/Applications/RunCreateResultsEntryRunApprov/RUNBUILD_RESENT_APPROVE/DataSources/TENOSQL.slsql`
- STARLIMS URI：`/Applications/RunCreateResultsEntryRunApprov/RUNBUILD_RESENT_APPROVE/DataSources/TENOSQL`
- 流程：改本地 `.slsql` → `save_item` 保存到服务器 → `execute_data_source` 执行
- 排查默认用 `SELECT`。只有用户明确要求改库时才写 `UPDATE`/`DELETE`，保存/执行前确认过滤条件
- 这是草稿，不要把临时 SQL Check In

### 相关链接

- [SSL Reference](https://mahoskye.github.io/starlims-ssl-reference/) — STARLIMS v11 SSL 语言参考（非官方）
- [本仓库](https://github.com/tenlyc/starlims-agents)

---

## English

### What this is

This repository holds agent instructions for STARLIMS development. The main file is [`AGENTS.md`](./AGENTS.md). Place it at the root of a Cursor / VS Code STARLIMS workspace so the agent follows these rules when editing scripts, querying data, and saving to the STARLIMS server — and does not Check In on its own.

Use it when you:

- Write or debug SSL, forms, or datasources in Cursor
- Run server scripts or queries through the STARLIMS MCP
- Use the shared `TENOSQL` scratch datasource for ad-hoc SQL

### How to use

1. Clone this repository, or copy [`AGENTS.md`](./AGENTS.md) directly.
2. Put `AGENTS.md` at the STARLIMS VS Code workspace root (next to `Default Server`).
3. Open that workspace in Cursor. The agent reads `AGENTS.md` as always-on instructions.
4. When local rules change, sync the workspace `AGENTS.md` back to this repository so both copies stay aligned.

Do not commit the full STARLIMS workspace here. This repo is only for agent instructions and documentation.

### What `AGENTS.md` covers

| Topic | Rule |
| --- | --- |
| Check In | Never Check In autonomously. After edit and Save, leave the item checked out for a manual Check In. |
| Save | After every STARLIMS item change, Save to the server and report whether sync succeeded. Do not stop after editing only the local file. |
| Form language | Default to `CHS` only for a new form checkout. Before editing or saving an existing checkout, read its actual language from server source control and verify the local XML `languageID`; never infer it from the page name, description, or configured default. |
| Form localization resources | Do not hard-code button captions, validation, confirmation, success/failure, exception, or workflow prompts. Reference prompts by Resource ID and maintain both `CHS` and `ENG`. After every prompt change, provide importable Chinese and English Resource XML documents containing only the entries changed in that task, and state whether they were synchronized to the server. |
| @-referenced items | If the user @-references a page, form, script, or datasource, treat it as already checked out. Edit the local copy and Save. Do not check out again (that overwrites local edits). |
| Encoding | Never write a UTF-8 BOM to STARLIMS working copies. PowerShell `Set-Content -Encoding UTF8` on Windows adds a BOM and breaks Check In. |
| SSL comments | Block comments cannot contain `;` — the comment ends at the first semicolon. Write `/*text*/;` (semicolon after `*/`). |

### SSL language reference

When a built-in function, class, keyword, operator, or type is not documented locally, look it up in the unofficial STARLIMS v11 SSL reference:

https://mahoskye.github.io/starlims-ssl-reference/

Workspace code and live STARLIMS behavior take precedence if they disagree with the site.

### TENOSQL scratch datasource

For test queries and troubleshooting, prefer the shared scratch datasource `TENOSQL` over creating one-off datasources.

- Local file: `Default Server/Applications/RunCreateResultsEntryRunApprov/RUNBUILD_RESENT_APPROVE/DataSources/TENOSQL.slsql`
- STARLIMS URI: `/Applications/RunCreateResultsEntryRunApprov/RUNBUILD_RESENT_APPROVE/DataSources/TENOSQL`
- Workflow: edit the local `.slsql` → `save_item` to the STARLIMS server → `execute_data_source`
- Prefer `SELECT` for investigation. Use `UPDATE`/`DELETE` only when the user explicitly asked to change data, and confirm the filter before Save/execute
- This is a scratch pad. Do not Check In leftover test SQL

### Related links

- [SSL Reference](https://mahoskye.github.io/starlims-ssl-reference/) — unofficial STARLIMS v11 SSL language reference
- [This repository](https://github.com/tenlyc/starlims-agents)
