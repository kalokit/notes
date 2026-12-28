---
title: "不用 Photoshop 怎么检查和修复真 300 DPI（macOS、Windows 与命令行实战）"
slug: "check-real-300dpi-without-photoshop"
description: "不装 Photoshop 也能在 1 分钟内验证图片原生像素与二进制 DPI 头信息：覆盖 macOS 预览/sips、Windows 属性/PowerShell，以及零重编码无损修复 300 DPI 头的命令行方案。"
keywords:
  - 不用 photoshop 检查 300 dpi
  - 72 dpi 改 300 dpi 无损修复
  - macos sips 查看 dpi
  - windows 查看图片 dpi
  - jpeg png 300 dpi 元数据修复
updated: "2026"
---

[English](./check-real-300dpi-without-photoshop.md) | 简体中文

# 不用 Photoshop 怎么检查和修复真 300 DPI（macOS、Windows 与命令行实战）

做数字装饰画或线下打印文件时，经常遇到一件让人摸不着头脑的事：明明导出了 `4800 × 7200 px` 的超清大图，上传到 Etsy 或打印店系统后，买家却发来截图提示**“Low resolution — 72 DPI（分辨率过低）”**。

其实查明原因并修好它，完全不需要订阅 Photoshop。用系统自带工具或轻量命令行，一分钟就能查清这张图是不是“真 300 DPI”，并且在**不重新压缩画质**的前提下无损修好 DPI 头信息。

---

## 1. 判断“真 300 DPI”必须同时过两关

看到文件标着 300 DPI 先别急着信，必须同时核对两件事：

1. **原生像素数（决定真实细节）：** 用像素宽高分别除以 `300`，就是 300 DPI 下能清晰印出的最大英寸尺幅。
   - 例如：`4800 × 7200 px ÷ 300 = 16 × 24 英寸`（真 300 DPI）。
   - 例如：`1200 × 1800 px ÷ 300 = 4 × 6 英寸`。就算强行把它的 DPI 元数据改成 `300`，也**不可能**凭空变出能印 `16 × 24 英寸` 海报的细节。
2. **文件内嵌的二进制 DPI 头（决定软件与打印店怎么读）：** JPEG 把物理密度写在 `JFIF APP0` 段里（有时 `EXIF APP1` 或 `APP13` 里还残留着另一个冲突值），PNG 则写在 `pHYs` 数据块里（`11811 像素/米 ≈ 300 DPI`）。浏览器 Canvas 导出和很多在线工具会直接剥离这些标记，或者写成默认的 `72` / `96 DPI`。

只要第一关通过（像素数够印目标尺幅），仅仅是第二关显示 `72` 或 `96 DPI`，你只需要做一次**无损二进制头修复**，完全不用重新导出或损失画质。

---

## 2. macOS 检查真 DPI（零安装）

### 方法 A：系统自带「预览」（图形界面）
1. 用 **预览（Preview）** 打开 JPEG 或 PNG 文件。
2. 按快捷键 **`⌘I`**（或菜单栏 `工具 → 显示检查器`）。
3. 在 **通用信息** 页同时核对 **图像大小**（像素数）与 **图像 DPI**（应显示 `300 像素/英寸`）。
4. 如果是 JPEG，再点开 **更多信息 → JFIF**（以及若存在则看 **EXIF**），确认两处元数据没有打架（例如 `JFIF = 300` 而 `EXIF = 72`）。

### 方法 B：系统自带 `sips` 命令（终端）
macOS 原生内置 `sips`，一条命令即可快速批量验图：

```bash
sips -g pixelWidth -g pixelHeight -g dpiWidth -g dpiHeight poster.jpg
```

一份合格 `16 × 24 英寸` 文件的典型输出：

```text
  pixelWidth: 4800
  pixelHeight: 7200
  dpiWidth: 300.000
  dpiHeight: 300.000
```

> **关于 `sips -s dpiWidth 300` 的提醒：** 虽然 `sips` 也能改写 DPI，但在处理 JPEG 时可能会触发重新编码，或遗留旧的 EXIF 密度字段。要做到字节级无损修复，建议使用专门的元数据头修补工具（见第 4 节）。

