# ai-theme-site — AI Theme 产品介绍站

AI Theme 的公开产品介绍站，纯静态 HTML + CSS，无构建步骤、无外部依赖，发布在 GitHub Pages（免费）。

## 站点内容

- `index.html` — 唯一页面：定位、每天做什么、适合谁、报告样张、会员怎么用、加入、常见问题
- `style.css` — 全部样式
- `CNAME` — 自定义域名 `www.aitheme.io`
- `.nojekyll` — 告诉 Pages 不要用 Jekyll 处理

文案口径：定位以产品设计方案 v0.5 §1.1 为准；对外只称 Muse；价格未定，站内只留“即将公布”占位，绝不编数字；样张为 2026-11-27 真实公开行情数据节选。

## 上线步骤（Tony 在自己浏览器操作）

1. 在 GitHub 上新建**公开**仓库 `ai-theme-site`（账号 tonychang925-dev）。
2. 把本目录全部文件推到该仓库的 `main` 分支。
3. 仓库 Settings → Pages → Build and deployment → Source 选 Deploy from a branch，Branch 选 `main`、文件夹选 `/ (root)`，保存。
4. 同一页 Custom domain 填 `www.aitheme.io`，保存后勾选 Enforce HTTPS。
5. 去域名注册商（Porkbun）加记录：
   - `www` CNAME → `tonychang925-dev.github.io`
   - apex（@）4 条 A 记录 → `185.199.108.153`、`185.199.109.153`、`185.199.110.153`、`185.199.111.153`（apex 自动跳 www）
   - `api.aitheme.io` 不动，继续指 VPS。
6. 等 DNS 生效（最长 24 小时），验证 `https://www.aitheme.io` 返回 200。

## 红线

- 这是**公开**仓库：放进来的东西即视为已公开。git 历史也是公开的，敏感内容一旦误提交无法真正收回。
- 绝不提交：会员密钥、OAuth 令牌、Mira 发布令牌、VPS 密码、`.env`、私钥。
- 公开物料只称 Muse，不出现任何内部称呼。
