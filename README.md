# C站

竹下一刀魂的视频站，仿 B 站布局的静态站点：推荐、分区、播放页、弹幕、排行、搜索、UP 空间。

- 线上：https://acmagnus.github.io/c-site/
- 页面：单文件 `index.html`，无框架、无构建
- 数据：`index.html` 里的 `VIDEOS` 数组，改标题、封面、链接即可
- 弹幕：种子弹幕写在 `seeds`，用户发的存在浏览器 localStorage
- 播放量、弹幕数、点赞数为站内演示数据，不接后端

## 本地预览

```bash
python3 -m http.server 8899
# http://127.0.0.1:8899/
```

## 视频与封面

视频源在 CDN（`aka.doubaocdn.com`），封面同源；`assets/` 里是封面回退图和头像。

## 账号

- 用户名 + 密码注册。密码 PBKDF2-SHA256 加盐后存 localStorage，不保存明文
- 登录后可收藏、点赞、投币、关注、发弹幕；「我的」页看收藏 / 点赞 / 历史
- 纯静态站，没有后端：账号只存在本机浏览器，换设备或清缓存需要重新注册
