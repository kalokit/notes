---
title: "浏览器纯本地 PDF 签字盖章：坐标轴变换、2x HiDPI 透明裁边与边界钳位实战"
slug: "offline-pdf-signing-coordinates"
description: "拆解浏览器纯本地 PDF 签字与盖章的核心工程细节：DOM 左上角到 PDF MediaBox 左下角 Y 轴坐标变换、2x HiDPI 手写板透明白边自动裁切、0.08–0.75 等比缩放与页面边界钳位、面向裁剪页/旋转页的进阶扩展，以及合同零上传的隐私边界。"
keywords:
  - 浏览器本地 PDF 签字
  - DOM 转 PDF 坐标变换
  - pdf-lib drawImage Y 轴翻转
  - canvas 手写板 HiDPI 透明裁边
  - 合同零上传隐私保护
updated: "2026"
---

[English](./offline-pdf-signing-coordinates.md) | 简体中文

# 浏览器纯本地 PDF 签字盖章：坐标轴变换、2x HiDPI 透明裁边与边界钳位实战

给一份两页的保密协议、租房补充条款或外包服务合同签个字、盖个章，本不该逼着你把敏感文件上传到陌生第三方服务器，更不该为了签一次名注册一堆账号。

现代浏览器完全可以把 PDF 渲染、笔迹裁切与 PNG 签章压入留在本地内存里完成，全程零上传。但只要你亲手写过纯前端 PDF 签字工具，几乎一定会撞上这四个典型工程坑：

1. 导出的签名总是**往上偏了一整个签名高度**，正好糊在签名横线上方的正文上；
2. 手写笔迹在预览里看着还行，**一放大或打印就满是锯齿发虚**；
3. 画板四周大片看不见的透明留白，导致**拖拽对齐手感极差、贴不到页面边缘**；
4. 在横版页面上拉大高窄印章，或者贴边缩放时，签章**越出页面边界被裁切**。

这篇文章把解决这四个问题的核心数学公式、HiDPI 透明裁边与等比边界钳位实现一次讲透，并补充针对特殊裁剪页/旋转页的进阶扩展思路。

---

## 1. DOM 左上角 vs. PDF 左下角：坐标轴变换数学

浏览器端编辑 PDF 最大的错位来源，是前端预览覆盖层与 PDF 文件标准对原点 `(0, 0)` 和 `Y` 轴方向的定义完全相反：

```text
浏览器 DOM 覆盖层（CSS 像素）                PDF 页面空间（pt，1 pt = 1/72 英寸）

(0,0) ───────────► +X                     +Y ▲
  │   ┌───────┐                              │   ┌───────┐
  │   │ 签章  │  锚点 = 左上角                │   │ 签章  │
  ▼   └───────┘                              │   └───────┘  锚点 = 左下角
 +Y                                       (0,0) ───────────► +X
```

### 经典的 Off-by-Height（少减一个高度）陷阱

在 DOM 里，一个位于 `(x, y)`、尺寸为 `(w, h)` 的元素以**左上角**为锚点；而在 PDF（如 `pdf-lib` 的 `page.drawImage()` 或底层 `cm` 变换矩阵）里，`(x, y)` 指定的是图片**左下角**的位置。

如果随手写成 `pdfY = pageHeight - y * pageHeight`，签名就会向上错位整整一个 `drawHeight`——稳稳盖在签名横线上方的正文文字上。

工程上最佳实践是：**前端交互态一律只存归一化 `[0, 1]` 比例坐标**（`x`、`y`、`width` 以及裁切后 PNG 的真实纵横比 `aspectRatio = imgW / imgH`），不存绝对 CSS 像素。这样用户在 `100%` 与 `150%` 缩放之间切换或拉动窗口时零漂移；导出时再基于 `page.getSize()`（PDF MediaBox 点尺寸）一次性换算：

```text
drawWidth        = width * pageWidth
drawHeight       = drawWidth / aspectRatio
normalizedHeight = drawHeight / pageHeight

pdfX = x * pageWidth
pdfY = pageHeight - (y + normalizedHeight) * pageHeight
```

