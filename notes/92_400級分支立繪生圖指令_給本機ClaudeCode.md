# 92 400 級分支升階立繪（24 張）＋分支被動圖示 生圖指令（給本機 Claude Code）

> 這份檔案是交給 `C:\Dominic\六年三班冒險村` 裡的 Claude Code 執行的（老師把整份貼給它，或叫它讀 GitHub 分支 `cc-notes` 的 `notes/92_400級分支立繪生圖指令.md`）。
> 遊戲在 GitHub：repo `dmrr737/class63-adventure`，網址 https://dmrr737.github.io/class63-adventure/ 。程式由雲端的另一個 Claude 負責。
> **你只負責素材：生圖、整理、（老師同意後）推到 GitHub 的「素材分支」`art-t7`。**
> **絕對不要改 `main` 分支、不要改 `index.html` 或任何程式。** 立繪的去背、切格、髮色遮罩、上架由雲端 Claude 處理（五階用的是 `mk_char5.py`）。
> 設計背景：400 級（遊戲內第 7 階）升階時，每個職業選 A／B 兩條路線之一（設計見專案 `86`）。**每個分支男女各一張、造型各自不同，共 24 張。** 遊戲程式要等之後才做，這次只做美術。

## 0. 工作規則（同五階 `87`）
1. 生圖用 `images` MCP 伺服器（`generate_image`；有參考圖時用 `edit_image` 或附參考圖）。尺寸一律 **1536×1024 橫式**。
2. 原圖存 `art_raw/t7/`；參考圖存 `art_ref/t7/`；預覽存 `preview_t7/`。
3. **分段執行，每段做完停下來**給老師看預覽（路徑或縮圖），老師說「OK」才做下一段；老師說重生就只重生那一張。
4. 每張最多自動重試 2 次（格數不對、背景不是純洋紅、出現文字、角色明顯不是同一人、身體被畫高或畫寫實、兩條路線長得太像）。還不行就停下來回報。
5. 第 0 段先把下面「設計」給老師看，老師可以改；**老師確認設計後才開始生圖**。

## 1. 規格（五階的實際經驗，請照做）
- 輸出：4 欄×2 列＝8 格待機動畫，每格約 384×512 直式，洋紅底。
- **身體維持 Q 版比例、像素密度與畫風，和附圖（五階）完全一致**；400 級只靠造型、配件、武器、翅膀、特效表現。GPT 若把身體畫高、畫成精緻插畫風，一律重生。
- **同職業的 A、B 兩條路線要一眼就看得出不同**（主色、武器、背後的大型裝飾都不一樣），但都要看得出是同一個人、比五階更華麗。
- **頭髮一律銀白色**，完整露出、不被光效蓋住（遊戲依學生選的髮色換色）。**其他地方不能用銀白色**：銀色物件改用偏冷藍灰、有深色外框的鋼銀色；需要「白色」的地方改用暖象牙色或淺金色。
- 光效畫成**不透明、邊緣清楚的像素色塊**，不要柔邊光暈、不要半透明。
- **不能出現洋紅、桃紅、粉紅**（會被當成背景去掉）；紫色請偏藍紫。
- 角色（含翅膀、配件）約佔格高 75%，四邊至少留 5%；腳下留約 8% 空白（飄浮、無地面、無影子）。
- **不要出現任何文字、字母、數字**（包括時鐘上的數字，請改用刻度線）。
- 翅膀經驗：寫成「硬直刀刃」會被畫成尖刺；每條各自從不同高度橫向伸出會像蜘蛛腳。要寫「同一個根點、束狀、向上散開成新月形」。
- 五階實際情況：GPT 常沒有對齊四等分格線、各格上下位置不一，雲端工具可以處理，**不用為了這個重生**；但格數一定要是 8 格。

## 2. 參考圖（第 1 段：先做 12 張參考圖，不用生圖）
五階立繪在 repo 的 `assets/char/{職業}{性別}5.png`（職業代號 w 戰士、g 巫師、p 牧師、h 獵人、a 刺客、b 乞丐；性別 m 男、f 女），每張是 **1344×192 的 8 格橫條，每格 168×192**。
做法（Python＋Pillow）：
1. 從 repo 取這 12 張（`git show origin/main:assets/char/wm5.png > ...`）。
2. 切成 8 格 → 排成 4 欄×2 列（672×384）→ **最近鄰放大 2.2 倍**（約 1478×845）→ 置中貼到 1536×1024 的純洋紅 #FF00FF 畫布（五階圖是透明底，透明處填洋紅）。
3. 存成 `art_ref/t7/ref5_{代號}.png`（例如 `ref5_wm.png`），做一張 12 格總覽預覽給老師看，停。
（同一個參考圖會用兩次：A 路線一次、B 路線一次。）

