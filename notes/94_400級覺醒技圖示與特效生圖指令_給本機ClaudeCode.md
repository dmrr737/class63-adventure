# 94 400 級覺醒技圖示（12）＋覺醒技特效（12）生圖指令（給本機 Claude Code）

> 這份檔案是交給 `C:\Dominic\六年三班冒險村` 裡的 Claude Code 執行的（老師叫它讀 GitHub 分支 `cc-notes` 的 `notes/94_400級覺醒技圖示與特效生圖指令_給本機ClaudeCode.md`）。
> 背景：400 級分支升階（設計見專案 `86`），每個分支一招「覺醒技」（每場限用一次、不耗魔力），共 12 招。立繪與分支被動圖示已在 `art-t7`（`92`）。
> **你只負責素材：生圖、整理、（老師同意後）推到素材分支 `art-t7`（接在 `5d79300` 之後）。絕對不要改 `main`、不要改 `index.html` 或任何程式。** 特效的切格、去背、二值化由雲端 Claude 用既有工具處理（傳說特效的流程見 `73d`／`73e`），你只要給原圖；圖示你可以自己處理（同 `p7_*.png`）。

## 0. 工作規則（同 `87`／`92`）
1. 生圖用 `images` MCP 伺服器（`generate_image`；有參考圖時用 `edit_image` 或附參考圖）。
2. 原圖存 `art_raw/t7/fx/`；預覽存 `preview_t7/fx/`。
3. **分段執行，每段做完停下來**給老師看預覽（特效請做「16 格縮圖拼成一張」的預覽），老師說「OK」才做下一段。
4. 每張最多自動重試 2 次（格數不對、背景不是純洋紅、出現文字、出現人物或臉、出現粉紅／洋紅、明顯柔光霧狀）。還不行就停下來回報。
5. 第 0 段先把下面「設計表」給老師看，老師可以改；**老師確認後才開始生圖**。

## 1. 特效規格（傳說特效的實際經驗）
- **全部是 WIDE 全畫面特效**：橫向 16:9 畫布 **約 1672×941**，**4 欄×4 列＝16 格**（每格約 418×235），由左到右、由上到下讀，是同一段連續動畫。GPT 給的尺寸略有差異沒關係，**格數一定要 16**。
- **戰場方向：我方在左半、敵方在右半**。設計表的「版面」：`L`＝內容只在左半（作用在我方）、`R`＝內容只在右半（作用在敵方）、`F`＝全畫面。**半邊型的內容要留在該半邊內側、不碰中線**（`73f` 的經驗：碰到中線會被切出硬邊）。
- **時間軸**：第 1～6 格蓄力／前兆，**第 7～9 格高潮**（傷害或效果發生），第 10～16 格餘波與消散，**第 16 格幾乎全空**。
- **像素風**：實心不透明像素塊、硬邊、深色描邊、每種顏色 3～4 階平塗，**不要柔光、光暈、半透明霧、細光絲**（`69` 的經驗）。
- **背景純洋紅 #FF00FF**；**特效內不能用洋紅、粉紅、桃紅**；紫色一律偏藍紫。
- **不要人物、臉、文字、字母、數字**（時鐘只用刻度線）。
- **參考圖**：每則都附 2 張 `art_raw/t7/` 的該分支立繪原圖（男、女各一張，例如永恆壁壘附 `wma7.png`、`wfa7.png`），**只取像素大小、描邊粗細、配色**，並在提示詞裡說「不要畫出角色」。

