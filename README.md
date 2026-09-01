# Tinte Releases

Tinte 的 release 控制仓库，不包含应用源码。

- 官网与正式下载入口：[tinte.ai](https://tinte.ai)
- 安装包和应用自动更新的分发源：`https://dl.tinte.ai`（Cloudflare R2）
- GitHub Release 用于汇合 macOS / Windows 产物、编辑 release notes，并以
  **Publish release** 作为版本正式发布的最终确认步骤。

发布 Release 后，本仓库的 workflow 会校验双平台产物，将版本化文件同步到
R2，再更新 `dl.tinte.ai/stable`。GitHub 上的 assets 保留为发布记录和同步输入，
官网与 App 不把它们作为下载或更新 fallback。
