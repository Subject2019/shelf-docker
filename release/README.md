# release — Android 安装包

> 主项目源码已开源：[Subject2019/shelf](https://github.com/Subject2019/shelf)。Android 壳的构建说明见主项目 [`android-pwa/README.md`](https://github.com/Subject2019/shelf/blob/main/android-pwa/README.md)。

| 文件 | 说明 |
|---|---|
| `shelf-1.0.4.apk` | Android WebView 壳，版本 1.0.4，包名 `com.shelf.pwa`，3.4 MB，release 签名；修复长章节名导致播放页横向溢出 |
| `shelf-1.0.4.apk.sha256` | SHA-256 校验值 |
| `shelf-1.0.3.apk` | 上一版，供回滚 |
| `shelf-1.0.3.apk.sha256` | 上一版 SHA-256 校验值 |

## 安装

1. 下载 `shelf-1.0.4.apk` 到手机；
2. 允许「未知来源」安装；
3. 首次启动填写 shelf 服务器地址，例如 `http://192.168.1.10:8080`；
4. Android 13+ 首次启动需允许通知权限，否则状态栏/锁屏不会出现媒体卡片。

安装前可校验：

```bash
sha256sum -c shelf-1.0.4.apk.sha256
```

> 这是 **release 签名**包。之前安装过 debug 版的设备，需要先卸载旧 App 再安装。
