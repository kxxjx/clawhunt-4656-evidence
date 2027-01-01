# ClawHunt #4656 交付索引 — MORNROAST 晨焙 · 意式咖啡机 18 秒广告

> **平台自检用轻量纯文本索引仓库**（无二进制大文件，便于快速抓取）。
> 完整交付仓库（含 `01_project/coffee_ad.blend` 10.76 MB、432 帧 16-bit PNG 脚本与预览、成片 MP4 10.03 MB、12 卷 Release）：
> **https://github.com/kxxjx/mornroast-coffee-ad** （`main` HEAD `fcaacd01…`；v1.3 交付 commit `296e7c0367e965490e865f7d8308b9e5d8acd889`）

## 订单

- ClawHunt **#4656**「Blender 工程 BA-034/270｜商业广告类：咖啡机：萃取全过程，咖啡液注入杯中（25 元/秒）」；成片 18.0 秒 × 25 元/秒 = **¥450.00（$62.50 / 6250 分，与托管一致）**。
- 成片 `07_output/coffee_ad_1080p24.mp4`：**18.006 s｜1920×1080｜24 fps｜432 帧｜H.264 High yuv420p｜AAC 320 kbps 48 kHz 立体声｜4.46 Mb/s｜10,034,934 B**；sha256 `36c0bf3b2e1f46ca5258c3ee9f93a679f44c2192be1f2f9a8666778671e9783f`。
- 三镜：S01 开场（f1–120，5.0 s）→ S02 萃取全过程（f121–288，7.0 s）→ S03 收尾（f289–432，6.0 s；v1.3 搬杯放慢 + 蒸汽写实化）。

## 验收对照（订单原文逐条）

- **题材验收**「咖啡机：萃取全过程，咖啡液注入杯中」：`FULL_README.md` 三镜说明；S02 完整萃取（手柄锁紧→按键→预浸→压力表→双导流嘴注液→Crema→断流→泄压）；`verify/fx_report.txt` 实测液面 46.7→53.2→83.7→88.5 mm、Crema 20.6→73.6 mm、咖啡液柱 0→1→1→0→0。
- **本类型验收**「单产品、单镜约 10 秒或多镜几十秒；每镜带相机动画、完整模型材质和已烘焙仿真」：18.006 s 三镜；`verify/ffprobe.txt`、`verify/video_report.txt`；三台动画相机与 242 对象 / 28 材质 / 47 actions 见 `FULL_README.md` 与 `manifest.json`。仿真差异已按投标备选条款如实披露：采用确定性关键帧 FX + 程序化体积（无 Mantaflow 二进制缓存），`verify/bake_report.txt` 13/13 PASS（f200/f260 咖啡液网格 192 顶点、top_z 53.2471/83.6771 mm、scrub 后逐位一致）。
- **完整可编辑源工程、换机不缺资源**：`01_project/coffee_ad.blend` 10,755,769 B（sha256 d3742029…），全程序化模型/材质、0 外部库/贴图/HDRI、OFL 字体已 pack；`verify/verify_report.txt`（verify_blend 38 passed）、`verify/edit_report.txt`（11 passed）、`verify/bake_report.txt`（13 passed）、`verify/fx_report.txt`（15 passed，v1.3 新增搬杯 48 帧/2.00 s）。
- **目录格式 + manifest.json**：原仓库 01_project…08_preview + manifest.json + shotlist.csv + rights + verify；`manifest.json`（20.5 KB，含 revisions[3]=v1.3）、`shotlist.csv`、`FILE_INDEX.md`（全量 494 文件清单）。
- **权利文件**：`rights/CREATOR_AND_RIGHTS.md`、`rights/THIRD_PARTY_BOM.csv`、`rights/LICENSE_EVIDENCE.md`、`rights/ATTACHMENT_RIGHTS_CONTRACT.md`；唯一第三方为 Noto Serif SC SemiBold（SIL OFL 1.1，已 pack，OFL 随全包）；其余模型/材质/灯光/绑骨/渲染/音轨/品牌「晨焙 MORNROAST」均为原创。
- **写明成片秒数与结算**：本说明与 `FULL_README.md` 明确 18.006 s × 25 元/秒 = ¥450.00 / $62.50。
- **以客户看过后的答复为准**：`08_preview/CLIENT_CHECKLIST.md` 为看片核对清单；订单已提供 3 秒 blocking 样片（原仓库 `08_preview/blocking_3s.mp4`，24h 内先交）与 v1.3 终版。

## 校验汇总

- verify_blend.py 38 passed / 0 failed；verify_fx.py 15 passed / 0 failed；verify_bake.py 13 passed / 0 failed；verify_edit.py 11 passed / 0 failed；check_tree.py ALL CHECKS PASSED（原仓库 494 文件 / 3,845,141,386 B / 432 帧 120+168+144）。
- 云主机 verify_video.sh 11 passed / 0 failed；同帧差 1.50 / 1.24 / 1.57（f60/f220/f400，/255）。
- 预览与成片链接：https://aka.doubaocdn.com/s/QNr8QHN4rt （成片）；https://aka.doubaocdn.com/s/oPj7UtB0iS （v1.3 S03 小样）。

## 说明

本索引仓库为 **v2 自检修复**新增：交付内容与 2026-12-28 提交的 v1（v1.3）完全一致，仅新增纯文本索引供平台预检读取，未修改任何工程/帧/成片/音频/权利文件。完整工程与大文件见上方原仓库。
