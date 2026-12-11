# Changelog

这里只记**每个版本改了什么**。第一次使用、怎么配置、怎么调接口，请看根目录 [`README.md`](./README.md)（写给新手按步骤操作）。

## Unreleased

## 2.0.0

`2026-12-11`

- breaking: Node 要求调整为 `>=22.18`（CI / Release 同步）
- chore: `@hey-api/openapi-ts` 升到 `0.99.0`，TypeScript 升到 `6.0.x`，构建改为 `tsup@9`
- chore: 移除已内置进生成器的 `@hey-api/client-axios`；插件名 `@hey-api/client-axios` 仍用于生成 Axios SDK

## 1.0.0

`2026-10-29`

- chore: 仓库地址改为 `https://github.com/promise-zb/openapi-axios-sdk.git`
- docs: 按 git 日志补全 `0.2.2` Changelog

## 0.2.2

`2026-05-11`

- docs: README 补充自定义请求拦截器示例（`openApiHttpClient`）
- docs: 使用文档与维护文档继续整理（含 CI 不提交生成代码时的说明）
- ci: CI / Release 抽成 `reusable-check.yml`，发布前先跑同源检查再 `publish`
- chore: 新增 `pnpm release:prepare`（先 `check` 再 `pnpm version`）；用 `pnpm lint --fix`、`pnpm fmt --check` 替代 `lint:fix` / `fmt:check`

## 0.2.1

`2026-05-09`

- docs: README 文首补充「包的作用」与能力说明，便于首次阅读即了解用途
- chore: `package.json` 使用 `bugs.email` 与 `author` 邮箱作为反馈渠道，移除 `homepage` 与 `bugs.url`

## 0.1.0

`2026-05-09`

- 🚀 feat: 首次发布 `openapi-axios-sdk`
- 🚀 feat: 支持多 spec 独立运行时（每个 yaml 独立 axios / settings / client，BASE / token / headers 互不污染）
- 🚀 feat: 支持本地 + 远程 spec 统一生成，远程内容基于 sha256 做增量缓存
- 🚀 feat: 支持 `--offline` 模式，弱网或离线场景可直接使用缓存快照
- 🚀 feat: 提供 `defineConfig` + `openapi-gen` CLI
- 🚀 feat: 内置 axios 拦截器能力（token 注入 / 全局错误上报去抖 / `openApiSilent`）
