# 主页访问统计

主页底部的 **visitors around the world** 使用 Flag Counter，显示世界地图和累计浏览次数。
点击地图或 **View statistics** 打开公开统计页：<https://info.flagcounter.com/4Dt0>。

- **Pageviews**：计数图片加载产生的浏览次数，刷新主页也可能增加。
- **Visitors / 国家分布**：根据访问 IP 推算国家或地区；默认同一访客每天计一次，不能当作累计独立人数。
- 只统计主页，不统计其他页面、PDF 下载或 GitHub 仓库浏览；没有个人身份、原始 IP 列表或逐页访问记录。
- 统计从接入开始，无法恢复历史访问。初期可能包含创建或上线验证产生的访问。
- VPN、代理、缓存、广告拦截和网络故障会影响位置或计数，数字是参考值。

## 配置与维护

`_config.yml` 的 `visitor_statistics` 保存开关、图片地址和统计页地址。
将 `enabled` 设为 `false` 可关闭展示和计数。保留当前计数器地址才能保留累计数据；重新创建计数器会从头计数。

`_includes/visitor_statistics.liquid` 仅在 `JEKYLL_ENV=production` 时渲染，由主页布局引入一次。
图片使用 eager 加载，访客无需滚动到页面底部就能计数。日常本地预览不会加载远程计数图片；使用生产模式预览会计数。
第三方服务不可用时，主页仍正常显示，统计链接和图片替代文字保留。

此计数器通过免注册流程创建，无需密码或密钥，统计公开。可在统计页底部使用 **Ignore this browser** 排除自己的浏览器。
免费统计服务及可用性由 Flag Counter 提供；详情见其 [FAQ](https://flagcounter.com/faq.html) 和 [隐私说明](https://flagcounter.com/privacy.html)。
