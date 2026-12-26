# 发布与运行说明

本文件记录 `curry-center` 的本地运行和 Vercel 发布方式。项目规则以 [AGENTS.md](./AGENTS.md) 为准。

## 首次准备

在 macOS 终端进入项目目录并安装依赖：

```sh
cd /Users/lingjunbin/Documents/Codex/curry-center
npm install
```

如需使用 Vercel CLI，首次在当前电脑登录并关联已有项目：

```sh
npx --yes --cache .npm-cache vercel@58.9.1 login
npx --yes --cache .npm-cache vercel@58.9.1 link --scope curry4
```

关联时选择已有的 `curry-center` 项目。不要把 `.vercel` 或包含密钥的本地配置提交到仓库。

## 环境变量

网站需要以下配置：

```text
NUXT_PUBLIC_SUPABASE_URL
NUXT_SUPABASE_SECRET_KEY
NUXT_SESSION_SECRET
```

Vercel Production 的变量只在首次配置、配置发生变化或线上鉴权异常时检查，不需要每次发布重复检查或添加。密钥不要写进文档、代码或聊天。

本地可以手动配置 `.env`。如果已连接 Vercel，也可以从 Production 拉取：

```sh
npx --yes --cache .npm-cache vercel@58.9.1 env pull .env --environment=production --scope curry4
```

此操作可能覆盖本地 `.env`，执行前先确认并妥善保留已有配置。Production 配置连接的可能是真实业务数据，应谨慎进行写入和删除操作。

## 本地运行

```sh
npm run dev
```

网站地址是 `http://localhost:9830`，后台地址是 `http://localhost:9830/admin`。本地服务由使用者自行启动或关闭，不要为发布而停止正在使用的开发服务。

## 推送与部署

代码推送到 GitHub 和发布到 Vercel 是不同操作。若 Vercel 项目已关联仓库且自动部署已启用，推送可能触发构建；具体关联、分支和部署结果应在 Vercel 控制台确认，不应假定推送必然上线。

手动发布 Production 的固定命令：

```sh
npm run deploy:prod
```

该命令使用固定版本的 Vercel CLI。仅在用户当前请求中明确要求部署时执行发布前检查和发布；推送代码也应遵循用户的具体要求。若自动部署已在进行，先确认状态，避免重复发布。

部署前按任务风险执行必要检查；普通修改不运行 `npm run build`、ESLint 或其他全量检查。如果本地 Nuxt 开发服务正在运行或 `nuxt.lock` 被占用，不重试本地构建，也不停止用户服务，直接使用 Vercel 的隔离生产构建。

## 发布后验证

部署完成后，根据改动检查：

- 首页：`https://curry-center.vercel.app/`
- 知识库：`https://curry-center.vercel.app/library`
- 管理后台：`https://curry-center.vercel.app/admin`
- 网站健康接口：`https://curry-center.vercel.app/api/health`

健康接口的 `status: online` 只表示网站接口在响应，不代表 Supabase 或其他外部服务连接正常。涉及数据库的改动需另外验证相应功能；不要为验证而修改真实业务数据。