### MediaBox 坐标变换实现（TypeScript）

```ts
export interface SignaturePlacement {
  x: number;           // [0, 1]，距页面左边缘的比例
  y: number;           // [0, 1]，距页面上边缘的比例
  width: number;       // [0.08, 0.75]，占页面宽度的比例
  aspectRatio: number; // 裁切后 PNG 的原始宽 / 高
}

export interface PdfBoxRect {
  x: number;
  y: number;
  width: number;
  height: number;
  normalizedHeight: number;
}

/**
 * 将相对页面左上角的归一化签章坐标转换为 PDF 左下角坐标系（pt，基于 page.getSize() MediaBox）：
 * pdfY = pageHeight - (y + normalizedHeight) * pageHeight
 */
export function computePdfPlacementRect(
  placement: SignaturePlacement,
  pageWidth: number,
  pageHeight: number,
): PdfBoxRect {
  const safeAspect = Math.max(0.1, placement.aspectRatio);
  const drawWidth = placement.width * pageWidth;
  const drawHeight = drawWidth / safeAspect;
  const normalizedHeight = drawHeight / pageHeight;

  const pdfX = placement.x * pageWidth;
  const pdfY = pageHeight - (placement.y + normalizedHeight) * pageHeight;

  return { x: pdfX, y: pdfY, width: drawWidth, height: drawHeight, normalizedHeight };
}
```

### 面向裁剪页与旋转页的进阶扩展（Edge-Case Extension）

对于常见的办公软件导出合同、发票与表单，可见区域 `CropBox` 通常与 `MediaBox` 重合、原点在 `(0, 0)` 且无旋转，直接用 `page.getSize()` 即可准确摆放位置。

如果你的工具需要重点适配**印前裁切稿或横向扫描件 PDF**，可以在上述基础变换上增加两项进阶扩展：
- **非零 `CropBox` 偏移（`page.getCropBox()`）：** 部分扫描版或印刷排版的 PDF 在更大的 `MediaBox` 内裁出可见区域（例如 `CropBox = [36, 36, 576, 756]`）。渲染器只展示 `CropBox`，此时改用 `pdfX = cropBox.x + x * cropBox.width` 与 `pdfY = cropBox.y + cropBox.height - (y + normalizedHeight) * cropBox.height` 可消除半英寸左右的整体偏移。
- **页面 `/Rotate` 旋转（`page.getRotation().angle`）：** 当扫描页带 `90°`、`180°` 或 `270°` 旋转元数据时，阅读器会自动摆正显示，但底层 PDF 坐标系仍处于未旋转态。扩展时需按旋转角把 `(x, y)` 映射进旋转坐标系，并在 `drawImage()` 中同步传入 `rotate: degrees(angle)`。

---

## 2. 2x HiDPI 手写板与透明白边自动裁切

### 为什么 1x 画板签出来的字一放大就糊

常见签名弹窗的画板大概是 `480 × 180` CSS 像素。如果底层位图也只按 `480 × 180` 采样，嵌进 300 DPI 打印合同里稍微放大，斜笔画立刻变成满屏阶梯锯齿。

解法很直接：无论用户用的是普通 1080p 显示器还是 Retina 屏，**画板内部像素缓冲都至少按 `2x` 保底**（高分屏按实际 `devicePixelRatio`）：

```ts
export function setupHiDpiPad(
  canvas: HTMLCanvasElement,
  cssWidth: number,
  cssHeight: number,
): CanvasRenderingContext2D {
  const dpr = Math.max(window.devicePixelRatio || 1, 2);
  canvas.style.width = `${cssWidth}px`;
  canvas.style.height = `${cssHeight}px`;
  canvas.width = Math.round(cssWidth * dpr);
  canvas.height = Math.round(cssHeight * dpr);

  const ctx = canvas.getContext("2d");
  if (!ctx) throw new Error("无法获取 2D 画布上下文。");

  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  ctx.lineCap = "round";
  ctx.lineJoin = "round";
  ctx.lineWidth = 2.4;
  return ctx;
}
```

