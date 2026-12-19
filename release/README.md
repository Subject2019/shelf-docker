# release — Android 安装包

> 主项目源码已开源：[Subject2019/shelf](https://github.com/Subject2019/shelf)。原生 Android 客户端构建说明见主项目 [`android/README.md`](https://github.com/Subject2019/shelf/blob/main/android/README.md)。

| 文件 | 说明 |
|---|---|
| `shelf-1.0.4.apk` | 原生 Android App（Compose），版本 1.0.4 / versionCode 104，包名 `com.echoshelf.app`，约 14 MB，release 签名；支持按章节切片下载与离线播放 |
| `shelf-1.0.4.apk.sha256` | SHA-256 校验值 |
| `shelf-1.0.3.apk` | 上一版 WebView 壳，供回滚 |
| `shelf-1.0.3.apk.sha256` | 上一版 SHA-256 校验值 |

## 安装

1. 下载 `shelf-1.0.4.apk` 到手机；
2. 允许「未知来源」安装；
3. 首次启动填写 shelf 服务器地址，例如 `http://192.168.1.10:8080`；
4. Android 13+ 首次启动建议允许通知权限，以便显示状态栏/锁屏媒体卡片。

安装前可校验：

```bash
sha256sum -c shelf-1.0.4.apk.sha256
```

> 这是 **release 签名**包。之前安装过 debug 签名原生版（`com.echoshelf.app`）的设备，需要先卸载旧 App 再安装；旧 WebView 壳（`com.shelf.pwa`）包名不同，可与新 App 并存。离线下载/未下载章节在线播放需要服务端开启 `enable_chapter_cache` 并具备 ffmpeg。
