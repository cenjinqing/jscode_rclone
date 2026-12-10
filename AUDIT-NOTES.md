# 备份备注（rclone）

> 本文件由备份流程自动添加，记录来源、审计结论与风险点，不代表安全背书。
> 视频介绍请看同仓库的 `VIDEO-NOTES.md`。

## 基本信息

| 项目 | 内容 |
|---|---|
| 上游仓库 | https://github.com/rclone/rclone |
| 备份仓库 | https://github.com/cenjinqing/jscode_rclone |
| 关系 | fork，默认分支 master |
| 许可证 | MIT |
| 星标 | 61,685（2026-12-10 查询） |
| 体积 | 255.5 MB |
| 语言 | Go |

## 视频中的位置

第 03 项 · Rclone（封面标注 6.1 万星）

## 用途

命令行版的「云存储 rsync」：支持 Google Drive、S3、Dropbox、Backblaze B2、OneDrive、Swift、Wasabi 等几十种后端，可在本地与云之间、云与云之间直接搬文件、做增量同步与校验。

## 审计结论

Go 项目，无 `package.json`、无安装钩子；5 个工作流为构建、发 Docker 镜像与插件、winget 打包、通知。MANUAL.md / MANUAL.html 等为其文档产物。未发现可疑外发或混淆代码。

## 风险与注意事项

许可证 **MIT**，使用限制最少。仓库 255.5 MB（含大量文档与后端目录），**未做全量静态扫描**。首次配置云盘需要 OAuth 授权或密钥，凭据存在本机配置里，注意该文件的权限。

## 与上游同步

本仓库是 fork，可在 GitHub 页面点击 **Sync fork**；本地同步：

```bash
git remote add upstream https://github.com/rclone/rclone.git
git fetch upstream && git merge upstream/master
```
