[English](./README.md) | 简体中文

# KaloKit 工程与产品笔记

来自独立软件工作室 [KaloKit](https://kalokit.com) 的一手工程记录、AI 工作流实测与产品思考。我们围绕真实日常问题做实用软件，覆盖 Web 应用、AI 辅助工作流、桌面效率工具与开源微工具。

## 已发布文章

- [为什么 `canvas.toBlob()` 会丢掉 300 DPI——以及如何在浏览器里写入规范的 JPEG 与 PNG 分辨率头](./browser-local-300dpi-jpeg-png-headers.zh-CN.md) — 详解 JPEG `JFIF APP0` 与 `EXIF APP1` / `APP13` 优先级陷阱、PNG `pHYs` 块与 CRC32 校验、Web Worker 内存边界，以及零依赖 TypeScript 完整实现。
- [Etsy 打印比例与 20 MB 限制：完整实用参考手册（2026）](./etsy-print-ratios-and-20mb-guide.zh-CN.md) — 覆盖 5 套主流相框比例（`2:3`、`3:4`、`4:5`、`ISO A`、`11×14`）的 300 DPI 像素对照表、裁切比例换算、JPEG/PNG 取舍，以及稳妥应对 Etsy 单次 5 文件 / 单文件 20 MB 上限的实操方案。
- [本地工具与云端软件：隐私取舍与诚实定价原则](./local-vs-cloud-pricing-principles.zh-CN.md) — 为什么零服务器本地工具适合一次性买断，为什么涉及 AI 与云端算力的工具更适合透明不过期积分包，以及如何判断一项任务该留在本地还是交给云端。

## 后续选题方向

- 多模态与编程类 AI 模型在文档处理、图像任务与真实工程流中的一手实测。
- 客户端浏览器引擎、轻量桌面工具与按量云端后端的架构实践。
- 以宽松协议开源的实用微工具与脚手架。

---

*KaloKit 为独立软件工作室，与 Etsy, Inc. 无任何隶属、合作或背书关系。*