## 2. 設計表（老師可改）
| # | 分支 | 覺醒技 | 效果（遊戲） | 版面 | 畫面 |
|---|---|---|---|---|---|
| 1 | 戰士 A 永恆壁壘 | 不動如山 | 自己護盾＝生命上限 100%＋強制嘲諷 2 回合 | L | 左半地面升起一座**金色山形城塞**，接著**金色六角護盾**一片片拼成大圓頂罩住左半，高潮時護盾閃亮、四周震波，最後圓頂化成金色碎片緩慢落下 |
| 2 | 戰士 B 怒罰戰神 | 義憤招來 | 拉所有敵人行動、全部打自己並反擊；期間受傷 −99% | F | 左半中央爆出**血紅怒吼震波**，**血紅鎖鏈**射向右半把敵方位置拉過來，高潮時中線爆出**一圈向外的血紅反擊刀光**（多道斬擊同時迸發），最後紅黑火焰餘燼 |
| 3 | 牧師 A 永生恩典 | 聖域降臨 | 全體復活到 100%、補滿、2 回合減傷 50% | L | 左半天空打開**金色十二芒日輪**，**粗大的金色光柱**落下，地面綻放**金色蓮花**與翠綠嫩葉，高潮時光柱最亮、金色羽毛四散，最後花瓣與羽毛飄落消失 |
| 4 | 牧師 B 冥光主教 | 靈魂收割 | 單體 1200% 魔法、傷害 50% 治療全隊 | F | 右半出現**黑色日蝕環**，一把**藍紫暗影鐮刀**由上往下劃過右半中央，高潮時藍紫裂痕炸開，**藍紫魂火**一顆顆從右半飛回左半，左半出現小小的金色心形光點 |
| 5 | 巫師 A 萬法源流 | 天災降臨 | 全體 3 段各 500%（火、冰、雷） | R | 右半依序：**火隕石**砸下爆炸（第 3～6 格）→ **冰晶巨刺**從地面竄出（第 7～10 格）→ **黃色落雷**連劈（第 11～13 格），最後四色元素碎片散去 |
| 6 | 巫師 B 時之守望者 | 時間停止 | 敵人暫停 2 回合（Boss 1 回合） | R | 右半上空浮現**巨大金色時鐘盤**（只有刻度線），指針快轉後**猛然停住**，高潮時右半被**深藍色碎玻璃般的時間裂紋**覆蓋、浮著金色齒輪與沙漏，最後裂紋定格、慢慢淡成幾個金色齒輪 |
| 7 | 獵人 A 天眼神射 | 徒星之矢 | 單體 2000%、必暴、無視物防 | F | 右半中央先出現**金色眼形瞄準紋章**（同心圓＋十字），左半邊緣聚出**一顆金白星光**，高潮時一支**巨大的星光箭**拖著彗尾從左橫越到右命中瞄準點、爆出星形閃光，最後星屑散去 |
| 8 | 獵人 B 蒼穹箭皇 | 萬箭齊發 | 全體 10 段各 120% | R | 右半上空**金色箭矢排成巨大扇形**，高潮時箭雨**密集落下**覆蓋整個右半、地面插滿箭、金色衝擊點閃爍，最後箭化成金色光點消失 |
| 9 | 刺客 A 一閃斷魂 | 千刃絕殺 | 單體連續 8 刃各 300% | R | 右半背景浮現**淡金色巨大新月**，接著**8 道冷青色弧形斬擊**快速交錯出現（第 5～12 格，每格多一道），高潮時所有斬痕同時發亮後碎裂，最後新月淡去 |
| 10 | 刺客 B 蝕骨毒皇 | 萬毒歸宗 | 全體 DoT 各 +6 層並立即結算 | R | 右半地面湧出**毒綠泡泡**，升起**骷髏形狀的毒綠＋藍紫毒雲**，**毒蛇**從雲中竄出，高潮時毒雲爆開、綠色毒液四濺，最後毒霧緩緩沉下消散 |
| 11 | 乞丐 A 腐朽帝君 | 黑死病 | 全體受「身上 DoT 總層數×100%」傷害 | R | 右半天空**黑色烏鴉群**盤旋聚集，地面升起**黃綠色瘟疫煙霧**，高潮時烏鴉群俯衝穿過、煙霧爆成骷髏狀，最後烏鴉散開、黃綠煙霧淡去 |
| 12 | 乞丐 B 神算軍師 | 空城計 | 全隊行動提前 100%、全體敵人延後 100% | F | 中央展開**巨大的金色戰略陣圖**（同心圓、箭頭、棋盤格，鋪滿全畫面），左半升起**金色疾風箭頭**向前衝（我方加速），右半被**灰藍色沙漏與鎖鏈**纏住（敵方延後），高潮時陣圖亮起，最後陣圖收縮消失 |

