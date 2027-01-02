# QQ 农场多账号挂机 + Web 面板

这里提供 QQ 农场助手的正式发布版和安装包。应用源码单独维护，此仓库不包含应用源码，也不需要部署者提供个人 GitHub 令牌。

当前正式版本：**v2027.01.02.2** · [版本与更新记录](https://github.com/Anrylin/qq-farm-bot/releases)

公开发布只展示版本号及通用发布提示，详细更新记录由私有源码仓库维护。

## 当前界面

以下为测试站当前页面截图，账号名称、头像及日志中的隐私信息已做遮挡。

| 登录页（桌面） | 农场概览（桌面） |
| --- | --- |
| ![桌面登录页](docs/images/login-desktop.png) | ![桌面农场概览](docs/images/overview-desktop.png) |

![活动中心](docs/images/activity-desktop.png)

<details>
<summary>手机端截图</summary>

| 登录页 | 农场概览 |
| --- | --- |
| <img src="docs/images/login-mobile.png" alt="手机登录页" width="320"> | <img src="docs/images/overview-mobile.png" alt="手机农场概览" width="320"> |

</details>

## 在线升级

检查更新无需密钥。每个正式版使用新的 **32 位更新密钥**，请向发布方索取目标版本的密钥。管理员从「设置 → 系统 → 版本与在线更新」检查并确认版本，在 HTTPS 面板输入密钥后安装。请勿将密钥写在命令或截图中。

**旧面板首次升级**请先按[部署说明](DEPLOY.md#旧面板首次升级)下载并校验新版安装包，再从新解压目录执行以下命令。把目录换成已有实例的实际路径，在终端按提示输入密钥。完成后即可在面板升级后续版本。

```bash
sudo bash install.sh --dir /opt/qqfarm --update
```

跨协议升级会重启会话服务，托管中的 QQ 账号可能需要重新扫码。请提前安排维护时间。

## 全新安装

需要 Linux amd64、systemd、Docker Engine、Docker Compose v2、Node.js 20+ 和 util-linux。全新安装无需版本密钥。请下载本仓库 Release 的安装包。

```bash
mkdir qqfarm-deploy
cd qqfarm-deploy
curl -fL --retry 3 -o qqfarm-deploy.tar.gz \
  https://github.com/Anrylin/qq-farm-bot/releases/latest/download/qqfarm-deploy.tar.gz
tar -xzf qqfarm-deploy.tar.gz
sudo bash install.sh --plan
sudo bash install.sh --bind 0.0.0.0 --port 3007
```

默认安装目录 `/opt/qqfarm`。首次登录为 `admin / admin`，请修改密码。已有实例请按上方步骤升级。

直连 GHCR 下载缓慢时，首次安装可在最后一条安装命令末尾加 `--image-mirror auto`。已有实例可在「镜像加速」里开启并保存预设列表。预设先尝试 `ghcr.nju.edu.cn`，再尝试 `ghcr.dockerproxy.net`，默认最后直连 GHCR。旧面板可按此顺序手动填写，详见[镜像加速说明](DEPLOY.md#ghcr-容器镜像加速)。

需要自动保留最近 3 份已登记的更新前备份时，已有实例请按[维护说明](DEPLOY.md)升级一次宿主机更新器。单独更新应用不会替换宿主机更新器，旧版未登记的备份仍需手动管理。

更新源保持 `Anrylin/qq-farm-bot`，镜像保持 `ghcr.io/anrylin/qq-farm-bot`。旧通用部署沿用原地址。源码仓库调整不会要求部署者登录 GitHub。

- [完整安装与维护说明](DEPLOY.md)
- [正式版下载](https://github.com/Anrylin/qq-farm-bot/releases/latest)
- [版本发布信息](RELEASE_NOTES.md)

本仓库只发布更新清单、安装工具、界面截图与预构建镜像地址。GitHub 自动生成的 Source code 压缩包也只包含这些发布文件，请部署网站时使用 `qqfarm-deploy.tar.gz`。
