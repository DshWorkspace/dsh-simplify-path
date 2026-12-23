# 构建与发布

在项目根目录运行 `npm ci`、`npm test` 和 `npm run package:plugin`，可安装的 `.tgz` 会出现在 `artifacts/`。

GitHub Actions 在每次推送时运行同样的命令。分支推送上传 Nightly 包。推送与 `package.json` 版本匹配的 `v<版本>` 标签时，工作流把同一个包发布到 npm 和 GitHub Release。

发版时将本版中文更新说明写入 `.github/releases/v<版本>.md`，随版本号一并提交。GitHub Release 正文取自标签对应提交中的这份文件。文件缺失或仅含空白时，标签构建失败，GitHub Release 和 npm 均不发布。

发版前在 npm 核对 [Trusted Publishing](https://docs.npmjs.com/trusted-publishers/) 授权，仓库为 `DshWorkspace/dsh-simplify-path`，工作流为 `build.yml`，允许直接发布。新绑定须在两天内完成首次发布。包内仓库地址应与实际仓库一致，以便生成来源证明。