**檔名**：`art_raw/t7/fx/awk_{代號}_raw.png`，代號＝職業 w／g／p／h／a／b＋路線 a／b（例如 `awk_wa_raw.png`＝不動如山、`awk_pb_raw.png`＝靈魂收割）。

## 3. 特效提示詞（第 1～4 段，每段 3 則）
用法：**共同前綴＋該則 SUBJECT＋共同結尾**接成一行送出，附 2 張該分支立繪原圖。

**共同前綴**
```
Use the attached images ONLY for pixel size, thick dark outline and flat stepped color shading so the effect looks like it belongs to the same pixel-art game; do NOT draw the character or any person. Pixel art battle effect sprite sheet: chunky visible pixels, hard stair-stepped edges, a dark pixel outline around every shape, 3 to 4 flat color tones per color with no gradients. NO blur, NO soft glow, NO light rays, NO thin glowing threads, NO airbrushed smoke, NO translucent haze: every part is a solid opaque pixel shape. Sheet layout: landscape 16:9 canvas (about 1672 x 941 pixels) divided into 4 columns x 4 rows of 16 equal landscape cells (each about 418 x 235 pixels), 16 frames of ONE continuous animation read left-to-right then top-to-bottom. Each cell shows the whole battlefield width: the allies stand on the LEFT half and the enemies on the RIGHT half (not drawn). Frames 1-6 build up, frames 7-9 are the climax, frames 10-16 fade out and frame 16 is almost empty.
```

**共同結尾**
```
Background: solid pure magenta #FF00FF in every cell, no grid lines, effect only, no characters, no faces, no text, no letters, no numbers, no watermark. Never use magenta, hot pink or pink inside the effect; any purple must be blue-violet. Keep every shape inside its own cell.
```

**1 不動如山（awk_wa）**
```
SUBJECT (left half only, keep everything inside the left half and away from the center line): A golden mountain-shaped fortress wall rises from the ground on the left half (frames 1-4). Golden hexagonal shield tiles appear one by one and lock together into a big dome covering the left half (frames 4-7). Climax (frames 7-9): the dome flashes bright gold and a blocky golden shockwave ring bursts around it. Frames 10-16: the dome breaks into golden hexagon fragments that slowly fall and disappear. Colors: dark gold, bright gold, deep steel blue outlines.
```

**2 義憤招來（awk_wb）**
```
SUBJECT (full width): A blocky blood-red roar shockwave bursts from the middle of the left half (frames 1-3). Blood-red energy chains shoot from the left half across to the right half and yank back toward the center (frames 4-6). Climax (frames 7-9): at the center line a ring of many blood-red counter-slash blades bursts outward in all directions at once. Frames 10-16: crimson and black flame embers drift and fade. Colors: blood red, crimson, black, a little orange.
```

**3 聖域降臨（awk_pa）**
```
SUBJECT (left half only, keep everything inside the left half and away from the center line): A giant twelve-pointed golden sun wheel opens in the sky above the left half (frames 1-4). A thick solid pillar of golden light comes down onto the left half while golden lotus flowers and green leaves bloom along the ground (frames 5-7). Climax (frames 7-9): the pillar is at its widest and brightest and golden feathers burst outward. Frames 10-16: petals, leaves and feathers drift down and vanish. Colors: gold, warm ivory, emerald green.
```

**4 靈魂收割（awk_pb）**
```
SUBJECT (full width): A black eclipse ring with a blue-violet edge appears in the middle of the right half (frames 1-4). A huge blue-violet shadow scythe blade sweeps down through the center of the right half (frames 5-7). Climax (frames 7-9): blocky blue-violet cracks burst open where the scythe hit. Frames 10-16: blue-violet soul flames fly one by one from the right half to the left half, where small gold heart-shaped sparks pop, then everything fades. Colors: black, indigo, blue-violet, a little dark gold.
```

