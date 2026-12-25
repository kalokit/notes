---
title: "为什么 canvas.toBlob() 会丢掉 300 DPI——以及如何在浏览器里写入规范的 JPEG 与 PNG 分辨率头"
slug: "browser-local-300dpi-jpeg-png-headers"
description: "一份字节级实战笔记：解析浏览器导出打印图时物理分辨率元数据的坑，包括 JPEG 的 JFIF APP0、EXIF APP1 与 Photoshop APP13 优先级冲突，PNG 的 pHYs 块与 CRC32 校验，Web Worker 内存边界，以及零上传打包方案。"
keywords:
  - canvas.toBlob 300 dpi
  - jpeg jfif app0 dpi javascript
  - png phys chunk crc32
  - exif app1 app13 分辨率优先级
  - 浏览器端图像处理 web worker
updated: "2026"
---

[English](./browser-local-300dpi-jpeg-png-headers.md) | 简体中文

# 为什么 `canvas.toBlob()` 会丢掉 300 DPI——以及如何在浏览器里写入规范的 JPEG 与 PNG 分辨率头

只要在浏览器里做过打印出图工具，几乎第一时间就会踩到这个坑：你规规矩矩把画布设为 `4800 × 7200` 像素（300 DPI 下的 16×24 英寸），调完 `canvas.toBlob(cb, "image/jpeg", 0.92)`，把导出的文件拖进 Photoshop 或 macOS 预览一看，属性里却写着：

> **图像大小：** `4800 × 7200 px` —— **分辨率：72 像素/英寸**（`66.7 × 100 英寸`）

像素总数没错，错的是文件头里的物理分辨率元数据。更隐蔽的坑在于：如果原图来自 Photoshop、Canva 或相机，你只简单改写了 JPEG 的 `JFIF APP0` 段，却没清理其他元数据段，打开 Photoshop 后它**依然**可能只认 `72 ppi`——因为不同分辨率标记之间存在优先级覆盖。

这篇文章把浏览器到底输出了什么、规范的 `300 DPI` JPEG/PNG 字节布局、可直接放进 Web Worker 的零依赖 TypeScript 代码，以及在 Safari 里最容易炸内存的几个工程边界，一次讲透。

---

## 1. 浏览器导出的文件到底缺了什么

HTML Canvas 的序列化接口（`canvas.toBlob()` 和 `OffscreenCanvas.convertToBlob()`）根本没有传入物理打印密度（`DPI` / `PPI`）的参数，各家浏览器的默认做法都很保守：

- **JPEG：** 通常写一个 `JFIF APP0` 段，把 `units` 设为 `0`（仅表示宽高比，不带物理单位），`Xdensity = 1, Ydensity = 1`。桌面看图软件和排版工具拿到这种值，会统一回退显示成 `72 DPI` 或 `96 DPI`。
- **PNG：** 压根不写可选的 `pHYs` 块，看图软件同样默认按 `72` 或 `96 DPI` 处理。

如果图片只在屏幕上浏览，这完全无所谓。但碰到专业冲印店、Etsy 买家本地打印或按需印刷（POD）平台的自动校验，缺了 `300 DPI` 头就会立刻弹“分辨率过低、打印可能模糊”的假警报。

好消息是：在内存里把这两种格式的二进制头补齐，只需要大约 220 行零依赖的 TypeScript，直接操作 `Uint8Array` 即可——不用服务器、不用 WASM，也不会对图片做二次有损重编码。

---

## 2. JPEG：`JFIF APP0`、`EXIF APP1` 与 `APP13` 的优先级陷阱

JPEG 的元数据都存放在 `SOI`（`0xFF 0xD8`，图像起始）与 `SOS`（`0xFF 0xDA`，扫描起始）之间的各个标记段（Marker Segment）里。物理分辨率可能同时出现在**三个不同的段**：