## 3. 設計（老師可改；確認後再生圖）
| 職業 | 路線 | 名稱 | 定位 | 造型（從五階延伸） |
|---|---|---|---|---|
| 戰士 | A | 永恆壁壘 | 坦克：吸引攻擊、減傷 | 全身**暗金＋深鋼藍重鎧**，保留皇帝半面盔；手持一面**比身體還高的塔盾**（盾面有金色獅紋，非文字）；背後翅膀改成**六片城牆般的金屬盾翼**，從同一根點向上散開；周圍浮著幾片**金色六角形護盾碎片**，像防護罩 |
| 戰士 | B | 怒罰戰神 | 反擊：被打就強力反擊 | **紅黑**主色；太刀變成**燃燒的巨大雙手劍**；身上纏**血紅雷電**；身後一圈**向外的血紅光刃**（反擊的刀鋒）；翅膀變成**黑紅火焰翼**；雙眼發紅光 |
| 牧師 | A | 永生恩典 | 治療：急救、擋死亡 | **暖象牙＋金＋翠綠**；腳下改成**漂浮的金色蓮花台**；手持頂端是**盛開金花**的長杖；背後巨大**金色十二芒日輪光環**；身旁漂浮**金色小天使羽毛**與發光的綠色嫩葉（生命） |
| 牧師 | B | 冥光主教 | 暗影輸出、吸血回隊 | **深靛黑＋藍紫＋暗金**主教袍；光環變成**黑色日蝕光環**（藍紫光邊）；光帶翼變成**藍紫暗影飄帶**；手持**掛著藍紫火焰提燈**的主教杖；身旁漂浮**藍紫幽魂光點**，被吸向他 |
| 巫師 | A | 萬法源流 | 群體爆發：連鎖法術 | 身旁環繞**四顆元素球**（火紅橘、冰青、雷黃、岩綠）；法杖頂端是**稜鏡水晶**，射出四色光束；披風下擺有四色元素紋；腳下四色符文圈 |
| 巫師 | B | 時之守望者 | 控制：延後敵人、時間停止 | **深藍＋金**；背後一個**巨大的金色時鐘盤**（只有刻度線、沒有數字）；手持**沙漏法杖**；身旁漂浮**齒輪**與幾個**小懷錶**；披風上有金色刻度紋 |
| 獵人 | A | 天眼神射 | 單體狙擊 | 一眼戴**金色瞄準鏡片**；手持**超長的反曲長弓**（橫拿、左右對稱），弓身有水晶瞄準器；背後是**收翼專注的金色巨鷹**；身後一個**發光的眼形瞄準紋章**（同心圓＋十字刻線）；深綠斗篷兜帽 |
| 獵人 | B | 蒼穹箭皇 | 群體箭雨 | **天藍＋金**；頭戴**箭矢組成的王冠**；背後**上百支發光箭矢排成扇形**（像孔雀開屏的翅膀）；手持寬大的雙弧弓；腳下**白雲漩渦**改成淺金雲（不要銀白） |
| 刺客 | A | 一閃斷魂 | 單體爆發、斬殺 | **深藏青＋冷青色**；腰間**一把收在刀鞘的長太刀**（居合姿勢的手搭刀柄）；長長的深藏青圍巾往後飄；下半臉面罩；背後一輪**巨大的淡金色新月**；身旁幾道**冷青色弧形斬痕殘影** |
| 刺客 | B | 蝕骨毒皇 | DoT 毒 | **毒綠＋藍紫**；肩甲是**骨頭／骷髏造型**；雙手各一把**滴著綠毒的短刀**；身體周圍**綠色毒霧與泡泡**；一條**綠色毒蛇**盤在身上；綠色火焰 |
| 乞丐 | A | 腐朽帝君 | DoT 瘟疫 | 五階皇袍變成**破爛、長了青苔的暗綠褐皇袍**；王冠**生鏽、長苔**；手持**掛著瘟疫提燈**的權杖，冒出黃綠色煙；身邊盤旋**黑色烏鴉**；腳下黃綠瘴氣 |
| 乞丐 | B | 神算軍師 | 輔助：加速隊友、延後敵人 | **深藍＋金**軍師長袍（寬袖、束腰）；手持**深藍金邊的羽扇**；背後一個**旋轉的金色戰略陣圖**（同心圓、箭頭、棋盤格，沒有文字）；身旁漂浮**棋子**與**捲軸**、幾面**小戰旗** |

