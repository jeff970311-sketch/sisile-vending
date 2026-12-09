# 角色模型

「賭命」模式的對手可以在對決設定裡選：酒狐（預設）或小篠。兩個模型都不是本專案作者的作品，各自保留原本的授權，跟本專案的程式碼授權無關。

## winefox.json：酒狐

- 原作：Yes Steve Model（YSM）內建模型 `wine_fox/01_taisho_maid`「大正女仆酒狐」（https://modrinth.com/mod/yes-steve-model）。
- 授權：**創用 CC 姓名標示－非商業性－相同方式分享 4.0 國際（CC BY-NC-SA 4.0）**，https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hant 。授權以原模型 ysm.json 的 metadata.license 為準。
  可以免費分享、修改，但不能用於商業用途，必須標示作者，改作後的版本也要用相同授權分享。這份 `winefox.json` 依同一授權（CC BY-NC-SA 4.0）提供。
- 作者（依 ysm.json 的 metadata.authors，名字照原文）：

  | 作者 | 負責 | 連結 |
  |---|---|---|
  | 完美冻结 | 模型原作 | https://space.bilibili.com/17798027 、https://afdian.com/a/6TGESILA |
  | 星屑海螺 | 動畫原作 | https://space.bilibili.com/14975572 、https://afdian.com/a/lucia2048 |
  | 哥斯拉（映素团队） | 模型修改 | https://space.bilibili.com/17798027 、https://afdian.com/a/6TGESILA |
  | 白帆小喵 | 新版材質 | https://space.bilibili.com/492836494 |
  | 蓝玫瑰 | UI 材質／貼圖 | https://space.bilibili.com/11814817 |
  | 墨染逝羽 | 面具模型 | https://space.bilibili.com/5718046 |
  | Maks怜悯 | 載具模型 | https://space.bilibili.com/352177387 |
  | 浅陌菌 | 模型修改 | https://space.bilibili.com/14975572 |
  | 祸御神 | 動畫修改 | https://space.bilibili.com/164557734 |
  | 羊毛 | 音效／動畫修改 | https://space.bilibili.com/85335217 |

- 這份檔案做的修改：從 Blockbench 專案格式（.bbmodel，轉換者不明）轉成網頁用的精簡 JSON。保留可見的骨骼（158 根）、方塊（454 個）和主貼圖 skin.png（像素沒有改）；拿掉原本隱藏的方塊、YSM 的動畫和沒有用到的額外貼圖。遊戲裡的姿勢、表情切換是本專案的程式即時算的，不是原作的動畫。

## shino.vrm：小篠

- 原作：VRoid Project 官方範例角色「千駄ヶ谷 篠」（Sendagaya Shino），https://vroid.pixiv.help/hc/en-us/articles/4402614652569 。
- 授權：CC0（公眾領域）。模型檔內的 VRM 授權欄位也是 CC0，並允許暴力表現、商業用途。
- 這份檔案把原本 15 MB 的貼圖縮到 1024 px、改存 WebP，檔案變成約 4.6 MB；模型本身沒有修改。