另外两个小细节同样决定手写体验：
- 给画板加上 CSS `touch-action: none`，防止手机触摸屏或触控板写竖画时带着整个页面一起滚动；
- 采样点之间用二阶贝塞尔中点插值（`ctx.quadraticCurveTo(prev.x, prev.y, midX, midY)`）代替折线 `lineTo`，快速连笔写草书才不会出现生硬折角。

### 自动裁掉多余透明白边

真实用户几乎不会把整个画板从左填满到右——大家通常只在中间签一个紧凑的名字，周围 60%–75% 全是透明空白像素。

如果不裁边直接把整张画板嵌进 PDF：
- 拖拽缩放手柄离真实笔迹隔着老远，对准签名横线非常别扭；
- 还没把笔迹拖到页边，看不见的透明外框先撞墙卡住了；
- 纵横比计算被空白区域污染，无法反映真实笔迹比例。

导出前扫描一次 Alpha 通道、切出紧致笔迹包围盒，耗时仅几毫秒：

```ts
export interface RenderedSignAsset {
  pngDataUrl: string;
  width: number;
  height: number;
  aspectRatio: number;
}

export function cropCanvasToPng(
  source: HTMLCanvasElement,
  padding = 12,
  alphaThreshold = 8,
): RenderedSignAsset | null {
  const { width, height } = source;
  const ctx = width > 0 && height > 0 ? source.getContext("2d", { willReadFrequently: true }) : null;
  if (!ctx) return null;

  const { data } = ctx.getImageData(0, 0, width, height);
  let minX = width;
  let minY = height;
  let maxX = -1;
  let maxY = -1;

  for (let y = 0; y < height; y += 1) {
    const rowOffset = y * width * 4;
    for (let x = 0; x < width; x += 1) {
      if (data[rowOffset + x * 4 + 3]! > alphaThreshold) {
        if (x < minX) minX = x;
        if (x > maxX) maxX = x;
        if (y < minY) minY = y;
        if (y > maxY) maxY = y;
      }
    }
  }

  // 空画板（没有任何可见笔迹）直接返回 null，避免生成 0x0 损坏 PNG。
  if (maxX < minX || maxY < minY) return null;

  const cropX = Math.max(0, minX - padding);
  const cropY = Math.max(0, minY - padding);
  const cropW = Math.min(width - cropX, maxX - minX + 1 + padding * 2);
  const cropH = Math.min(height - cropY, maxY - minY + 1 + padding * 2);

  const out = document.createElement("canvas");
  out.width = cropW;
  out.height = cropH;
  const outCtx = out.getContext("2d");
  if (!outCtx) return null;

  outCtx.drawImage(source, cropX, cropY, cropW, cropH, 0, 0, cropW, cropH);
  return {
    pngDataUrl: out.toDataURL("image/png"),
    width: cropW,
    height: cropH,
    aspectRatio: cropW / Math.max(1, cropH),
  };
}
```

这里的 `alphaThreshold = 8` 能滤掉极低透明度的抗锯齿残影（`alpha = 1..3`），避免裁切框虚胖；同时四周保留 `12px` 均匀留白（2x 画布下对应 `6` CSS 像素），防止圆角笔锋贴边被切平。

---

## 3. 签章等比缩放与页面边界钳位（`0.08–0.75`）

把裁切好的手写签名、日期章或印章放上 PDF 预览页后，拖拽与缩放必须死守三条不变量：

1. **锁死原始纵横比。** 归一化高度必须严格由 `width`、签章自身 `aspectRatio` 和页面纵横比 `pageAspectRatio = pageWidth / pageHeight` 推导：
   ```text
   normH = (width / aspectRatio) * pageAspectRatio
   ```
