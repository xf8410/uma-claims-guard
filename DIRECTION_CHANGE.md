# Direction Change

- claim_id: astc-device-6x6
- direction_from: 本机驱动只接受 ASTC 4×4（5×5/6×6/8×8/12×12 上传 0x501），iOS 6×6 贴图无法 GPU 直传，只能走 ASTC CPU 解码或离线转码；ASTC CPU 解码器为半成品（单分区近似、多分区落灰）
- direction_to: 撤回「只支持 ASTC 4×4」的过度概括（0x501 仅为单次无原始日志的实验现象，降级待复核）；平台分支错配是主因，主资源切换 Android assetbundle（platform=13、ETC2 等可直接上传）；ASTC CPU 解码按最新源码已完成单/多分区与双平面并仅作兜底
- reproduce_command: `cd uma-offline && node ci/android/verify_samples.mjs && node ci/android/verify_samples.mjs --extra`
- raw_output:
  android platform manifest O2EW4RGJ76C5URHAFNKMTAAF5SXJDDX5: categories=41
  category bg manifest LSVSC3HI2MY5NO73V47I2DG5IBDJFCTG: entries=1723
  category chara manifest ZXYNBKC6R4ZCDDMDNYQBUYWQYWIKQOMJ: entries=21146
  category _3d_cutt manifest RRJJAXRBK54C7VUWXN44TP35A2XWUWVK: entries=185429
  SAMPLE bg bg/bg_0001_00120
    hash=EZJ5VAGVEIFUM4DNUUCGSOR4TQD3FTNS size=644051 key=12452578893161685766 magic=UnityFS http=200
    SF version=22 unity=2022.3.62f2 platform=13 types=2 objects=2
    Texture2D bg_0001_00120 2048x1024 fmt=45(ETC2_RGB) mips=1
  SAMPLE chara chara/chr0000/chr_icon_0000
    hash=M5SSF62ERHK6VUYYY6RETHLGSPUKJH3Q size=13894 key=15793635420460983396 magic=UnityFS http=200
    SF version=22 unity=2022.3.62f2 platform=13 types=2 objects=2
    Texture2D chr_icon_0000 256x256 fmt=47(ETC2_RGBA8) mips=1
  SAMPLE _3d_cutt 3d/env/home/home10001/middle/textures/tex_env_home10001_mid000_112_base00
    hash=B6S3JNHRQUDUFHOOPNHTOMZKMB6J7WPV size=289150 key=10357308882173099864 magic=UnityFS http=200
    SF version=22 unity=2022.3.62f2 platform=13 types=2 objects=2
    Texture2D tex_env_home10001_mid000_112_base00 1024x1024 fmt=47(ETC2_RGBA8) mips=1
  SUMMARY samples=3 platforms=13 histogram={"45:ETC2_RGB":1,"47:ETC2_RGBA8":2}
- falsified_evidence: astc-device-6x6, astc-decoder-code-state
- counter_evidence_commit: a726154
- open_verifications: none
- open_verifications_result: android-branch-texture-format 已在本次提交关闭（3/3 样本 platform=13，格式 ETC2_RGB/ETC2_RGBA8；附加 atlas 样本 ASTC_4x4），原始输出见 ci/ANDROID_BRANCH_TEX_20261215.md
- downgrade: no
- error_metric: n/a
- supersedes: astc-device-6x6, astc-decoder-code-state
