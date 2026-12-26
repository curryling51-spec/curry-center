# Curry 中心

Curry 中心是基于 Nuxt 和 Vue 的个人网站，使用 Vercel 运行网站及服务端接口，Supabase 提供数据库和图片存储。

## 网站功能

- 首页：展示个人空间，提供个人项目和阅读文章入口。
- 个人项目：展示 AI 聊天助手和知识库问答页面，目前仅为交互骨架，尚未接入 AI 服务。
- 知识库：浏览已发布的文章和分类。
- 后台：管理知识文章、分类、账号、访问验证、菜谱、点菜记录和计划。
- 个人中心：通过访问验证后使用在线点菜，入口位于后台。

网站与未来的 AI 服务是独立项目。目前网站尚未接入 AI Gateway，具体对接方式以后续接口文档为准。

## 本地开发

需要 Node.js 24、npm，以及可访问的 Supabase。以下命令适用于 macOS，先进入项目目录：

```sh
cd /Users/lingjunbin/Documents/Codex/curry-center
npm install
```

本地运行需要在项目根目录准备 `.env`，填写以下配置：

```text
NUXT_PUBLIC_SUPABASE_URL=你的 Supabase 项目地址
NUXT_SUPABASE_SECRET_KEY=你的 Supabase 服务端密钥
NUXT_SESSION_SECRET=会话签名密钥
```

仓库目前没有 `.env.example`，可以手动创建 `.env` 并填写，也可以在已连接 Vercel 项目的情况下按 [发布文档](./PROJECT_NOTES.md) 拉取环境变量。拉取前注意避免覆盖已有的本地配置。不要提交或分享真实密钥。

启动开发服务：

```sh
npm run dev
```

访问 `http://localhost:9830`；后台入口为 `http://localhost:9830/admin`。本地能否读取线上数据取决于 `.env` 是否配置为对应的 Supabase 项目；仅启动页面不代表数据库已连接。

## 访问验证

个人中心 `/profile` 和在线点菜 `/profile/ordering-food` 使用 `orderingfood` 访问规则。规则由后台 `/admin/access` 管理，验证图案以哈希保存；旧路径 `/ordering-food` 会跳转到新路径。

为新页面配置访问规则时，页面中声明规则 Key，对应的服务端接口也必须使用同一个 Key 校验。不能只保护页面而不保护接口。

## 数据与删除

业务数据和图片存储由 Supabase 管理。业务数据删除采用 `deleted_at` 软删除，后台不提供已删除数据的恢复入口；需要恢复时只能在 Supabase 中手动处理。

文章的“历史版本恢复”是将**未删除文章**的内容回退到历史版本，不是恢复已软删除的文章。这两种操作不同。

## 检查与部署

日常修改不自动执行构建或部署。仅在用户明确要求部署时，按项目 [AGENTS.md](./AGENTS.md) 和 [发布文档](./PROJECT_NOTES.md) 执行发布前检查与部署。