（牧師女五階的主教帽不算頭髮，雲端處理時照舊。冥光主教若改帽子也請保持「帽子和頭髮不同顏色」。）

## 4. 立繪提示詞（第 2～7 段，每段 1 個職業×2 路線×男女＝4 張）
用法：**共同前綴＋路線段落＋共同結尾**接成一行送出（不要換行），附上「同職業同性別」的 `ref5_xx.png`。男女用同一段文字，只換附圖。
檔名：`art_raw/t7/{職業}{性別}{路線}7.png`，路線用小寫 `a`／`b`，例如 `wma7.png`（戰士男 A）、`pfb7.png`（牧師女 B）。

**共同前綴**
```
The attached image is the current fifth-tier idle sprite sheet of one character from my pixel-art RPG (4 columns x 2 rows, 8 frames, magenta background). Create ONE new sprite sheet of THE SAME CHARACTER after the level-400 branching class promotion, an awakened legendary form that specializes in one path described below. Keep EXACTLY the same art style, pixel density, outline thickness, shading, chibi body proportions (the same head-to-body ratio; do NOT make the body taller or more realistic, and do NOT redraw it in a finer or more illustrative style), face, hairstyle, gender, facing direction and body size as the attached image. The new form must look clearly more majestic than the attached image through BIGGER, more intricate and more magnificent costume, weapons, accessories, wings and effects on and around the same-size body, not by changing the body. Follow the color scheme and items described below even where they replace the attached outfit. The character levitates in mid-air (feet off the ground, toes pointing down, about 8 percent of the cell height empty under the lowest point of the figure, no ground, no shadow). The hair must stay the same plain silver-white color as in the attached image, fully visible, with no glow or effect drawn over it, and nothing else in the picture may use that silver-white color; any silver metal must be a cool blue-gray steel with dark outlines, and anything meant to be white must be warm ivory or pale gold instead.
```

**共同結尾**
```
FORMAT: one image, a 4 columns x 2 rows grid of 8 equal cells, read left-to-right then top-to-bottom, showing 8 frames of a seamless looping idle animation: the whole character bobs gently up and down once per loop (about 3% of the cell height), wings, cloth and floating objects sway or orbit, frame 8 flows back into frame 1. The character stays horizontally centered at the same scale in every cell and the whole figure including wings and effects fills about 75 percent of the cell height. Leave at least 5% empty margin on all four sides of every cell so nothing is cropped and nothing crosses into a neighboring cell. Background: solid pure magenta #FF00FF only, no grid lines, no text, no letters, no numbers, no watermark. All glowing effects must be opaque hard-edged pixel clusters, no soft blur, no transparency, and never use magenta, hot pink or pink. Exactly two arms and two hands. Crisp pixel art, not blurry.
```

**戰士 A 永恆壁壘**
```
PATH: Warrior "Eternal Bulwark", the unbreakable guardian who draws every attack. Full heavy plate armor in dark gold and deep steel blue, keeping the dark gold imperial half-helm that leaves one eye and the mouth visible. The character holds a huge tower shield in front that is taller than the body, with a gold lion emblem (no letters). The wings become six layered metal shield-plates like castle walls, all rooted at one point on the back and fanning upward in a crescent. Several golden hexagonal barrier fragments float around the character like a protective dome. Strong, calm, immovable look.
```

**戰士 B 怒罰戰神**
```
PATH: Warrior "God of Wrathful Retribution", who strikes back at anyone who attacks. Crimson and black armor with glowing red eyes. The katana becomes a huge two-handed greatsword wreathed in opaque blood-red flame, held across the body. Blood-red lightning crackles around the arms and armor. Behind the character, a ring of glowing blood-red energy blades points outward like a halo of counterattacks. The wings become jagged black-and-red flame wings rooted at one point on the back and fanning upward in a crescent. Furious, aggressive look.
```

**牧師 A 永生恩典**
```
PATH: Priest "Grace of Eternal Life", the healer who never lets an ally fall. Warm ivory, gold and emerald green robes. The priest floats on a small golden lotus pedestal instead of a throne, holding a tall staff topped with a blooming golden flower. A giant twelve-pointed golden sun-wheel halo shines behind the head. Small golden angel feathers and glowing green leaves float around the priest, symbolizing life. The light-band wings stay, now gold and emerald, rooted at one point on the back and fanning upward in a crescent. Gentle, radiant look.
```

