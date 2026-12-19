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

1. 从发行页下载并安装 `Xyner-Nova-1.0.31.apk`。已安装同签名版本的用户可以覆盖更新。
2. 在 LSPosed 中启用 Xyner Nova，进入「作用域」，只勾选想增强的 App。例如，只用微信功能就只勾选微信。
3. 打开 Nova，登录账号并按提示完成授权。
4. 彻底关闭勾选的 App，重新打开后进入该 App 的 Nova 设置，开启需要的功能。

## 正式版 1.0.31

模块包名为 `cn.xyner.nova`，版本码为 `82`。[更新说明和校验文件](https://github.com/Xposed-Modules-Repo/cn.xyner.nova/releases/tag/82-1.0.31)与[原发布页](https://github.com/ALittle-Cool/Xyner-Nova-Public/releases/tag/v1.0.31)对应同一份 APK。

## 本次更新

1. **[修复]** 修复微信部分通知点击后无法正确跳转到对应会话的问题，标记已读与跳转现在同时生效。
2. **[优化]** 小红书笔记图片保存改为后台执行，大图不再阻塞界面，保存失败会提示原因。
3. **[修复]** 修复番茄小说升级后旧版翻页配置偶尔失效的问题，阅读设置现在自动迁移并立即生效。
4. **[优化]** 抖音直播间隐藏特效后低端机型帧率更稳定，长时间观看发热明显降低。
5. **[修复]** 修复 Soul 个别机型重启宿主后设备资料恢复默认的问题，所选资料冷启动即稳定生效。
6. **[优化]** 云备份合并存储各宿主功能配置，备份与恢复速度更快，占用空间明显减小。
7. **[修复]** 修复红果短剧观看进度偶尔记错集数的问题，续播现在准确回到上次退出位置。
8. **[优化]** 多邻国签到与奖励领取流程增加自动重试，网络波动时不再一次失败就中断。
9. **[修复]** 修复更新提醒在宿主功能全部关闭时偶尔不弹出的问题，检查更新与提醒恢复正常。

## English

1. **[Fix]** Fixed some WeChat notifications not opening the correct conversation when tapped. Marking messages as read and opening the conversation now work together.
2. **[Improvement]** Xiaohongshu note images are now saved in the background. Large images no longer block the interface, and failures show the reason.
3. **[Fix]** Fixed older page-turn settings occasionally becoming ineffective after a Fanqie Novel update. Reading settings now migrate automatically and take effect immediately.
4. **[Improvement]** Hiding effects in Douyin live rooms now provides more stable frame rates on lower-end devices and significantly reduces heating during extended viewing.
5. **[Fix]** Fixed Soul device profiles reverting to defaults after restarting the host on some devices. The selected profile now takes effect reliably on a cold start.
6. **[Improvement]** Cloud backup now consolidates feature settings across hosts, making backups and restores faster while using significantly less space.
7. **[Fix]** Fixed Hongguo Short Drama occasionally recording the wrong episode in viewing progress. Playback now resumes accurately where you left off.
8. **[Improvement]** Added automatic retries to Duolingo check-in and reward collection so that temporary network issues no longer interrupt the process after a single failure.
9. **[Fix]** Fixed update notifications occasionally not appearing when all host features were disabled. Update checks and notifications now work normally.

APK SHA-256

```text
a484a821b24b6680cc933f5be01628c51376001efa44d7b49bb502634c736e97
```