---

## 3. Windows 检查真 DPI（零安装）

### 方法 A：资源管理器「属性」（图形界面）
1. 右键点击图片文件，选择 **属性（Properties）**。
2. 切换到 **详细信息（Details）** 选项卡。
3. 向下翻到 **图像** 分组，核对三项：
   - **尺寸**（例如 `4800 × 7200`）
   - **水平分辨率**（`300 dpi`）
   - **垂直分辨率**（`300 dpi`）

如果尺寸足够大（如 `4800 × 7200`），但分辨率显示 `96 dpi` 或 `72 dpi`，说明文件缺少正确的 300 DPI 分辨率头。

### 方法 B：系统自带 PowerShell 一行脚本
在图片所在目录打开 PowerShell 运行：

```powershell
Add-Type -AssemblyName System.Drawing
$img = [System.Drawing.Image]::FromFile((Resolve-Path "poster.jpg"))
[PSCustomObject]@{
  WidthPx  = $img.Width
  HeightPx = $img.Height
  DpiX     = [Math]::Round($img.HorizontalResolution)
  DpiY     = [Math]::Round($img.VerticalResolution)
  MaxIn300 = "{0:N1} x {1:N1} in" -f ($img.Width / 300), ($img.Height / 300)
}
$img.Dispose()
```

---

## 4. 用开源命令行无损检查与修复 300 DPI（`kalokit/print-dpi`）

如果只为了把 `72 DPI` 改成 `300 DPI`，把 JPEG 放进修图软件重新点“另存为”，软件会把图像解码后再做一次有损压缩——既可能引入二次压缩噪点，还可能让文件体积莫名膨胀，反手撞上 Etsy 单文件 20 MB 上限。

既然 DPI 只是文件开头十几个字节的元数据，最干净的做法就是**只修补文件头，让压缩后的像素数据逐比特保持原样**：

- **JPEG：** 在 `JFIF APP0` 写入 `300 × 300 DPI`，同时清理或同步冲突的 `EXIF APP1` / `APP13` 分辨率标记，确保 macOS 预览、Windows 属性、Photoshop 和印刷厂 RIP 读到一致的 `300 DPI`。
- **PNG：** 写入或更新 `pHYs` 数据块为 `11811 × 11811 像素/米`（单位标记为米），并重新计算合法的 CRC32 校验码。

我们以 MIT 协议开源了零依赖工具 **[kalokit/print-dpi](https://github.com/kalokit/print-dpi)**（Node.js ≥ 20 CLI 与 ESM 库），专门解决这件事：一键检查 JPEG/PNG 全部 DPI 元数据、标出冲突字段、自动换算当前像素在 300 DPI 下能清晰印出哪些标准相框尺寸，并无损修补 300 DPI 头信息。

> **修复前的诚实原则：** 只有在原生像素真的够印目标尺寸（`英寸 × 300`）时才修成 `300 DPI`。如果原图只有 `1500 × 2100 px`，写成 `300 DPI` 后它代表的是一张锐利的 `5 × 7 英寸` 卡片，而不是 `16 × 24 英寸` 海报。

---

## 5. 如果还需要一次搞定 5 套比例打包

单张图片的查验与无损修头，用 `sips`、PowerShell 或 **[kalokit/print-dpi](https://github.com/kalokit/print-dpi)** 几秒就搞定。

如果你还要把单张母版画作一口气导出为 **5 套标准装饰画比例**（`2:3`、`3:4`、`4:5`、`ISO A`、`11×14`）、自动写入真 300 DPI 头、稳妥控在 Etsy 20 MB 上限内并附带英文买家尺寸指南 PDF，可以试试 **[KaloKit PrintPack](https://kalokit.com/printpack)**——全程浏览器本地运行，原图零上传。

---

*KaloKit 为独立软件工作室，与 Etsy, Inc. 无任何隶属、合作或背书关系。*