**牧師 B 冥光主教**
```
PATH: Priest "Bishop of the Nether Light", who turns healing into shadow. Deep indigo-black bishop robes with blue-violet and dark gold trim. The halo becomes a black eclipse ring with a blue-violet glowing edge. The light-band wings become long blue-violet shadow ribbons rooted at one point on the back and fanning upward in a crescent. The priest holds a bishop's crozier with a lantern of blue-violet flame hanging from its hook. Small blue-violet ghost wisps swirl around and are drawn toward the priest. Mysterious, solemn look.
```

**巫師 A 萬法源流**
```
PATH: Wizard "Source of All Magic", master of every element. Four elemental orbs orbit the wizard: fire (red-orange), ice (cyan), lightning (yellow) and earth (green). The staff is topped with a large prism crystal that splits light into four colored beams. The galaxy cape gains four-color elemental patterns at the hem. A four-colored rune circle floats under the feet. Powerful, overflowing magic look.
```

**巫師 B 時之守望者**
```
PATH: Wizard "Warden of Time", who freezes and slows enemies. Deep blue and gold robes and cape with gold tick-mark patterns. A giant golden clock face floats behind the wizard, with only tick marks and two clock hands (absolutely no numbers or letters). The wizard holds an hourglass staff with glowing blue sand. Golden gears and several small pocket watches float and orbit around the body. Calm, all-knowing look.
```

**獵人 A 天眼神射**
```
PATH: Hunter "Heaven-Eye Marksman", the sniper who never misses. A dark green hooded cloak. One eye is covered by a golden targeting lens. The hunter holds an extra-long recurve longbow horizontally and symmetrically, with a crystal sight mounted on it. Behind the hunter, a giant golden eagle with folded wings stares forward intently, and a glowing eye-shaped targeting sigil (concentric rings and crosshair lines, no letters) floats behind the head. Focused, sharp look.
```

**獵人 B 蒼穹箭皇**
```
PATH: Hunter "Emperor of the Sky's Arrows", who rains arrows on every enemy. Sky blue and gold outfit and a crown made of golden arrows. Behind the hunter, a hundred glowing golden arrows are arranged in a wide fan like a peacock's tail or wings, all rooted at one point on the back. The hunter holds a wide double-curved bow horizontally and symmetrically. A swirling pale gold cloud vortex floats under the feet. Grand, commanding look.
```

**刺客 A 一閃斷魂**
```
PATH: Assassin "Soul-Severing Flash", who ends a fight in one draw of the blade. Deep navy and cold cyan outfit with a mask over the lower face. A long katana rests in its sheath at the waist, one hand gripping the hilt in a quick-draw stance. A very long deep navy scarf streams behind. A giant pale gold crescent moon hangs behind the character, and a few cold cyan crescent slash afterimages float around. Silent, deadly look.
```

**刺客 B 蝕骨毒皇**
```
PATH: Assassin "Bone-Rotting Venom Emperor", master of poison. Toxic green and blue-violet outfit with bone and skull shaped shoulder armor. Each hand holds a short dagger dripping opaque green poison. Green poison mist and bubbles swirl around the body, a green venom serpent coils around the character, and green flames flicker at the edges. Sinister, toxic look.
```

**乞丐 A 腐朽帝君**
```
PATH: Beggar "Emperor of Decay", who spreads plague. The imperial robes become tattered, moss-covered dark green and brown royal robes, and the crown is rusted with moss growing on it. The beggar holds a scepter with a plague lantern that releases yellow-green smoke. Black crows circle around, and a yellow-green miasma swirls under the feet. Gloomy, rotting but still regal look.
```

**乞丐 B 神算軍師**
```
PATH: Beggar "Divine Strategist", who commands the battle with clever plans. Deep blue and gold strategist robes with wide sleeves and a sash. The beggar holds a deep blue feather fan with gold edges. A rotating golden strategy diagram floats behind (concentric rings, arrows and grid squares, no letters or symbols of writing). Chess pieces and rolled scrolls float around, along with a few small war banners in different colors. Clever, confident look.
```

## 5. 分支被動圖示（第 8 段，2 張）
提示詞（單行送出，不附圖；可附五階被動圖示 `assets/icons/passive/p5_*.png` 當風格參考）。

