# Giscus 评论配置说明

StockCard 网站的评论区使用 GitHub Discussions + Giscus。

## 需要开启的 GitHub 功能

1. 在公开仓库 `Ruk1ng001/stockcard` 中开启 Discussions。
2. 安装并授权 Giscus GitHub App。
3. 创建或选择一个 Discussion category，例如 `General`。
4. 在 Giscus 配置页面生成配置。

Giscus 配置页面：

```text
https://giscus.app/zh-CN
```

## 前端构建环境变量

在构建 StockCard 前端的环境中配置：

```bash
NEXT_PUBLIC_GISCUS_REPO=Ruk1ng001/stockcard
NEXT_PUBLIC_GISCUS_REPO_ID=<从 Giscus 页面复制>
NEXT_PUBLIC_GISCUS_CATEGORY=General
NEXT_PUBLIC_GISCUS_CATEGORY_ID=<从 Giscus 页面复制>
NEXT_PUBLIC_GISCUS_MAPPING=specific
```

这些变量是公开前端配置，不是服务端密钥。它们需要在 Next.js 构建时可用。

## 服务器部署示例

如果前端是在服务器上通过 `run_daily.sh` 构建，可以把变量写入私有项目的：

```text
/data/work/stock-health-card/web/.env.local
```

然后重新执行每日构建或手动构建。

## 注意事项

- 不要把私有仓库源码、密钥、`.env`、token 或内部部署凭证提交到本公开仓库。
- `NEXT_PUBLIC_*` 会进入前端静态产物，因此只能放公开配置。