**5 天災降臨（awk_ga）**
```
SUBJECT (right half only, keep everything inside the right half and away from the center line): Three disasters hit the right half in sequence. Frames 1-6: flaming red-orange meteors fall from the top right and explode on the ground. Frames 7-10 (climax): giant cyan ice spikes burst up from the ground. Frames 11-13: jagged yellow lightning bolts strike down several times. Frames 14-16: red, cyan, yellow and green elemental shards scatter and vanish. Colors: red-orange, cyan, yellow, a little green.
```

**6 時間停止（awk_gb）**
```
SUBJECT (right half only, keep everything inside the right half and away from the center line): A giant golden clock face with only tick marks and two hands (absolutely no numbers) appears above the right half (frames 1-3). The hands spin faster and faster (frames 4-6) and then stop dead. Climax (frames 7-9): the whole right half is covered by a pattern of deep blue cracked-glass time fractures with golden gears and small hourglasses frozen in place. Frames 10-16: the fractures stay frozen and slowly break into a few floating golden gears that vanish. Colors: deep blue, gold, a little cyan.
```

**7 徒星之矢（awk_ha）**
```
SUBJECT (full width): A golden eye-shaped targeting sigil (concentric rings and crosshair lines) appears in the middle of the right half, and a bright gold-and-ivory star gathers at the left edge (frames 1-6). Climax (frames 7-9): one enormous star-light arrow with a long comet tail flies horizontally from the left edge to the targeting sigil and explodes into a big blocky star burst. Frames 10-16: star fragments scatter and fade. Colors: gold, warm ivory, deep green outlines.
```

**8 萬箭齊發（awk_hb）**
```
SUBJECT (right half only, keep everything inside the right half and away from the center line): Above the right half, golden arrows appear and line up into a huge fan (frames 1-6). Climax (frames 7-9): a dense rain of golden arrows falls and covers the whole right half, with blocky golden impact flashes on the ground. Frames 10-16: the arrows stuck in the ground turn into golden sparks and vanish. Colors: gold, sky blue.
```

**9 千刃絕殺（awk_aa）**
```
SUBJECT (right half only, keep everything inside the right half and away from the center line): A giant pale gold crescent moon appears behind the middle of the right half (frames 1-4). Starting at frame 5, cold cyan curved slash marks appear one more per frame, crossing each other quickly, until there are eight (frames 5-12). Climax (frames 9-12): all eight slashes flash bright and then shatter into cyan fragments. Frames 13-16: the crescent moon fades away. Colors: cold cyan, deep navy outlines, pale gold.
```

**10 萬毒歸宗（awk_ab）**
```
SUBJECT (right half only, keep everything inside the right half and away from the center line): Toxic green bubbles boil up from the ground of the right half (frames 1-3). A skull-shaped cloud of toxic green and blue-violet poison rises (frames 4-6) and green venom serpents lunge out of it. Climax (frames 7-9): the poison cloud explodes and blocky green venom drops splash everywhere. Frames 10-16: the poison mist sinks and fades. Colors: toxic green, dark green, blue-violet.
```

**11 黑死病（awk_ba）**
```
SUBJECT (right half only, keep everything inside the right half and away from the center line): A flock of black crows gathers and circles in the sky of the right half while yellow-green plague smoke rises from the ground (frames 1-6). Climax (frames 7-9): the crows dive straight down through the smoke and the smoke bursts into a big skull shape. Frames 10-16: the crows scatter upward and the yellow-green smoke fades. Colors: black, dark gray-blue, yellow-green, moss green.
```

**12 空城計（awk_bb）**
```
SUBJECT (full width): A huge golden strategy diagram (concentric rings, arrows and grid squares, no letters) unfolds from the center until it covers the whole width (frames 1-5). On the left half, golden wind arrows surge forward (allies speed up); on the right half, blue-gray hourglasses and chains wrap around (enemies are slowed) (frames 5-7). Climax (frames 7-9): the whole diagram flashes bright gold. Frames 10-16: the diagram shrinks back to the center and disappears. Colors: deep blue, gold, blue-gray.
```

