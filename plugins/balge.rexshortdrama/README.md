# Muvyo短剧

使用你有权访问的来源，在 Vyo 虚拟库浏览十个短剧平台的分类、搜索与分集。插件直接请求清单声明的站点，无需部署额外的内容服务。

## 安装

需要 Muvyo 4.0.8 或更新版本。在「设置中心 → 插件 → 第三方插件 → 插件仓库」刷新仓库，打开 Muvyo短剧，选择安装或更新并确认联网权限。然后在「封面 & 虚拟库」中选择「Muvyo短剧」和需要的分类。

红果和需要解密的抖音分集使用「播放服务地址」。将 Muvyo 服务端可访问的 `hongguo-api` 解密 MP4 服务地址填入插件设置，例如 `http://192.168.1.10:25566`。0.2.7 补齐红果 signed ByteDance 封面域名授权，并让缺失的分集封面回退作品详情封面；0.2.6 已移除本地视频转码开关和 FFmpeg/HLS 流程，始终通过 `/stream` 播放解密 MP4。其他平台和抖音普通 MP4 继续使用直链。未配置服务地址时仍可浏览、搜索和翻页。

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
| 红果 | `api5-normal-sinfonlineb.fqnovel.com`、`ib.snssdk.com`、`*.fqnovelpic.com`、`*.byteimg.com` |
| 抖音 | `api5-normal-c-hl.amemv.com`、`*.douyinpic.com`、`*.douyinvod.com` |

`*.` 为子域名规则。显式列出的两个 HTTP 地址由星芽提供。

## 第三方许可

### pako

```text
(The MIT License)

Copyright (C) 2014-2017 by Vitaly Puzrin and Andrei Tuputcyn

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```

### @noble/ciphers

```text
The MIT License (MIT)

Copyright (c) 2022 Paul Miller (https://paulmillr.com)
Copyright (c) 2016 Thomas Pornin <pornin@bolet.org>

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the “Software”), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```

### awasm-noble

```text
The MIT License (MIT)

Copyright (c) 2026 Paul Miller (https://paulmillr.com)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the “Software”), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```