1. **`JFIF APP0`（`0xFF 0xE0`）** —— 最基础的密度字段（`units`、`Xdensity`、`Ydensity`）。
2. **`EXIF APP1`（`0xFF 0xE1`）** —— TIFF IFD0 中的 `XResolution`（`0x011A`）、`YResolution`（`0x011B`）和 `ResolutionUnit`（`0x0128`，其中 `2` 表示英寸）。同样位于 `APP1` 中的 XMP（`http://ns.adobe.com/xap/1.0/\0`）也可能带有 `tiff:XResolution` / `tiff:YResolution`。
3. **`Photoshop APP13`（`0xFF 0xED`）** —— Adobe 图像资源块 `0x03ED`（`1005`，`ResolutionInfo`）。

### 真实软件里的读取优先级

桌面软件并不会把这三个段一视同仁。在实际环境里，Adobe 套件及不少冲印流程遵循的优先级是：

```text
Photoshop APP13（最高）  >  EXIF APP1 / XMP  >  JFIF APP0（最低）
```

也就是说，如果一张 JPEG 原本在 `APP13` 或 `EXIF APP1` 里记着 `72 ppi`，而你的代码只改写了 `JFIF APP0`，Photoshop 和 macOS 预览往往会默默无视 `APP0`，继续报 `72 ppi`。

对于经由 Canvas 重绘导出的打印成品——此时像素已经被正确摆正并渲染到 RGB/RGBA 缓冲区——最干净的做法是：**移除 `APP1`（EXIF/XMP）和 `APP13`（Photoshop IRB），只写入一份规范的 `JFIF APP0`**。这一步能顺手解决三个问题：

- Photoshop、macOS 预览、Windows 资源管理器和冲印流水线读到的 DPI 完全一致，不再打架。
- 避免残留的 EXIF `Orientation`（`0x0112`）标记导致图像被错误二次旋转。
- 顺带清掉原图可能夹带的 GPS 坐标、相机序列号和编辑历史，隐私上也更干净。

> **关于色彩配置文件的提醒：** 千万**不要**把 `APP2`（`0xFF 0xE2`）一锅端掉。嵌入式 `ICC_PROFILE` 色彩配置文件就存在 `APP2` 里。除非你明确要做 sRGB 重标记，否则其余非冲突段（`APP2`、`DQT`、`DHT`、`DRI`、`SOF*`）一律原样保留。

### 300 DPI `JFIF APP0` 段的精确字节布局（18 字节）

| 字节偏移 | 十六进制字节 | 含义 |
| --- | --- | --- |
| `0–1` | `FF E0` | 标记：`APP0` |
| `2–3` | `00 10` | 段长度：`16` 字节（包含这两个长度字节本身） |
| `4–8` | `4A 46 49 46 00` | 标识符：ASCII `"JFIF\0"` |
| `9–10` | `01 01` | 版本号：`1.01` |
| `11` | `01` | 密度单位：`1` = 每英寸点数（`0` = 无单位，`2` = 每厘米点数） |
| `12–13` | `01 2C` | `Xdensity`：`300`（大端序 `uint16`） |
| `14–15` | `01 2C` | `Ydensity`：`300`（大端序 `uint16`） |
| `16` | `00` | `Xthumbnail`：`0` |
| `17` | `00` | `Ythumbnail`：`0` |

### 稳妥的 JPEG 标记解析与 300 DPI 写入实现（TypeScript）

处理真实世界里的 JPEG 文件时，有几个解析边界不能省：
- 扫描到 **`SOS`（`0xFF 0xDA`）** 或 **`EOI`（`0xFF 0xD9`）** 必须立刻停止并原样拷贝剩余尾部——绝不能继续往熵编码扫描数据里扫，否则会把随机图像字节误认成标记。
- 允许标记字节前面出现连续的 `0xFF` 填充字节，需跳过。
- 正确处理不带 2 字节长度字段的独立标记（`0x01` `TEM`、`0xD0–0xD7` `RST0–RST7`）。
- 无论原流有没有 `APP0`，都把规范的 `JFIF APP0` 紧贴 `SOI` 之后插入。

