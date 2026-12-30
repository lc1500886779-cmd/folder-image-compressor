# 开发与踩坑记录

这份文档记录**已经踩过的坑**。下次改这个工具，先扫一遍，别重犯。

---

## 一、版本沿革

| 版本 | 时间 | 内容 |
|---|---|---|
| v1 | 10-15 | 从「本地图片压缩器」改造为整文件夹批处理；格式零转换 |
| v2 | 10-26 | 默认位置记忆、自动建同名子目录、权限一次到位 |
| v3 | 10-26 | 默认输出直接当输出用；一键沿用；预览地址端口警告 |
| v4 | 10-26 | 停止按钮防误触（移位 + 两秒保护 + 二次确认）；续跑 |
| v5 | 10-26 | 单张失败不再中断整批；降低画布上限 |
| v6 | 10-26 | **修复 `lossyPass` 漏 return 导致所有 JPEG/WebP 压不动** |

---

## 二、必须记住的八个坑

### 坑 1：`getDirectoryHandle` 的名字不能为空、不能含斜杠

```js
// 错：根目录当空名字传进去
outDir.getDirectoryHandle('')            // TypeError: Name is not allowed
// 错：整段路径直接传
outDir.getDirectoryHandle('客厅/沙发')    // TypeError: Name is not allowed
// 对：按 / 拆开逐层创建
path.split('/').filter(Boolean).reduce(
  (p, seg) => p.then(h => h.getDirectoryHandle(seg, {create: true})),
  Promise.resolve(outDir))
```

### 坑 2：`lossyPass()` 漏 `return`，所有有损格式静默失效（最隐蔽）

```js
// 错：IIFE 的结果被丢弃，函数返回 undefined
function lossyPass(){
  var i=0;
  (function step(){ ... })();
}
// 对
function lossyPass(){
  var i=0;
  return (function step(){ ... })();
}
```

**表现**：所有 jpg/jpeg/webp/tif/avif 都报「编码无结果，原样复制」，PNG 却完全正常。
**为什么难发现**：PNG 走的是另一个函数（有 return），成功掩盖了失败；不报错、不崩溃，只是压不动。
**排查手法**：让调用方把返回值原样吐出来，把 `null` / `undefined` / `failed` **分开打印**。

### 坑 3：不要用 `null` 表达两种含义

原来 `compressFile` 返回 `null` 同时表示「编码没出结果」和「用户点了停止」，
主循环 `if(!r) throw new Error('已中断')` 就把一张坏图当成了用户中断 —— **整批陪葬，还冤枉用户点了停止**。

正确做法：失败独立标记。

```js
if(!best) return {failed:true, reason:'编码返回空'};   // 失败
if(S.abort) return Promise.resolve();                  // 中断
// 主循环
if(!r){ if(S.abort) throw new Error('已中断'); /* 否则记失败+复制+继续 */ }
```

**原则**：批量任务里，单条失败默认「跳过继续」，只有用户明确点停止才终止整批。

### 坑 4：canvas 面积上限别按理论最大值给

`MAX_AREA` 原来是 2.4 亿像素。每像素 4 字节 → 画布要 **960MB 内存** → 必然 OOM，
表现为 `canvas.toBlob` 回调收到 `null`，看起来像「编码器坏了」。

现在取 `MAX_SIDE = 12000`、`MAX_AREA = 80000000`（约 320MB）。
另外 `losslessPass` 收到 null 时会再缩到 60% 重试一次，多给一次机会。

### 坑 5：同名 ≠ 危险，要用 `isSameEntry` 比句柄身份

早期用「目录名相同就排除」，会误伤输入目录里恰好同名的无关子文件夹。
后来用 `isSameEntry()` 精确比对，只在**真的是同一个目录**时才拦。

**这条对应一条更重要的产品原则**：只在「后果不可逆」的地方打断用户。
- 输出目录 == 输入目录（会覆盖原图）→ 必须拦
- 同名但不同地址 → **直接做，不弹窗**（多余的弹窗同样是噪音）

### 坑 6：危险按钮不能挨着主按钮

「停止」原来和「开始压缩」在同一行，而且是在确认弹窗关闭那一瞬才显示出来的——
正好落在鼠标停留的位置上，用户连点就误触，一批 23 个文件被打断，还以为是自己没点。

现在：
- 停止按钮移到「正在处理」栏最右侧，物理隔离
- 开跑 1.5 秒内点击被忽略（防连点）
- 要点两次才生效，第一次只变成「再点一次停止」
- **判断是否中断读状态位 `S.abort`，不要拿「有没有抛异常」当代理**

### 坑 7：预览面板端口会变，记忆全丢

从 IDE 或工具的内置预览面板打开时，地址是 `http://127.0.0.1:<端口>`，**端口每次会话都变**，
浏览器把每个端口当成不同网站 → IndexedDB 和文件授权全部作废。

必须双击本地文件用 Chrome 打开（`file:///...`），地址永远不变。
页面已内置检测：发现是 127.0.0.1 / localhost 会显示黄色警告。

### 坑 8：不要留「勾了没反应」的假开关

曾经加过「复制原始文件修改时间」勾选框。实际 `setLastModified` 在 Chrome 正式版
只有实验性的文件级版本，而且当时传的还是目录句柄而不是文件句柄 —— 勾了等于没勾。
已删除。**宁可少一个功能，不要留一个骗人的开关。**

---

## 三、行为红线（改动前必读）

1. **格式零转换**：每种扩展名用**它自己的**编码器。把 PNG 内容存成 JPEG 再保留 .png 后缀，
   在用户看来这就是「转格式」，等于骗人。
2. **不超标的文件必须逐字节复制**，不解码、不重编码。
3. **原输入目录只读**，任何情况下不写入。
4. **压不下来就如实标「未达标」**，不要为了好看而谎报成功。
5. **失败要能被单独看见**：单行标红、写清原因、可导出 CSV。
6. 非图片文件（pdf/psd/mp4…）流式复制，不进内存。

---

## 四、验证手法（下次改完照这个测）

这个项目用真 Chrome + Playwright 验证，**不用 headless 假环境**：

```python
# 关键：用本机 Chrome，不下 300MB Chromium
b = pw.chromium.launch(channel="chrome", headless=True)
```

三个常用套路：

1. **审文件**：PIL 看格式/尺寸/模式/ICC/EXIF，再在 Chrome 里 `createImageBitmap` + `toBlob`
   走一遍，确认是文件问题还是代码问题。
2. **直调核心函数**：把 `compressFile` 挂到 `window.__T` 上，用真实文件直接调，
   把 `isNull` / `isUndef` / `failed` 分开打印 —— 坑 2 就是这么揪出来的。
3. **mock 文件系统**：造一个 `FileSystemDirectoryHandle` 形状的对象，
   但 `_path` 必须**唯一**（用计数器），否则 `isSameEntry` 会误判成同一个目录。

**注意**：真实 `showDirectoryPicker` 交互（系统选择器、授权弹窗）无法自动化，必须人手点一次。
不要把 mock 全绿当成真机通过。
