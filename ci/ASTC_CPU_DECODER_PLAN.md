# 长久路线：引擎内置 ASTC CPU 解码器

## 一、为什么必须走这条

`ci/ASTC_DEVICE_LIMIT.md` 已定案：本机驱动只接受 ASTC 4×4，
而官方 13,320 张贴图里 13,041 张是 6×6，UI 图集 3,000 张里 2,997 张是 6×6。
GPU 直传对官方资源不可用，只能 CPU 解成 RGBA8 再 `glTexImage2D`。

## 二、移植依据（已取到本地 `ref/astc/`）

| 文件 | 行数 | 承担什么 |
|---|---|---|
| astcenc_block_sizes.cpp | 1,079 | `decode_block_mode_2d`：权重网格、量化级别、双平面、权重位数 |
| astcenc_symbolic_physical.cpp | 553 | 物理位流取数（`get_bits`）、权重反量化、端点反量化入口 |
| astcenc_integer_sequence.cpp | 1,043 | ISE 三进制/五进制序列解码与位数计算 |
| astcenc_decompress_symbolic.cpp | 1,659 | 主解码流程：取端点→取权重→分区→插值 |
| astcenc_color_unquantize.cpp | 1,037 | 各端点模式（luminance/RGB/RGBA/带 delta）展开 |
| astcenc_partition_tables.cpp | 696 | 分区种子哈希与分区图样选择 |
| astcenc_quantization.cpp | 2,414 | `quant_and_xfer_tables`、量化级别表 |
| astcenc_mathlib_softfloat.cpp | 385 | 半精度/HDR 辅助（LDR 路径可跳过） |

关键函数已确认存在：`unpack_color_endpoints`、`unpack_weights`、
`get_ise_sequence_bitcount`、`decode_ise`、`select_partition`、`get_quant_level`。

## 三、Kotlin 侧结构

```
format/astc/AstcDecoder.kt       对外: decode(ByteArray, w, h) -> ByteBuffer(RGBA8)
format/astc/BlockMode.kt         块模式解析（含 void-extent 与权重网格表）
format/astc/IntegerSequence.kt   ISE 解码（trit/quint，含位数表）
format/astc/PartitionTable.kt    分区图样（可代码生成，不硬编码巨型表）
format/astc/ColorUnpack.kt       端点模式展开 + 反量化
format/astc/WeightInfill.kt      权重双线性/单纯形插值 + 双平面
```

数据表生成：分区图样与量化表体积大，用 CI 一次性从参考实现生成
Kotlin 常量文件（`GeneratedTables.kt`），避免手抄出错。

## 四、性能基线（实测）

在 Node 上做「逐块读 128 位 + 解析模式位」基准：每块 **0.05 µs**，
512×512（7,396 块）单遍 **341 µs**。Kotlin/ART 预计慢 3–5 倍，
即每张 512×512 约 **1–1.7 ms** 的纯解析开销；加上端点/权重计算，
整体估计 **4–8 ms/张**。一屏用 10–20 张贴图 → 40–160 ms，可接受，
但必须做缓存，不能每帧解。

## 五、集成设计

- 解码在 worker 线程，GL 线程只做 `glTexImage2D` 上传，先上 1×1 占位再替换。
- 解码结果进 LRU（按字节计上限，例如 64MB），键为 `包hash+对象pathID`。
- 大图按需降采样到 512 或 256（UI 图集多数 ≤512）。
- 失败块用上一次成功块的颜色兜底，不整张丢弃。

## 六、里程碑

| 阶段 | 覆盖 | 验收 |
|---|---|---|
| M1 | void-extent + 单分区单平面 | 纯色 UI 面板/按钮可出正确色块 |
| M2 | 多分区（2–4）+ 双平面 | UI 图标、按钮描边正确 |
| M3 | 全模式 + 性能优化 | 角色贴图与背景无可见错误 |
| M4 | 缓存与异步 | 大厅首屏 < 300 ms，滚动不卡 |

## 七、验证方法

1. **金标准对照**：官方 19 张 4×4 贴图可直接走 GPU，CPU 解码结果与 GPU 渲染
   逐像素比对，作为解码器正确性基准（这是本机唯一能拿到的权威参照）。
2. **离线出图**：解出的 RGBA 写成 PPM/PNG，与官方截图目视比对。
3. **回归**：把 M1–M3 的样本块固定成单测向量，防重构破坏。

## 八、备选与兜底

- 若 M3 性能不达标：把解码器写成 C，走 NDK 编译进 `libastcdec.so`，
  预计再快 3–5 倍；接口不变。
- 短期出画面仍可用离线预烘 PNG/ETC1，两者不冲突：预烘产物可作为
  CPU 解码器的对照输入。