```ts
function matchesAscii(bytes: Uint8Array, offset: number, sig: string): boolean {
  if (offset + sig.length > bytes.length) return false;
  for (let i = 0; i < sig.length; i++) {
    if (bytes[offset + i] !== sig.charCodeAt(i)) return false;
  }
  return true;
}

function assertValidDpi(dpi: number): void {
  if (!Number.isInteger(dpi) || dpi < 1 || dpi > 65535) {
    throw new RangeError(`DPI 必须是 1 到 65535 之间的整数（实际传入 ${dpi}）。`);
  }
}

function buildJfifApp0(dpi: number): Uint8Array {
  assertValidDpi(dpi);
  const seg = new Uint8Array(18);
  seg[0] = 0xff;
  seg[1] = 0xe0; // APP0
  seg[2] = 0x00;
  seg[3] = 0x10; // 段长 = 16 字节
  // "JFIF\0"
  seg[4] = 0x4a;
  seg[5] = 0x46;
  seg[6] = 0x49;
  seg[7] = 0x46;
  seg[8] = 0x00;
  seg[9] = 0x01; // 主版本 1
  seg[10] = 0x01; // 次版本 01
  seg[11] = 0x01; // 单位 = 1 (DPI)
  seg[12] = (dpi >>> 8) & 0xff;
  seg[13] = dpi & 0xff;
  seg[14] = (dpi >>> 8) & 0xff;
  seg[15] = dpi & 0xff;
  seg[16] = 0x00; // 无缩略图
  seg[17] = 0x00;
  return seg;
}

/**
 * 适用于经 Canvas 重绘且方向已摆正的 JPEG：
 * 移除 EXIF/XMP APP1（含 Orientation）与 Photoshop APP13，确保 APP0 的 300 DPI 在所有软件中一致生效。
 */
export function setJpegDpi(jpeg: Uint8Array, dpi = 300): Uint8Array {
  if (jpeg.length < 4 || jpeg[0] !== 0xff || jpeg[1] !== 0xd8) {
    throw new Error("输入不是有效的 JPEG 字节流。");
  }

  const parts: Uint8Array[] = [jpeg.subarray(0, 2), buildJfifApp0(dpi)];
  let offset = 2;
  let sawScanOrEoi = false;

  while (offset < jpeg.length) {
    const markerStart = offset;
    if (jpeg[offset] !== 0xff) {
      throw new Error(`偏移 ${offset} 处存在非法 JPEG 标记前缀。`);
    }
    while (offset < jpeg.length && jpeg[offset] === 0xff) offset++;
    if (offset >= jpeg.length) break;

    const marker = jpeg[offset++];

    // 遇到 SOS（扫描起始）或 EOI（图像结束）立即停止解析，尾部原样拷贝。
    if (marker === 0xda || marker === 0xd9) {
      parts.push(jpeg.subarray(markerStart));
      sawScanOrEoi = true;
      break;
    }

    // 不带长度字段的独立标记
    if (marker === 0x01 || (marker >= 0xd0 && marker <= 0xd7)) {
      parts.push(jpeg.subarray(markerStart, offset));
      continue;
    }

    if (offset + 2 > jpeg.length) {
      throw new Error("JPEG 段长度字段被截断。");
    }
    const segLen = (jpeg[offset] << 8) | jpeg[offset + 1];
    const segEnd = offset + segLen;
    if (segLen < 2 || segEnd > jpeg.length) {
      throw new Error(`JPEG 段长度异常（${segLen}）。`);
    }

    const payloadStart = offset + 2;
    const isOldJfif = marker === 0xe0 && matchesAscii(jpeg, payloadStart, "JFIF\0");
    const isExifApp1 = marker === 0xe1 && matchesAscii(jpeg, payloadStart, "Exif\0\0");
    const isXmpApp1 =
      marker === 0xe1 &&
      matchesAscii(jpeg, payloadStart, "http://ns.adobe.com/xap/1.0/\0");
    const isPhotoshopApp13 =
      marker === 0xed && matchesAscii(jpeg, payloadStart, "Photoshop 3.0\0");

    // 保留 APP2 (ICC_PROFILE)、DQT、DHT、SOF 等其余段
    if (!isOldJfif && !isExifApp1 && !isXmpApp1 && !isPhotoshopApp13) {
      parts.push(jpeg.subarray(markerStart, segEnd));
    }

    offset = segEnd;
  }

  if (!sawScanOrEoi) {
    throw new Error("JPEG 字节流不完整：缺少 SOS 或 EOI 标记。");
  }

  return concatBytes(parts);
}

function concatBytes(chunks: Uint8Array[]): Uint8Array {
  let total = 0;
  for (const chunk of chunks) total += chunk.length;
  const out = new Uint8Array(total);
  let pos = 0;
  for (const chunk of chunks) {
    out.set(chunk, pos);
    pos += chunk.length;
  }
  return out;
}
```

