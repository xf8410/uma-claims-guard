# ASTC 6×6 在本机被驱动拒绝（实测结论）

## 现象

同一份上传代码，只改内部格式与块尺寸，结果分裂：

| 格式 | 尺寸 | imageSize | 结果 |
|---|---|---|---|
| ETC1 0x8D64 | 12×12 | 72 | err=0x0 成功 |
| ASTC 4×4 0x93B0 | 12×12 | 144 | err=0x0 成功 |
| ASTC 5×5 0x93B1 | 20×20 | 256 | err=0x501 |
| ASTC 6×6 0x93B2 | 12×12 | 64 | err=0x501 |
| ASTC 6×6 0x93B2 | 24×24 | 256 | err=0x501 |
| ASTC 6×6 0x93B2 | 516×516 | 118336 | err=0x501 |
| ASTC 8×8 0x93B3 | 32×32 | 256 | err=0x501 |
| ASTC 12×12 0x93B5 | 48×48 | 256 | err=0x501 |

## 已排除的原因

- 扩展缺失：`glGetString(GL_EXTENSIONS)` 明确包含
  `GL_KHR_texture_compression_astc_ldr`、`_hdr`、`_sliced_3d`、`GL_OES_texture_compression_astc`。
- 数据错误：载荷 118336 字节 = ceil(512/6)² × 16，精确等于该格式单级大小；
  零字节占比仅 2%–11%，块模式 0x143 合法，非零填充也非垃圾。
- 尺寸未对齐：按 ceil(w/6)×6 = 516 声明仍失败。
- 非 direct buffer：改为 `ByteBuffer.allocateDirect` 后仍失败。
- GL 状态污染：上传前 `glGetError()` 已为 0。
- 不可变纹理路径：`glTexStorage2D(…, 0x93B2, 12, 12)` 返回 0x0（接受），
  但随后 `glCompressedTexSubImage2D` 仍返回 0x501 → 卡在数据上传这一步。
- ES 版本：把 EGL 上下文从 ES 3.0 改为请求 3.2（EGL_CONTEXT_MINOR_VERSION=2），
  结果完全不变。

## 结论

**本机驱动只接受 ASTC 4×4，其余块尺寸一律 GL_INVALID_VALUE。**
而 Uma 的贴图分布是：6×6 占 13,041 / 13,320，4×4 只有 19 张，UI 图集 3,000 张里 2,997 张是 6×6。
⇒ GPU 直传这条路对官方资源不可用。

## 后续两条路

1. **CPU 解码**：把 6×6 解成 RGBA8 再 `glTexImage2D`。保真、可直接吃官方 ASTC，
   但需要完整实现权重解码（ISE trits/quints）、端点反量化、权重插值；
   每张 512×512 约几十毫秒，需缓存。
2. **离线预烘**：一次性把用到的贴图转成 PNG/ETC1 打包，安装包变大，但引擎侧零改动。

短期用 2 出画面，长期换 1。