## 4. 覺醒技圖示（第 5 段，2 張）
提示詞（單行送出，可附 `assets/icons/passive/p7_*.png` 當風格參考）。圖示要和一般技能圖示區分：**外框用金色加深紅寶石鑲角的「覺醒」框**。

**A 路線（存 `art_raw/t7/fx/awake_a_raw.png`）**
```
One image, a 3 columns x 2 rows grid of 6 equal square skill icons for a pixel-art RPG, each icon a single bold symbol on its own rounded-square tile with a thick ornate gold frame with a small deep red gem at each corner (ultimate skill frame), readable at 48x48 pixels, crisp pixel art, no text, no letters, no numbers. Background outside the tiles: solid pure magenta #FF00FF, never use magenta or pink inside the icons. Top row left to right: (1) dark gold and steel blue tile: a golden mountain behind a hexagonal shield dome. (2) four-colored tile (red, cyan, yellow, green): a falling meteor, an ice spike and a lightning bolt together. (3) gold and emerald tile: a pillar of golden light with a twelve-pointed sun above and a lotus below. Bottom row left to right: (4) deep green and gold tile: a giant star arrow hitting the center of a crosshair eye. (5) deep navy and cyan tile: eight crossed cyan slashes in front of a pale gold crescent moon. (6) dark green and black tile: black crows diving into a yellow-green skull of smoke. All six tiles the same size, evenly spaced, centered in their cells.
```

**B 路線（存 `art_raw/t7/fx/awake_b_raw.png`）**
```
One image, a 3 columns x 2 rows grid of 6 equal square skill icons for a pixel-art RPG, each icon a single bold symbol on its own rounded-square tile with a thick ornate gold frame with a small deep red gem at each corner (ultimate skill frame), readable at 48x48 pixels, crisp pixel art, no text, no letters, no numbers. Background outside the tiles: solid pure magenta #FF00FF, never use magenta or pink inside the icons. Top row left to right: (1) crimson and black tile: red chains pulling inward toward a ring of outward red blades. (2) deep blue and gold tile: a stopped golden clock with tick marks only, covered by blue cracks. (3) indigo and blue-violet tile: a blue-violet shadow scythe over a black eclipse ring. Bottom row left to right: (4) sky blue and gold tile: a dense rain of golden arrows falling from a fan. (5) toxic green and violet tile: a skull-shaped poison cloud with a serpent. (6) deep blue and gold tile: a golden strategy diagram with a wind arrow on one side and an hourglass on the other. All six tiles the same size, evenly spaced, centered in their cells.
```
處理（你可以自己做，同 `p7`）：切 6 格 → 洋紅去背 → 邊緣侵蝕、殘留粉紅壓暗 → **96×96 PNG** → `out_t7/assets/icons/skill/awk_{w,g,p,h,a,b}{a,b}.png`（順序同上：A 圖＝wa、ga、pa、ha、aa、ba；B 圖＝wb、gb、pb、hb、ab、bb）。給老師看 12 張放大預覽。

## 5. 上傳（老師說「可以上傳」才做）
1. `git fetch origin` 後 `git switch art-t7`（已存在；確認 HEAD 是 `5d79300` 或之後）。
2. 只加入：`art_raw/t7/fx/awk_{代號}_raw.png`（12 張特效原圖，不要處理）、`art_raw/t7/fx/awake_{a,b}_raw.png`（圖示原圖）、`assets/icons/skill/awk_{代號}.png`（12 張處理好的圖示）。
3. 確認 `git diff --stat` 只有這些新增檔。commit 訊息：`400 級覺醒技特效原圖與圖示（素材分支）`。
4. `git push origin art-t7`。**不要合併到 main、不要開 PR。**

## 6. 最後回報（老師貼給雲端的 Claude）
```
400 級覺醒技素材回報
- 分支 art-t7 commit：____
- 特效 12 張：art_raw/t7/fx/awk_*_raw.png，各 ___×___、是否都是 4×4 16 格；高潮大約在第幾格（每張一句）：____
- 哪些重生過、老師改過哪些設計：____
- 圖示：awk_*.png 96×96；原圖 awake_a_raw.png、awake_b_raw.png
- 其他問題：____
```