如果你做的是摄影类工具、必须保留相机的 EXIF 参数，那就不能直接删 `APP1`，而是要解析里面的 TIFF IFD0 目录，按原文件的字节序（`II` 小端或 `MM` 大端）原地修改 `0x011A`、`0x011B` 和 `0x0128` 三个标签。但对于浏览器端导出的装饰画/平面打印稿，清理 `APP1` 与 `APP13` 体积更小、行为更确定，也彻底杜绝了多份 DPI 字段互相打架。

---

## 3. PNG：`pHYs` 块与精确的 CRC32 校验

PNG 规范采用的是**每米像素数（pixels per meter）**，而不是每英寸像素数。把 `300 DPI` 换算过来：

```text
1 英寸 = 0.0254 米
300 / 0.0254 = 11811.0236...  →  11811 像素/米（0x00002E23）
11811 × 0.0254 = 299.9994 DPI
```

### 300 DPI `pHYs` 块的精确字节布局（21 字节）

| 字段 | 长度 | 十六进制字节 | 含义 |
| --- | --- | --- | --- |
| Length | 4 字节 | `00 00 00 09` | 负载长度：9 字节 |
| Type | 4 字节 | `70 48 59 73` | ASCII `"pHYs"` |
| `ppuX` | 4 字节 | `00 00 2E 23` | 水平密度：`11811` 像素/米 |
| `ppuY` | 4 字节 | `00 00 2E 23` | 垂直密度：`11811` 像素/米 |
| `unitSpecifier` | 1 字节 | `01` | `1` = 米（`0` = 未知，仅表宽高比） |
| CRC32 | 4 字节 | `78 A5 3F 76` | 针对 `Type + Data`（共 13 字节）计算的 IEEE CRC32 |

有两条 PNG 规范不能违背，否则很多解析器会直接报错：
1. **`pHYs` 必须出现在第一个 `IDAT` 块之前**（紧跟 `IHDR` 之后插入，对所有色彩类型——包括索引色 PNG——都合法）。
2. **整张 PNG 最多只能有一个 `pHYs` 块。** 若输入流里原本就有 `pHYs`，必须先删掉旧的，绝不能重复追加第二个。

### 稳妥的 PNG `pHYs` 写入实现（TypeScript）

