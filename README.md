# Xyner Nova

Xyner Nova 是一个 LSPosed 模块，支持 **21 款 Android 应用**。你可以给微信会话分组，让抖音播完自动切到下一条，或把小红书 Live 照片保存到相册。各 App 可以单独设置，也能备份和恢复配置。

[下载最新版](https://github.com/Xposed-Modules-Repo/cn.xyner.nova/releases/latest) · [更多功能与包名](https://github.com/ALittle-Cool/Xyner-Nova-Public#主要功能) · [使用帮助](https://github.com/ALittle-Cool/Xyner-Nova-Public/blob/main/SUPPORT.md) · [反馈问题](https://github.com/ALittle-Cool/Xyner-Nova-Public/issues/new/choose)

## LSPosed 提示「已废弃」还能用吗？

> 此模块使用了已废弃且即将移除的功能，请联系作者或考虑替代方案

**可以继续使用。** 这是 LSPosed 对旧版 Xposed 接口的兼容性提醒。只要当前框架仍支持该接口，且目标 App 能正常加载 Nova，这条提示本身就不影响使用，无需因此卸载或重装。

## 支持哪些 App，能做什么？

使用前需要登录 Nova 账号。下面列出各 App 的常用功能，实际可用项目取决于 App 版本、适配情况和账号权益。

### 聊天与社交

- **微信**　给会话分组，按关键词过滤朋友圈，上传原图，开启朋友圈防撤回。
- **Soul**　筛选动态，自定义私聊气泡，收藏聊天语音，批量清除未读标记。
- **陌陌**　调整底部导航栏和聊天气泡，把语音消息转成文字。

### 视频与短剧

- **抖音、抖音极速版**　自动翻页、倍速播放，点赞或关注前再次确认，减少误触。
- **快手、快手极速版**　筛选首页和精选推荐，保存无水印视频。
- **TikTok**　沉浸式全屏播放，自动翻页，设置播放倍速。
- **红果短剧**　自动选择最高画质，隐藏底部商城入口。
- **西瓜视频**　跳过开屏广告，保存无水印视频。

### 图文与社区

- **小红书**　保存无水印 Live 照片，在兼容的相册中保留动态效果。
- **百度贴吧**　自动为关注的贴吧签到，关闭签到广告。
- **皮皮虾**　自定义顶部频道、评论样式和评论尾巴。
- **皮皮搞笑**　过滤广告，保存无水印视频。
- **最右**　显示评论时间，移除评论区广告。

### 阅读、学习与工具

- **番茄小说、番茄畅听**　调整本地 VIP 状态，原账号的会员权益不变。
- **七猫免费小说**　跳过启动广告。
- **盐言故事**　导出正文，允许阅读时截图。
- **多邻国**　故事题和电台听辨题答错后也能继续练习。
- **ES 文件浏览器**　跳过开屏广告。

## 安装和启用

需要 Android 9 及以上系统，以及兼容传统 Xposed 接口的框架（Xposed API 93 及以上）。

1. 从发行页下载并安装 `Xyner-Nova-1.0.30.apk`。已安装同签名版本的用户可以覆盖更新。
2. 在 LSPosed 中启用 Xyner Nova，进入「作用域」，只勾选想增强的 App。例如，只用微信功能就只勾选微信。
3. 打开 Nova，登录账号并按提示完成授权。
4. 彻底关闭勾选的 App，重新打开后进入该 App 的 Nova 设置，开启需要的功能。

## 正式版 1.0.30

模块包名为 `cn.xyner.nova`，版本码为 `81`。[更新说明和校验文件](https://github.com/Xposed-Modules-Repo/cn.xyner.nova/releases/tag/81-1.0.30)与[原发布页](https://github.com/ALittle-Cool/Xyner-Nova-Public/releases/tag/v1.0.30)对应同一份 APK。

## 本次更新

- [适配] 适配抖音 41.6.0，更新清爽界面、密友分享和热启动广告处理。
- [适配] 适配抖音极速版 41.6.0，更新图集转视频保存。
- [适配] 适配番茄免费小说 7.4.9.32。
- [适配] 适配番茄畅听 6.8.6.32。
- [适配] 适配百度贴吧 23.0.1.0。
- [适配] 适配红果免费短剧 7.4.9.32。
- [适配] 适配快手 14.11.20.51705。
- [适配] 适配快手极速版 14.11.20.12170。
- [适配] 适配小红书 9.59.0。
- [适配] 适配皮皮虾 6.7.0。
- [适配] 适配西瓜视频 10.9.0。
- [适配] 适配皮皮搞笑 2.99.413。
- [适配] 适配最右 7.5.10。
- [适配] 适配七猫免费小说 8.13.5。
- [适配] 适配 Soul 6.46.0，更新语音动态发布。
- [适配] 适配陌陌 9.23.8，更新去开屏广告。
- [新增] 新增 HTML 系统公告，每次正常打开 Nova 时展示，授权入口跳过。
- [修复] 修复部分应用适配进度显示 0/0 的问题。
- [修复] 修复抖音及极速版图集图片格式错误、保存失败却提示成功，以及下载提示显示资源编号的问题。
- [修复] 修复抖音退出密友聊天后未自动隐藏的问题。
- [修复] 修复微信密友冷启动隐藏状态失效、误恢复手动隐藏的聊天，以及显示命令遗漏密码验证的问题。
- [修复] 修复微信下载重定向的文件名与扩展名，同名文件自动编号保存。
- [优化] 优化微信自动查看原图时的连续翻页响应。

## English

- [Compatibility] Updated Douyin 41.6.0 support for the clean interface, close-friend sharing, and warm-start ad handling.
- [Compatibility] Updated Douyin Lite 41.6.0 support for saving photo collections as videos.
- [Compatibility] Updated support for Fanqie Novel 7.4.9.32.
- [Compatibility] Updated support for Fanqie Changting 6.8.6.32.
- [Compatibility] Updated support for Baidu Tieba 23.0.1.0.
- [Compatibility] Updated support for Hongguo Short Drama 7.4.9.32.
- [Compatibility] Updated support for Kuaishou 14.11.20.51705.
- [Compatibility] Updated support for Kuaishou Lite 14.11.20.12170.
- [Compatibility] Updated support for Xiaohongshu 9.59.0.
- [Compatibility] Updated support for Pipixia 6.7.0.
- [Compatibility] Updated support for Xigua Video 10.9.0.
- [Compatibility] Updated support for Pipigaoxiao 2.99.413.
- [Compatibility] Updated support for Zuiyou 7.5.10.
- [Compatibility] Updated support for Qimao Novel 8.13.5.
- [Compatibility] Updated voice-post publishing support for Soul 6.46.0.
- [Compatibility] Updated splash-ad removal support for MOMO 9.23.8.
- [Added] Added HTML announcements when Nova opens normally; authorization entry points skip them.
- [Fixed] Fixed adaptation progress showing 0/0 in some apps.
- [Fixed] Fixed incorrect gallery image formats, false save-success messages, and resource numbers appearing in download messages in Douyin and Douyin Lite.
- [Fixed] Fixed close-friend chats remaining visible after exiting in Douyin.
- [Fixed] Fixed WeChat close-friend visibility after a cold start, unintended restoration of manually hidden chats, and missing password verification for the reveal command.
- [Fixed] Fixed filenames and extensions for redirected WeChat downloads; duplicate filenames now receive numbered suffixes.
- [Improved] Improved consecutive image-swiping responsiveness when automatically viewing original images in WeChat.

APK SHA-256

```text
69621d33dd106f2364494c1f6220ee1f9e8721968a386908679d7a3cba52d9e4
```