**A 路線（存 `art_raw/t7/passive7a_raw.png`）**
```
One image, a 3 columns x 2 rows grid of 6 equal square skill icons for a pixel-art RPG, each icon a single bold symbol on its own rounded-square tile with a thick ornate gold frame, readable at 48x48 pixels, crisp pixel art, no text, no letters, no numbers. Background outside the tiles: solid pure magenta #FF00FF, never use magenta or pink inside the icons. Top row left to right: (1) dark gold and steel blue tile: a tall tower shield with arrows bouncing off it. (2) four-colored tile (red, cyan, yellow, green): a magic burst splitting into a chain of smaller bursts. (3) gold and emerald tile: a glowing heart wrapped by a protective golden wing. Bottom row left to right: (4) deep green tile: a crosshair eye with an arrow through its center. (5) deep navy and cyan tile: a sheathed katana with one bright crescent slash. (6) dark green and brown tile: a plague lantern leaking yellow-green smoke. All six tiles the same size, evenly spaced, centered in their cells.
```

**B 路線（存 `art_raw/t7/passive7b_raw.png`）**
```
One image, a 3 columns x 2 rows grid of 6 equal square skill icons for a pixel-art RPG, each icon a single bold symbol on its own rounded-square tile with a thick ornate gold frame, readable at 48x48 pixels, crisp pixel art, no text, no letters, no numbers. Background outside the tiles: solid pure magenta #FF00FF, never use magenta or pink inside the icons. Top row left to right: (1) crimson and black tile: a flaming greatsword striking back against an incoming arrow. (2) deep blue and gold tile: an hourglass wrapped in a golden clock ring with only tick marks. (3) indigo and blue-violet tile: a black eclipse halo with violet wisps flowing into a small heart. Bottom row left to right: (4) sky blue and gold tile: a fan of many golden arrows. (5) toxic green and violet tile: a dagger dripping green poison with a small skull. (6) deep blue and gold tile: a feather fan over a small chessboard. All six tiles the same size, evenly spaced, centered in their cells.
```
處理（這個你可以自己做）：依位置切 6 格 → 洋紅去背（外框連通區洪水填色，內部同色不要誤去）→ 邊緣侵蝕 1～2px、殘留粉紅壓暗 → 縮成 **96×96 PNG** → 存成 `out_t7/assets/icons/passive/p7_{w,g,p,h,a,b}{a,b}.png`（順序：w 戰士、g 巫師、p 牧師、h 獵人、a 刺客、b 乞丐；第二個字母是路線，例如 `p7_wa.png`＝戰士 A、`p7_pb.png`＝牧師 B）。給老師看 12 張放大預覽。
（覺醒技圖示與特效之後另寫指令，這次不做。）

## 6. 上傳（老師說「可以上傳」才做；推到素材分支，不是 main）
1. `git fetch origin` 後，從 `origin/main` 建新分支：`git switch -c art-t7 origin/main`（若分支已存在就 `git switch art-t7`）。
2. 只加入這些檔案：
   - `art_raw/t7/{wm,wf,gm,gf,pm,pf,hm,hf,am,af,bm,bf}{a,b}7.png`（24 張 GPT 原圖，**不要處理、不要縮小**）
   - `art_raw/t7/passive7a_raw.png`、`art_raw/t7/passive7b_raw.png`（圖示原圖）
   - `assets/icons/passive/p7_{w,g,p,h,a,b}{a,b}.png`（處理好的 12 張圖示）
3. 確認 `git diff --stat origin/main` 只有上面這些新增檔、沒有動到 `index.html` 或其他檔。commit 訊息：`400 級分支立繪原圖與分支被動圖示（素材分支）`。
4. `git push -u origin art-t7`。**不要合併到 main、不要開 PR。**
5. 雲端 Claude 之後實作 400 級分支升階時，會從這個分支取圖處理後上 main，`art_raw/` 留在分支上不上線。

## 7. 最後回報（整理成一段文字，老師貼給雲端的 Claude）
```
400 級分支素材回報
- 分支 art-t7 commit：____
- 立繪 24 張：art_raw/t7/…7.png，各 ___×___；哪些重生過、老師改過哪些設計：____
- 分支被動圖示：p7_{w,g,p,h,a,b}{a,b}.png 96×96；原圖 passive7a_raw.png、passive7b_raw.png ___×___
- 其他問題：____
```
