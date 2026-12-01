# Muvyo短剧

通过 Vyo 虚拟库浏览和播放自建短剧服务提供的内容。当前支持七猫推荐、新剧、搜索和按集播放。

1. 在 NAS 启动自建内容服务。
2. 打开「Muvyo短剧」设置，填写 Muvyo 容器可访问的服务地址，例如 `http://192.168.1.20:25567`。
3. 在「封面 & 虚拟库」创建虚拟库，选择「Muvyo短剧」及默认分类。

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
