# sync-readme-wiki
该项目用于根据**真实代码变更范围**（提交、提交区间、文件清单或功能清单）同步更新 README 与 wiki 文档，避免“凭空补文档”或“改了无关文档”。

[该skill地址(可zip下载通过ccswitch导入)](https://github.com/xingranya/sync-readme-wiki)


示例wiki仓库: [本人用该skill生成的实际项目wiki示例](https://github.com/xingranya/CervixDetectAI/wiki)

## 适用场景

- 让 AI 根据某个 commit 自动补齐文档

- 根据一段提交区间整理 changelog

- 代码功能更新后，同步 README 与 wiki 导航

- API 发生变更后，同步接口文档字段与响应说明

## 核心能力

- 基于 commit / diff / 文件清单识别文档影响范围

- 更新 `README.md` 中对应功能与 API 描述

- 为重要改动补充 wiki changelog 页面

- 同步 wiki 导航入口（`Home.md`、`_Sidebar.md`、索引页）

- 校验新增页面可达性与链接一致性

## 输入要求

至少提供一个变更范围来源(四选一即可)：

1. 单个提交哈希（如 `abc1234`）

2. 提交区间（如 `main..feature/doc-sync`）

3. 明确的变更文件列表

4. 具体功能变更清单

> 若范围不完整，skill 会先请求补充，避免文档写错范围。

## 标准工作流

### 1) 识别变更范围

- 单提交：`git show --name-only --stat <commit>`

- 提交区间：`git diff --name-only <base>..<head>`

当模块与行为边界已明确时立即停止继续搜索。

### 2) 映射文档目标

- 必查：`README.md`

- wiki 常见目标：

- `wiki/` 下 changelog 条目页

- `wiki/` 下 changelog 索引页

- `wiki/Home.md`

- `wiki/_Sidebar.md`

- `wiki/**` 下 API 文档

仅修改与实际代码变更相关的文档。

### 3) 保持项目文档风格

- 复用既有标题层级、表格风格、链接格式和语气

- 避免重写无关段落

- 改动尽量小且可追溯

### 4) 执行同步更新

- 行为/API 变更时更新 README 对应章节

- 重大功能或架构调整新增（或更新）带日期的 changelog 页面

- 同步导航入口：索引、`Home.md`、`_Sidebar.md`

- API 变更时同步以下信息：

- 路径与方法

- 必填与可选字段

- 响应结构与状态码

- 特殊行为（如部分成功、异步触发、限制）

### 5) 一致性校验

- 新增 wiki 页面是否可从索引或侧边栏进入

- 接口名与字段名是否与代码/OpenAPI 一致

- 是否存在重复“最近更新”入口

- 是否引入死链或错误相对路径

### 6) 输出结果

- 列出已修改文档文件及其用途

- 说明关键假设（如多文档树下的选择）

- 说明有代码变更但暂未更新文档的区域及原因

## SKILL使用示例(可手动/自动调用)

- “根据 commit `a1b2c3d` 同步 README 和 wiki”

- “基于 `main..feature/auth` 生成文档更新并补 changelog”

- “这些文件刚改过：`src/api/user.ts`、`src/service/auth.ts`，请同步文档”


---