2. **防高窄印章在横版页越界。** 单纯把 `width` 限制在 `[0.08, 0.75]` 还不够：如果一枚高窄竖章（`aspectRatio = 0.4`）落在横向页面（`pageAspectRatio = 1.414`）上，哪怕 `width = 0.4`，算出的 `normH = (0.4 / 0.4) * 1.414 = 1.414 > 1.0` 照样捅穿页底。先算 `maxWidth = Math.min(0.75, safeAspect / safePageAspect)`，再取 `minWidth = Math.min(0.08, maxWidth)`，即可在任意印章比例与横竖页组合下严格保证 `normH <= 1`。
3. **统一把 `(x, y)` 钳位在 `[0, 1 - width]` × `[0, 1 - normH]` 内。** 拖拽、缩放与翻页全走同一个纯函数，确保贴右、贴底签章放大后也绝不越界、导出零裁切。

```ts
export const PLACEMENT_MIN_WIDTH = 0.08;
export const PLACEMENT_MAX_WIDTH = 0.75;
const DEFAULT_PAGE_ASPECT_RATIO = 595.28 / 841.89; // A4 竖版

const clamp = (val: number, min: number, max: number) => Math.max(min, Math.min(max, val));

export function clampPlacementBounds(
  item: Pick<SignaturePlacement, "x" | "y" | "aspectRatio">,
  nextWidthRatio: number,
  pageAspectRatio = DEFAULT_PAGE_ASPECT_RATIO,
): Pick<SignaturePlacement, "x" | "y" | "width"> {
  const safeAspect = Math.max(0.1, Number.isFinite(item.aspectRatio) ? item.aspectRatio : 1);
  const safePageAspect = Math.max(
    0.1,
    Number.isFinite(pageAspectRatio) ? pageAspectRatio : DEFAULT_PAGE_ASPECT_RATIO,
  );

  // 即使高窄印章落在横版页面上，也严格保证 normH <= 1。
  const maxWidth = Math.min(PLACEMENT_MAX_WIDTH, safeAspect / safePageAspect);
  const minWidth = Math.min(PLACEMENT_MIN_WIDTH, maxWidth);
  const width = clamp(
    Number.isFinite(nextWidthRatio) ? nextWidthRatio : minWidth,
    minWidth,
    maxWidth,
  );
  const normH = (width / safeAspect) * safePageAspect;

  return {
    x: clamp(Number.isFinite(item.x) ? item.x : 0, 0, Math.max(0, 1 - width)),
    y: clamp(Number.isFinite(item.y) ? item.y : 0, 0, Math.max(0, 1 - normH)),
    width,
  };
}
```

---

## 4. 合同零上传的隐私边界——以及诚实的法律口径区分

把 PDF 解析、笔迹裁切与 PNG 压入 100% 留在浏览器本地，最大的价值是**可亲手验证的隐私边界**：打开开发者工具的 Network 面板（甚至页面加载完直接断网），照样可以给入职协议、报税表或 NDA 签字盖章，没有任何合同字节离开过你的设备。

同时，做工程工具也要把能力边界讲透、不误导用户：
- **可视化电子签章（手写笔迹 / 打字签名 / 日期 / 印章 PNG 写入 PDF）：** 轻量高效，适合日常 NDA、外包报价单、租房协议和内部审批单；
- **密码学数字签名（基于 CA 证书的 PKI / PAdES 签名）：** 当对方机构或监管明确要求在 Acrobat 签名面板校验权威证书防篡改链时，必须使用专门的证书签章体系。

提前分清这两者，既不会在强合规场景用错工具，也不必为了签一份日常合同把敏感文件交给云端 SaaS。

**KaloKit PDFSign**（[kalokit.com/pdf-sign](https://kalokit.com/pdf-sign)）目前已经落地上述基于 `page.getSize()`（MediaBox）的 Y 轴翻转、2x HiDPI 透明白边自动裁切与 `0.08–0.75` 归一化等比边界钳位，确保合同全程留在本地设备（上文提到的非零 `CropBox` 偏移与 `/Rotate` 旋转页映射为面向特殊扫描稿的进阶扩展方向）。如果你在真实项目里碰到过奇葩的 PDF 版式，欢迎写信交流：[hello@kalokit.com](mailto:hello@kalokit.com)。

---

*KaloKit 为独立软件工作室，与 Etsy, Inc. 无任何隶属、合作或背书关系。*
