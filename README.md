# 红星看看 · Hongxing Kanakan

全格式文件查看器（macOS）。

图片 / 视频 / 音频 / PDF / Office / Markdown / 代码 —— 一个窗口全看。

## 下载

到 [Releases](../../releases) 页面下载最新 `.dmg`。

## 安装

1. 下载 `红星看看-x.x.x.dmg`
2. 双击打开，把「红星看看」拖进 Applications
3. **第一次打开**：在 Finder 里右键点「红星看看」→ 选「打开」→ 对话框再点「打开」
4. 之后正常双击即可

### 用 Homebrew 安装（免右键）

```bash
brew install --cask sparkleego/starbox/hongxingkanakan
```

## 系统要求

- macOS 14.0（Sonoma）或更新
- Apple Silicon（arm64）

## 支持的格式

| 类别 | 数量 | 示例 |
|---|---|---|
| 图片 | 30 | jpg png heic webp avif svg psd raw |
| 视频 | 28 | mp4 mov mkv avi flv m2ts mxf rmvb |
| 音频 | 26 | mp3 flac wav aac ogg ape dsd |
| 文档 | 26 | pdf docx xlsx pptx epub mobi djvu |
| 文本/代码 | 70 | md json yaml xml swift py js ts go rs |

共 180 个扩展名。

## 截图权限说明

截图 / 录屏功能需要「屏幕录制」权限：

系统设置 → 隐私与安全性 → 屏幕录制 → 勾选「红星看看」→ **重启应用**

（macOS 强制要求授权后重启，不是 bug）

## 关于签名

本应用使用自签名证书分发（非 App Store）。

如果提示"无法验证开发者"，按上面第 3 步右键打开即可。

## 反馈

遇到问题请开 [Issue](../../issues)，附上：
- macOS 版本
- 问题描述
- 如果能复现，说明操作步骤
