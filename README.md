# Muvyo短剧

在 Muvyo 的 Vyo 虚拟库中浏览和播放短剧。当前支持七猫推荐、新剧、搜索和按集播放。

## 安装

1. 在 Muvyo 打开「设置中心 → 插件 → 第三方插件 → 插件仓库」，添加或刷新 [本仓库](https://github.com/balge/muvyo-addons)。
2. 在第三方插件列表安装「Muvyo短剧」。已安装 0.1.0 调试版时，选择更新到仓库版本。
3. 在插件设置填写 Muvyo 容器可访问的 NAS 服务地址，例如 `http://192.168.1.20:25567`。在「封面 & 虚拟库」新建虚拟库，选择「Muvyo短剧」为内容来源。

需要 Muvyo 4.0.8 或更新版本。[NAS 内容服务部署说明](https://gitee.com/balge/shortdrama/blob/7fe6637f5d2d5a88854592bc5042508370be4e68/mediavault/README.md)

## 授权访问的网站

Muvyo 插件访问「连接设置」中填写的 NAS 服务地址。NAS 服务访问以下 HTTPS 域名。

| 域名 | 用途 |
| --- | --- |
| `api-store.qmplaylet.com` | 七猫推荐、新剧、搜索和详情 |
| `api-read.qmplaylet.com` | 七猫分集目录与播放信息 |
| `cdn.wtzw.com` | 剧集封面 |
| `cdn-vod-playlet.wtzw.com` | 视频文件、HLS 清单和分片 |
| `api-gw.wtzw.com` | 标准 HLS 播放密钥 |

## 验证签名

使用 Muvyo 开发者页下载的签名工具，以及安装了 `cryptography` 的 Python。

```sh
python3 /path/to/mv_addon.py verify plugins/balge.rexshortdrama
python3 .claude/skills/muvyo-addon-publish/scripts/sign_index.py verify
```
