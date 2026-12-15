# 安卓 assetbundle 分支抽样验证（2026-12-15）

对应 claim：`android-branch-texture-format`（open → verified）。

方法：现场从 Android CDN 取 Android 平台清单（root 404 时 fallback `O2EW4RGJ76C5URHAFNKMTAAF5SXJDDX5`）
与分类清单，按 bg / chara / _3d_cutt 三个分类各抽 1 个 bundle，用清单 key 解密后解析
SerializedFile 头与 Texture2D 字段。原始输出如下。

## 1. Android 平台清单（41 分类 / 377,077 条 / 59.889 GiB）

复现命令（uma-offline）：

```sh
cd uma-offline
MODE=inspect OUT_DIR=/tmp/android_inspect node ci/android/fetch.mjs
```

原始输出（41 个 INSPECT 行）：

```
root chain unavailable, fallback Android manifest: O2EW4RGJ76C5URHAFNKMTAAF5SXJDDX5
categories: 41 story,campaign,ratingrace,transferevent,gacha,storyevent,minigame,lipsync,collectevent,imageeffect,live,paddock,all,guide,heroes,teambuilding,atlas,home,jobs,item,loginbonus,_3d_cutt,manualdownloadatlas,bg,race,mob,outgame,fontresources,challengematch,chara,supportcard,mapevent,gachaselect,single,announce,uianimation,shader,font,master,sound,movie
INSPECT story entries=58951 MiB=1938 | story/data:54918 | story/charastorythumb:1088 | story/env:976 | story/extrastorythumb:595 | story/still:470 | story/flowbg:290
INSPECT campaign entries=0 MiB=0 | 
INSPECT ratingrace entries=38 MiB=2 | ratingrace/banner_rating_race_text_00:1 | ratingrace/banner_rating_race_text_01:1 | ratingrace/rating_race_vertical_bg_00000:1 | ratingrace/tex_rating_race_class_frm_00:1 | ratingrace/tex_rating_race_class_frm_01:1 | ratingrace/tex_rating_race_class_frm_02:1
INSPECT transferevent entries=42 MiB=1 | transferevent/trainericon:39 | transferevent/00001:1 | transferevent/00002:1 | transferevent/00004:1
INSPECT gacha entries=648 MiB=134 | gacha/charaname:387 | gacha/comment:254 | gacha/supportname:5 | gacha/utx_bg_gacha_stampsheet_00:1 | gacha/utx_frm_gacha_stampsheet_00:1
INSPECT storyevent entries=294 MiB=24 | storyevent/top:118 | storyevent/completeeventpt:58 | storyevent/icon:58 | storyevent/logo:58 | storyevent/bg:1 | storyevent/font:1
INSPECT minigame entries=38 MiB=0 | minigame/mng_0001:38
INSPECT lipsync entries=41014 MiB=635 | lipsync/system:37710 | lipsync/story:1846 | lipsync/home:1458
INSPECT collectevent entries=70 MiB=5 | collectevent/collectraid:63 | collectevent/collecteventmap:7
INSPECT imageeffect entries=2 MiB=0 | imageeffect/alphamask:1 | imageeffect/fluctuation:1
INSPECT live entries=2109 MiB=296 | live/uvmovie:956 | live/jacket:424 | live/theater:283 | live/cyalume:221 | live/musicscores:194 | live/image:30
INSPECT paddock entries=984 MiB=12 | paddock/data:984
INSPECT all entries=0 MiB=0 | 
INSPECT guide entries=353 MiB=385 | guide/tutorial:351 | guide/screenorientation:2
INSPECT heroes entries=101 MiB=5 | heroes/leaguerank:32 | heroes/font:2 | heroes/ast_prm_heroes_race_base:1 | heroes/ast_prm_heroes_race_base_p1_sample:1 | heroes/ast_prm_heroes_race_base_p2_sample:1 | heroes/ast_prm_heroes_race_base_p3_sample:1
INSPECT teambuilding entries=84 MiB=3 | teambuilding/vscutin:2 | teambuilding/scout:1 | teambuilding/specialendingcutin:1 | teambuilding/tex_teambuilding_frm_001:1 | teambuilding/tex_teambuilding_frm_002:1 | teambuilding/tex_teambuilding_frm_003:1
INSPECT atlas entries=138 MiB=45 | atlas/campaign:2 | atlas/challengematch:2 | atlas/championsmeeting:2 | atlas/circle:2 | atlas/common:2 | atlas/daily:2
INSPECT home entries=3687 MiB=68 | home/data:3541 | home/ui:52 | home/env:48 | home/imageeffect:38 | home/walkpath:4 | home/camera:2
INSPECT jobs entries=26 MiB=1 | jobs/thumb:17 | jobs/uieff_tx_bg_grid:1 | jobs/uieff_tx_japan_map00:1 | jobs/uieff_tx_japan_map00_shadow:1 | jobs/utx_frm_jobs_listbase_00:1 | jobs/utx_ico_jobs_s_00:1
INSPECT item entries=887 MiB=19 | item/item_icon_00000:1 | item/item_icon_00001:1 | item/item_icon_00004:1 | item/item_icon_00007:1 | item/item_icon_00010:1 | item/item_icon_00013:1
INSPECT loginbonus entries=7 MiB=4 | loginbonus/bg:4 | loginbonus/stamp:3
INSPECT _3d_cutt entries=185429 MiB=7675 | 3d/motion:98916 | 3d/chara:39613 | sourceresources/3d:17840 | 3d/motionse:12700 | 3d/effect:7881 | 3d/env:4997
INSPECT manualdownloadatlas entries=2 MiB=0 | manualdownloadatlas/umatuberaid:2
INSPECT bg entries=1723 MiB=783 | bg/additive:2 | bg/bg_0001_00120:1 | bg/bg_0001_00130:1 | bg/bg_0001_00140:1 | bg/bg_0001_00210:1 | bg/bg_0001_01110:1
INSPECT race entries=4948 MiB=199 | race/racetitle:1160 | race/env:611 | race/probe:609 | race/course:484 | race/champions:417 | race/teamstadium:390
INSPECT mob entries=2854 MiB=70 | mob/mob_chr_icon_10097_000001_01:1 | mob/mob_chr_icon_10097_000008_01:1 | mob/mob_chr_icon_8000_000001_01:1 | mob/mob_chr_icon_8000_000012_01:1 | mob/mob_chr_icon_8001:1 | mob/mob_chr_icon_8001_000001_01:1
INSPECT outgame entries=6449 MiB=553 | outgame/honor:1763 | outgame/note:1113 | outgame/campaign:1054 | outgame/piece:554 | outgame/comic:455 | outgame/dress:447
INSPECT fontresources entries=3 MiB=9 | font/mincho:2 | font/chinese:1
INSPECT challengematch entries=1 MiB=0 | challengematch/utx_txt_challengematch_logo_00:1
INSPECT chara entries=21146 MiB=649 | chara/chr1018:230 | chara/chr1024:230 | chara/chr1007:229 | chara/chr1009:226 | chara/chr1011:226 | chara/chr1032:226
INSPECT supportcard entries=1719 MiB=2473 | supportcard/support00000:3 | supportcard/support10001:3 | supportcard/support10002:3 | supportcard/support10003:3 | supportcard/support10004:3 | supportcard/support10005:3
INSPECT mapevent entries=22 MiB=1 | mapevent/0001:22
INSPECT gachaselect entries=2064 MiB=115 | gachaselect/10001:3 | gachaselect/10002:3 | gachaselect/20001:3 | gachaselect/20002:3 | gachaselect/20003:3 | gachaselect/20004:3
INSPECT single entries=845 MiB=85 | single/scenarioramen:146 | single/scenariolegend:131 | single/scenariobreeders:72 | single/banner:65 | single/scenariofree:58 | single/scenariomecha:48
INSPECT announce entries=20 MiB=9 | announce/supportcardgacha:20
INSPECT uianimation entries=5688 MiB=701 | uianimation/flash:3040 | uianimation/uieffect:1210 | uianimation/flashcombine:812 | sourceresources/uieffect:397 | sourceresources/flash:159 | sourceresources/uiunityanimation:30
INSPECT shader entries=1 MiB=9 | shader:1
INSPECT font entries=1 MiB=4 | font/dynamic01.otf:1
INSPECT master entries=1 MiB=15 | master.mdb.lz4:1
INSPECT sound entries=34193 MiB=38061 | sound/v:7260 | sound/s:6894 | sound/c:6624 | sound/j:4626 | sound/l:4550 | sound/b:4237
INSPECT movie entries=495 MiB=6339 | movie/m:495
```

