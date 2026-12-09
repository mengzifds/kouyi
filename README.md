# 离线口译 Kouyi

**完全离线的双向口译 App**：中文 ↔ 英文，语音识别（ASR）、机器翻译（MT）、语音合成（TTS）全部在手机本地运行。

**不申请网络权限** —— 装好后把手机开飞行模式，它照样能听、能翻、能说。

---

## 当前版本 v5.0.2

| 项目 | 值 |
|---|---|
| 包名 | `com.nazha.kouyi` |
| versionName / versionCode | `5.0.2-local` / `132` |
| 安装包大小 | **1,680,993,568 字节（1.57 GiB）** |
| 安装后占用 | 约 **3.3 GB**（APK 内一份 + 首启解包一份） |
| 权限 | **仅 `RECORD_AUDIO`**（无 INTERNET / 无存储 / 无位置） |
| 架构 | **仅 `arm64-v8a`**（64 位设备） |
| targetSdk | 34（Android 14） |
| sha256 | `c20593e4b5c412faed2dfe9e9f6968bbd4cdc8a7fcf74445bfbd4fbb1cc4cdaa` |

## 下载

👉 **最新版请到 [Releases](../../releases/latest)** 页面下载 `kouyi-arm64-v8a-*.apk`。

**国内网络打不开 GitHub 时**，可用百度网盘镜像（同一个包）：
[pan.baidu.com/s/1XF7YYbONYhtkK0DPOmkuGg](https://pan.baidu.com/s/1XF7YYbONYhtkK0DPOmkuGg?pwd=05el) 提取码 `05el`

国内镜像说明页（Gitee，秒开）：[gitee.com/mengzishuxue/kouyi](https://gitee.com/mengzishuxue/kouyi)

下载后建议先校验：

```bash
sha256sum kouyi-arm64-v8a-v5.0.2-local.apk
```

## 安装前提（三条，缺一不可）

1. **Android 8.0 及以上**
2. **64 位（arm64）设备** —— 本包不含 32 位库，老设备装不上
3. **可用存储 ≥ 3.5 GB** —— 安装包 1.6 GB + 首启解包 1.5 GB

首次启动会解包模型，**需要 2-4 分钟，请勿退出**，页面有进度提示。

## 为什么这么大

模型全部内置，不联网下载：

| 组成 | 体积 |
|---|---:|
| 翻译模型（Hy-MT3，q3km GGUF） | 907 MB |
| 语音识别（SenseVoice） | 228 MB |
| 语音合成（Melo 中文/中英混 + Piper 英文双音色） | 335 MB |
| 声纹模型（多人口语区分） | 52 MB |
| 运行时与界面 | 96 MB |

全部为 **fp32 / 未量化** 的语音合成权重 —— int8 量化会在 8–12 kHz 产生金属噪声，实测确认后已弃用。

## 不联网的证据（可自己查）

```bash
aapt dump badging kouyi-arm64-v8a-v5.0.2-local.apk | grep uses-permission
# 只会输出：android.permission.RECORD_AUDIO
```

包内无广告 SDK、无统计 SDK、无任何上报地址。

## 隐私

- 麦克风音频**仅在设备内存中处理**，不存储、不写入文件、不上传
- 声纹样本仅保存在本机应用私有目录，用于区分「我」和「对方」
- 完整说明见 [隐私政策](privacy.html)

## 更新方式

因为不联网，**没有应用内自动更新**。新版本会发布在本仓库 Releases，下载后**直接覆盖安装**（同一签名，不要先卸载，卸载会清掉已解包的模型，重装要再等 2-4 分钟）。

## 许可

本应用为**闭源分发**，保留所有权利（All rights reserved）。
第三方组件与其许可证见 [开源组件声明](opensource.html)。

## 反馈

Issues 里提，或邮件联系（见页面底部）。