```ts
const PNG_SIGNATURE = [0x89, 0x50, 0x4e, 0x47, 0x0d, 0x0a, 0x1a, 0x0a];

const CRC32_TABLE = (() => {
  const table = new Uint32Array(256);
  for (let n = 0; n < 256; n++) {
    let c = n;
    for (let k = 0; k < 8; k++) {
      c = c & 1 ? 0xedb88320 ^ (c >>> 1) : c >>> 1;
    }
    table[n] = c >>> 0;
  }
  return table;
})();

function crc32(bytes: Uint8Array): number {
  let c = 0xffffffff;
  for (let i = 0; i < bytes.length; i++) {
    c = CRC32_TABLE[(c ^ bytes[i]) & 0xff] ^ (c >>> 8);
  }
  return (c ^ 0xffffffff) >>> 0;
}

// 复用上文 JPEG 部分定义的 assertValidDpi 与 concatBytes。
function buildPhysChunk(dpi: number): Uint8Array {
  assertValidDpi(dpi);
  const ppm = Math.round(dpi / 0.0254); // 300 DPI -> 11811
  const chunk = new Uint8Array(21);
  const view = new DataView(chunk.buffer);

  view.setUint32(0, 9, false); // 数据长度 = 9
  chunk[4] = 0x70; // 'p'
  chunk[5] = 0x48; // 'H'
  chunk[6] = 0x59; // 'Y'
  chunk[7] = 0x73; // 's'
  view.setUint32(8, ppm, false);
  view.setUint32(12, ppm, false);
  chunk[16] = 1; // 单位 = 米

  const checksum = crc32(chunk.subarray(4, 17)); // Type + Data
  view.setUint32(17, checksum, false);
  return chunk;
}

export function setPngDpi(png: Uint8Array, dpi = 300): Uint8Array {
  if (png.length < 33 || !PNG_SIGNATURE.every((b, i) => png[i] === b)) {
    throw new Error("输入不是有效的 PNG 字节流。");
  }

  const view = new DataView(png.buffer, png.byteOffset, png.byteLength);
  const parts: Uint8Array[] = [png.subarray(0, 8)];
  const physChunk = buildPhysChunk(dpi);
  let inserted = false;
  let sawIhdr = false;
  let sawIend = false;
  let offset = 8;

  while (offset + 12 <= png.length) {
    const dataLen = view.getUint32(offset, false);
    const chunkEnd = offset + 12 + dataLen;
    if (chunkEnd > png.length) {
      throw new Error("PNG 数据块被截断。");
    }

    const type = String.fromCharCode(
      png[offset + 4],
      png[offset + 5],
      png[offset + 6],
      png[offset + 7],
    );

    if (type === "IHDR") sawIhdr = true;

    // 跳过已有的 pHYs 块，避免输出重复块。
    if (type !== "pHYs") {
      if (type === "IDAT" && !inserted) {
        parts.push(physChunk);
        inserted = true;
      }
      parts.push(png.subarray(offset, chunkEnd));
      if (type === "IHDR" && !inserted) {
        parts.push(physChunk);
        inserted = true;
      }
    }

    offset = chunkEnd;
    if (type === "IEND") {
      sawIend = true;
      break;
    }
  }

  if (!sawIhdr || !inserted || !sawIend) {
    throw new Error("PNG 字节流不完整或无效：缺少 IHDR 或 IEND 块。");
  }

  return concatBytes(parts);
}
```

---

## 4. 在浏览器里跑大图：不卡死、不崩标签页的三个关键点

改写二进制头其实是最轻松的一步。真正决定客户端出图工具能不能稳定扛住 300 DPI 大图（尤其是移动端 Safari）的，是下面三个工程决策：

### 1）盯紧未压缩 RGBA 缓冲区的内存峰值

一张未压缩的 32 位 RGBA 缓冲区占用的内存是 `width × height × 4` 字节。看看主流 Etsy 打印母版的真实内存开销：

| 目标母版 | 像素尺寸 | 总像素 | 原始 RGBA 缓冲区 |
| --- | --- | --- | --- |
| `11×14 英寸` @ 300 DPI | `3300 × 4200 px` | `13.9 MP` | **52.9 MiB** |
| `ISO A3` @ 300 DPI | `3508 × 4961 px` | `17.4 MP` | **66.4 MiB** |
| `3:4 (15×20 英寸)` @ 300 DPI | `4500 × 6000 px` | `27.0 MP` | **103.0 MiB** |
| `4:5 (16×20 英寸)` @ 300 DPI | `4800 × 6000 px` | `28.8 MP` | **109.9 MiB** |
| `2:3 (16×24 英寸)` @ 300 DPI | `4800 × 7200 px` | `34.6 MP` | **131.8 MiB** |
| `ISO A2` @ 300 DPI | `4961 × 7016 px` | `34.8 MP` | **132.8 MiB** |
| `3:4 (18×24 英寸)` @ 300 DPI | `5400 × 7200 px` | `38.9 MP` | **148.3 MiB** |
| `2:3 (24×36 英寸)` @ 300 DPI | `7200 × 10800 px` | `77.8 MP` | **296.6 MiB** |

