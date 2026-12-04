# Muvyo短剧

使用你有权访问的来源，在 Vyo 虚拟库浏览十个短剧平台的分类、搜索与分集。插件直接请求清单声明的站点，无需部署额外的内容服务。

## 安装

需要 Muvyo 4.0.8 或更新版本。在「设置中心 → 插件 → 第三方插件 → 插件仓库」添加或刷新[插件仓库](https://github.com/balge/muvyo-addons)，打开 Muvyo短剧，选择安装或更新并确认联网权限。然后在「封面 & 虚拟库」中选择「Muvyo短剧」和需要的分类。

红果和需要解密的抖音分集使用「播放服务地址」。把 `hongguo-api` 更新为内置 FFmpeg 的镜像后，将 Muvyo 服务端可访问的同一个地址填入插件设置；关闭或开启「本地视频转码」都不需要第二个容器或端口。其他平台和抖音普通 MP4 继续使用直链。未配置服务地址时仍可浏览、搜索和翻页。

## 授权网站

| 平台 | 授权域名规则 |
| --- | --- |
| 七猫 | `*.qmplaylet.com`、`*.wtzw.com` |
| 星芽 | `app.whjzjx.cn`、`u.shytkjgs.com`、`qiniu.rongjuwh.cn`、`http://qcapp.xingya.com.cn`、`http://qiniu.jxkfxz.com` |
| 喜番 | `tube.e.kuaishou.com`、`*.adukwai.com` |
| 河马 | `www.kuaikaw.cn`、`freevideo.zqqds.cn`、`seoali.zqkanshu.com`、`*.cbread.cn` |
| 好看 | `sv.baidu.com`、`*.bdstatic.com` |
| 围观 | `api.drama.9ddm.com`、`*.cdn.drama.9ddm.com` |
| 柚漫 | `yo.baidu.com`、`*.bdstatic.com` |
| 火龙 | `pbacc.kairos.qq.com`、`h5vv6.video.qq.com`、`*.tc.qq.com`、`vcover-vt-pic.puui.qpic.cn` |
| 红果 | `api5-normal-sinfonlineb.fqnovel.com`、`ib.snssdk.com`、`*.fqnovelpic.com`、`p3-novel.byteimg.com`、`p6-novel.byteimg.com` |
| 抖音 | `api5-normal-c-hl.amemv.com`、`*.douyinpic.com`、`*.douyinvod.com` |

`*.` 为子域名规则。显式列出的两个 HTTP 地址由星芽提供。

[插件文档和第三方许可](plugins/balge.rexshortdrama/README.md)
