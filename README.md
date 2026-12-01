# DSH build repository

本公开仓库仅保存构建工作流和操作说明。应用源码保存在 `jinmatao666/dsh_new_dsk`，运行时由 Actions 临时检出，不会提交到本仓库。

## 首次授权

推荐使用只读 Deploy key：由源码仓库管理员将本构建仓库专用公钥添加到源码仓库的 **Settings → Deploy keys**，不要勾选 **Allow write access**。将对应私钥配置为本仓库的 Actions Secret：`SOURCE_REPO_SSH_KEY`。

工作流也支持 `SOURCE_REPO_TOKEN`，用于有权限读取该私有源码仓库的访问令牌。只配置一种源码凭据即可。不要将凭据写入文件、提交到 Git 或粘贴到聊天中。

授权后先在 **Actions → Verify source access → Run workflow** 中测试，默认源码分支为 `new-version`。此检查只读取源码，不编译和发布。

## 构建安装包

进入 **Actions → Wanwei Buddy desktop (external source) → Run workflow**。

| 参数 | 用途 |
| --- | --- |
| `source_ref` | 同事仓库的分支、标签或提交 SHA，默认 `new-version`；固定 SHA 可重复构建指定版本 |
| `build_scope` | `windows` 仅 Windows；`all` 构建原流程的 5 个桌面平台；`kylin` 仅麒麟兼容包 |
| `version` | 安装包版本号，沿用原流程默认值 `1.0.2`，运行前按实际版本修改 |
| `brand_config` | 所选源码版本中的品牌 JSON 路径，留空使用原项目默认品牌 |
| `official_release` | 沿用项目的正式版标记，默认关闭 |
| `publish_github_release` | 构建成功后发布到本仓库的 Releases，默认关闭 |
| `build_update_bundles` | 生成签名更新包，默认关闭；需要另行配置签名 Secrets 和公钥变量 |
| `build_kylin` | 附加构建麒麟兼容包，默认关闭 |

默认只构建 Windows，以控制计算和产物存储用量。公开仓库使用标准 GitHub 托管 runner 的计算免费，但仍有任务时限、并发和存储等限制。公开状态下不保存依赖或 Rust/Tauri 编译缓存。普通桌面构建的编译、校验和打包步骤沿用源码仓库 `new-version` 分支的既有流程；麒麟流程也在本仓库执行。

## 下载和发布

本仓库的工作流、运行日志、Actions 产物和 Releases 对外可见，请勿在日志或附件中包含私有源码和敏感信息。

未勾选发布时，在对应成功运行页面的 **Artifacts** 下载安装包。临时产物保留 **1 天**，请及时下载。

勾选发布后，普通桌面构建成功时会在**本仓库**创建 `wanwei-v<版本号>` Release；同事仓库的源码、标签和 Releases 不会被写入。沿用原流程，`kylin` 单独构建模式仅上传临时产物。

多平台构建仍会消耗本账号的计算、缓存和产物存储。最近参考构建的 5 个安装包合计约 2.46 GB；选择 `all` 前应确认本账号额度和存储预算。缩短保留时间不会降低产物上传时所需的瞬时存储量。

## 可选配置

`DSH_ONEAPI_URL` 是本仓库的 Actions Variable；未设置时沿用原流程的 `http://ac.zjugis.com:3300`。需要其他服务地址时，先设置此变量再构建。

签名更新还需配置 `TAURI_SIGNING_PRIVATE_KEY`、`TAURI_SIGNING_PRIVATE_KEY_PASSWORD` Secrets 和 `DSH_DESKTOP_UPDATE_PUBLIC_KEY` Variable。源码仓库的 Secrets 不会自动复制到本仓库。

所有工作流均为手动触发；同事推送源码不会自动启动本仓库构建。本仓库不自动调整付费预算，不操作部署服务器、镜像仓库或数据库。
