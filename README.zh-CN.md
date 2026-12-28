[English](./README.md) | 简体中文

# KaloKit 工程与产品笔记

来自独立软件工作室 [KaloKit](https://kalokit.com) 的一手工程记录、数字打印实操参考、AI 工作流实测与产品思考。我们围绕真实日常问题做安静好用的软件，覆盖 Web 应用、AI 辅助工作流、桌面效率工具与开源微工具。

## 已发布文章（共 5 篇中英双语指南）

- [数字装饰画打印尺寸速查卡：5 套标准比例、300 DPI 像素与相框对照表](./wall-art-print-size-cheat-sheet.zh-CN.md) — 单页案头速查表：涵盖 5 套标准比例（`2:3`、`3:4`、`4:5`、`ISO A`、`11×14`）的 300 DPI 像素、宜家/美标/欧标相框映射、裁切安全边距，以及可直接复制的英文商品页尺寸说明。
- [不用 Photoshop 怎么检查和修复真 300 DPI（macOS、Windows 与命令行实战）](./check-real-300dpi-without-photoshop.zh-CN.md) — 借助 macOS 预览/`sips`、Windows 属性/PowerShell 或零依赖开源命令行 [`kalokit/print-dpi`](https://github.com/kalokit/print-dpi)，一分钟核对原生像素与二进制 DPI 头并无损修补。
- [为什么 `canvas.toBlob()` 会丢掉 300 DPI——以及如何在浏览器里写入规范的 JPEG 与 PNG 分辨率头](./browser-local-300dpi-jpeg-png-headers.zh-CN.md) — 详解 JPEG `JFIF APP0` 与 `EXIF APP1` / `APP13` 优先级陷阱、PNG `pHYs` 块与 CRC32 校验、Web Worker 内存边界，以及零依赖 TypeScript 完整实现。
- [Etsy 打印比例与 20 MB 限制：完整实用参考手册（2026）](./etsy-print-ratios-and-20mb-guide.zh-CN.md) — 覆盖 5 套主流相框比例的 300 DPI 像素对照表、裁切比例换算、JPEG/PNG 取舍，以及稳妥应对 Etsy 单次 5 文件 / 单文件 20 MB 上限的实操方案。
- [本地工具与云端软件：隐私取舍与诚实定价原则](./local-vs-cloud-pricing-principles.zh-CN.md) — 为什么零服务器本地工具适合一次性买断，为什么涉及 AI 与云端算力的工具更适合透明不过期积分包，以及如何判断一项任务该留在本地还是交给云端。

## 问答交流与选题建议

如果你对打印尺寸、DPI 文件头、纯本地浏览器工具或独立软件架构有任何疑问、勘误或想看的主题，欢迎直接前往 **[GitHub Discussions](https://github.com/kalokit/notes/discussions)** 发帖交流，有价值的问答我们会持续整理回专栏。

---

*KaloKit 为独立软件工作室，与 Etsy, Inc. 无任何隶属、合作或背书关系。*
