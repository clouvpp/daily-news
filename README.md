# 储能日报 GitHub Pages

公开站点，自定义域名 `x.177.im`。

## 结构
- `index.html` 首页（每天的列表，数据在页面内 `ENTRIES` 数组）
- `YYYY-MM/YYYY-MM-DD.html` 每日一页，按月份文件夹归档，链接格式 `https://x.177.im/YYYY-MM/YYYY-MM-DD.html`
- `assets/style.css` 样式
- `CNAME` 内容为 `x.177.im`
- `.nojekyll` 关闭 Jekyll 处理

## 上线步骤（一次性）
1. GitHub 新建公开仓库（建议名 `daily-news`），把本目录文件推到 `main` 分支根目录。
2. 仓库 Settings → Pages → Source 选 `Deploy from a branch`，分支 `main` / `(root)`。
3. Pages → Custom domain 填 `x.177.im`，保存后等 DNS 检查通过，再勾选 Enforce HTTPS。
4. Cloudflare DNS（177.im 目前 NS 在 Cloudflare）：把 `x` 的记录改为
   - 类型 `CNAME`，名称 `x`，目标 `<GitHub用户名>.github.io`
   - 代理状态先选「仅 DNS」（灰云），等 GitHub 证书签发后再决定是否开代理。
   - 注意：`x.177.im` 现在 CNAME 指向 `cname.xlog.app.`，改过去后原 xLog 站点就不再通过这个域名访问。

## 每日更新
每天在月份文件夹生成新的 `YYYY-MM/YYYY-MM-DD.html`（链接 `https://x.177.im/YYYY-MM/YYYY-MM-DD.html`），同时在 `index.html` 的 `ENTRIES` 数组最前面加一条（date、count 条数、summary 一句话概括当天各条、tags 标签），首页会自动按月份分组列出，推送到 `main`。不要改回旧的最新一期+归档模板。
内容范围：国内电网侧/独立储能招标与授标、中东与海外大项目、EMS/PPC/SCADA、标准与政策；每条带来源链接和日期，区分媒体报道与官方确认。