实测汇总：41 个分类（39 个非空，campaign/all 为空），总条目 377,077，
总字节 64,305,201,979（59.889 GiB）。与手机归档 `android-manifests.zip` 中 41 分类 JSONL
（manifest_android.jsonl 377,077 行）条数、字节一致。

## 2. 抽样 3 包（bg / chara / _3d_cutt）

复现命令：

```sh
cd uma-offline
node ci/android/verify_samples.mjs
```

原始输出：

```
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
```

## 3. 附加观察：atlas 分类存在 ASTC 4×4

`node ci/android/verify_samples.mjs --extra` 在 3 包之外追加 `atlas/campaign/campaign_tex`：

```
  Texture2D tex_env_home10001_mid000_112_base00 1024x1024 fmt=47(ETC2_RGBA8) mips=1
SAMPLE atlas atlas/campaign/campaign_tex
  hash=NOU3TOW5Y5ZXCYLMVDQFDIISRM665QKN size=663864 key=7657456374939396115 magic=UnityFS http=200
  SF version=22 unity=2022.3.62f2 platform=13 types=3 objects=36
  Texture2D Campaign_tex 2048x1024 fmt=48(ASTC_4x4) mips=1
SUMMARY samples=4 platforms=13 histogram={"45:ETC2_RGB":1,"47:ETC2_RGBA8":2,"48:ASTC_4x4":1}
```

## 4. 结论

- 3/3 样本 `SerializedFile platform=13`（Unity TargetPlatform.Android），SF v22、Unity 2022.3.62f2。
- Texture2D 格式：ETC2_RGB(45) 1 张、ETC2_RGBA8(47) 2 张；附加 atlas 样本为 ASTC_4x4(48)。
- ETC2 是 GLES 3.0 强制支持格式，ASTC 4×4 是原实验表里唯一 err=0x0 的 ASTC 块尺寸；
  两者均可直接 `glCompressedTexImage2D` 上传，无需运行时 CPU 解码。
- 手机归档 `android_probe` 样本（同为 platform=13）格式分布一致：ETC2_RGB / ETC2_RGBA8 为主，
  `atlas_NOU3…`（即 campaign_tex）为 ASTC_4x4。
- 结论：安卓 assetbundle 分支使用平台匹配纹理格式（ETC2 为主，少量 ASTC 4×4），
  `android-branch-texture-format` 可关闭；`official-android-platform-matched` 由推理升级为实测。