注意看：哪怕只到 `ISO A3`，像素面积就已经撞上了 iOS Safari 臭名昭著的 **`~16.7 MP`（`4096 × 4096`）单画布上限**。如果你同时创建好几个离屏 `<canvas>` 并发 `drawImage`，轻则静默渲染出全白空图，重则直接触发标签页 OOM 闪退。

有两个习惯能把 OOM 风险压到最低：
- **在 Web Worker 里串行处理每个比例**：算完一个比例，把编码后的字节直接塞进 ZIP 构建器，然后立刻释放引用（解码出的 `ImageBitmap` 用完马上显式调用 `imageBitmap.close()`）。绝不同时在内存里攥着五份解码后的 RGBA 缓冲区。
- **默认给稳妥的标准档（`Standard`，最大到 `16×24 英寸`）**，把 `Large` 大幅面档（`24×36 英寸`）做成桌面端可选档，在受限设备上给出清晰降级提示。做留白装裱（`Fit`）时，直接往 typed RGBA 缓冲区做合成，比多开一层中间画布更省内存。

### 2）用有界二分查找精准卡在上传上限之内

像 Etsy 这类平台对单个数字文件卡死 20 MB、最多 5 个附件，建议把单张 JPEG 和单个 ZIP 的目标上限统一设在 **`19 MiB`（`19,922,944` 字节）**——这一个阈值可以同时稳妥通过**十进制 `20 MB`（`20,000,000` 字节）**和**二进制 `20 MiB`（`20,971,520` 字节）**两种口径校验。（相比之下，设在 `19.5 MiB` / `20,447,232` 字节只过得了二进制口径，遇到严格十进制校验照样会被拒。）
- 在 JPEG 质量区间 `[0.82, 0.95]` 内做有界二分查找（最多约 5 次迭代即可收敛）。
- 不要为了硬塞进去而默默把质量降到 `0.82` 以下——细线条和文字边缘在近看时会出现明显压缩伪影。
- 如果多张图合在一起的 ZIP 依然超过目标上限，按贪心装箱拆成编号分卷（`Part1_of_2.zip`、`Part2_of_2.zip`），保住买家的原始分辨率。

### 3）用真实命令行工具验货，别只看 Canvas 宽高

单元测试应当直接断言输出流的原始字节头，同时在发版前用标准 CLI 工具抽检成品文件：

```bash
# macOS 内置元数据检查
sips -g dpiWidth -g dpiHeight output.jpg

# 跨平台（ExifTool）
exiftool -XResolution -YResolution -ResolutionUnit -PixelsPerUnitX -PixelsPerUnitY -PixelUnits output.jpg output.png

# ImageMagick
identify -format "%wx%h %x x %y %U\n" output.jpg output.png
```

检查要点：JPEG 的 `XResolution` / `YResolution` 应准确报告 `300`，且不再残留旧的 `APP13` 或 `EXIF` 分辨率覆盖；PNG 用 ExifTool 查看应为 `Pixels Per Unit X/Y: 11811`、`Pixel Units: meters`，而 ImageMagick 会把公制 `pHYs` 换算显示为 `118.11 PixelsPerCentimeter`（`118.11 × 2.54 ≈ 300`）。

---

## 为什么打印打包适合留在本地运行

针对高分辨率打印画这类场景，把缩放、写入分辨率头、生成 PDF 指南和 ZIP 打包全部留在客户端，不只为了隐私——它还顺手省掉了昂贵的服务器带宽账单、临时对象存储清理以及 Serverless 函数的超时风险。用户随时可以打开开发者工具（甚至开启飞行模式），亲眼确认没有任何原图字节离开过自己的电脑。

这套管线目前就跑在我们的第一款产品 **KaloKit PrintPack**（[kalokit.com/printpack](https://kalokit.com/printpack)）里，一款面向数字装饰画创作者的浏览器本地 300 DPI 打印打包工具。如果你在对接真实冲印厂时遇到过稀奇古怪的 JPEG 标记段边界情况，欢迎写信交流：[hello@kalokit.com](mailto:hello@kalokit.com)。

---

*KaloKit 为独立软件工作室，与 Etsy, Inc. 无任何隶属、合作或背书关系。*
