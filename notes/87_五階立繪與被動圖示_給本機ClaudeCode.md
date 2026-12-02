# 87 五階（Lv.300）立繪＋五階被動圖示 生圖指令（給本機 Claude Code）

> 這份檔案是交給 `C:\Dominic\六年三班冒險村` 裡的 Claude Code 執行的（老師把整份貼給它）。
> 遊戲已搬到 GitHub：repo `dmrr737/class63-adventure`，網址 https://dmrr737.github.io/class63-adventure/ 。程式由雲端的另一個 Claude 負責。
> **你只負責素材：生圖、整理、（老師同意後）推到 GitHub 的「素材分支」`art-t5`。**
> **絕對不要改 `main` 分支、不要改 `index.html` 或任何程式。** 立繪的去背、切格、髮色遮罩、上架由雲端 Claude 用既有工具處理（四階用的是 `mk_char4.py`）。

## 0. 工作規則
1. 生圖用 `images` MCP 伺服器（`generate_image`；有參考圖時用 `edit_image` 或附參考圖）。尺寸一律 **1536×1024 橫式**。
2. 原圖存 `art_raw/t5/`；參考圖存 `art_ref/t5/`；預覽存 `preview_t5/`。
3. **分段執行，每段做完停下來**給老師看預覽（路徑或縮圖），老師說「OK」才做下一段；老師說重生就只重生那一張。
4. 每張最多自動重試 2 次（格數不對、背景不是純洋紅、出現文字、角色明顯不是同一人、身體被畫高畫寫實）。還不行就停下來回報。
5. 第 0 段先把下面「設計」給老師看，老師可以改；**老師確認設計後才開始生圖**。

## 1. 規格（四階的實際經驗，請照做）
- 輸出：4 欄×2 列＝8 格待機動畫，每格約 384×512 直式，洋紅底。
- **身體維持 Q 版比例、像素密度與畫風，和附圖（四階）完全一致**；更高階只靠更大、更華麗的翅膀、光環、披風、配件、特效表現。GPT 若把身體畫高、畫成精緻插畫風，一律重生。
- **頭髮一律銀白色**，完整露出、不被光效蓋住（遊戲依學生選的髮色換色）。**其他地方不能用銀白色**：銀色物件改用偏冷藍灰、有深色外框的鋼銀色。
- 光效畫成**不透明、邊緣清楚的像素色塊**，不要柔邊光暈、不要半透明。
- **不能出現洋紅、桃紅、粉紅**（會被當成背景去掉）；紫色請偏藍紫。
- 角色（含翅膀、配件）約佔格高 75%，四邊至少留 5%；腳下留約 8% 空白（飄浮、無地面、無影子）。
- 翅膀經驗：寫成「硬直刀刃」會被畫成尖刺；每條各自從不同高度橫向伸出會像蜘蛛腳。要寫「同一個根點、束狀、向上散開成新月形」。

## 2. 參考圖（第 1 段：先做 12 張參考圖，不用生圖）
四階立繪在 repo 的 `assets/char/{職業}{性別}4.png`（職業代號 w 戰士、g 巫師、p 牧師、h 獵人、a 刺客、b 乞丐；性別 m 男、f 女），每張是 **1152×176 的 8 格橫條，每格 144×176**。
做法（Python＋Pillow）：
1. 從 repo 取這 12 張（`git show origin/main:assets/char/wm4.png > ...` 或從本機資料夾）。
2. 切成 8 格 → 排成 4 欄×2 列（576×352）→ **最近鄰放大 2.6 倍**（約 1498×915）→ 置中貼到 1536×1024 的純洋紅 #FF00FF 畫布。
3. 存成 `art_ref/t5/ref4_{代號}.png`（例如 `ref4_wm.png`），做一張 12 格總覽預覽給老師看，停。

## 3. 設計（老師可改；確認後再生圖）
五階＝Lv.300 大升階，主題「傳承」：五階被動都是把自己的力量分給隊友，所以每個造型都加一個「向外分享力量」的元素。

| 職業 | 五階名稱 | 從四階延伸的造型 |
|---|---|---|
| 戰士 | 不滅戰皇 | 四階半面鬼面具改成**暗金＋血紅的皇帝半面盔**，兩支角變成王冠狀；紅黑巨翼加**金色鎧甲翼緣**；超長太刀保留、刀身更寬並燃血紅火焰；身後浮著**四面小型金紅盾牌**排成弧形（分給隊友的防禦） |
| 巫師 | 萬象真理者 | 單邊眼鏡改成**額前發光的第三隻眼頭環**（深藍＋金）；星辰披風變成**整片銀河披風**；法杖頂端的恆星變成**縮小的星系漩渦（藍白＋金色吸積盤）**；身旁三本**發光的翻開書**環繞，書頁化成藍色符文流向外飄（分給隊友的魔力） |
| 牧師 | 天啟聖座 | 保留四階的金白長袍、兩層光帶翼與巨大金色曼荼羅光環；腳下改成**浮空的小型金色聖座（寶座）**，坐姿或半坐；光帶翼再多一層更長的外層；身旁漂浮**三顆金色心形光球**（分給隊友的生命）；深寶藍內襯與外框維持強對比 |
| 獵人 | 星界獵神 | 四階身後的異界貓頭鷹改成**由星座連線與星點組成的巨大星辰貓頭鷹**（同向、展翼）；弓改成**星光弓**，弦是一條星座連線；背後箭筒裡是**彗星箭**（尾巴是金白火光）；腳下風漩渦變成**星空漩渦** |
| 刺客 | 虛無之影 | 四階的黑色日蝕環變成**黑洞環**（黑核＋藍紫吸積光環）；六把幽靈短刀變成**八把虛空刃**環繞；腰下影霧更大，邊緣散成**深藍紫星點**；雙手反握長彎刀保留，刀身有虛空裂縫紋；黑焰眼保留 |
| 乞丐 | 眾生之王 | 四階的華服皇帝保留；金冠鑲**很多不同顏色的小寶石**（象徵眾生）；貂皮披風上縫著**許多小塊不同顏色的補丁旗幟**；身後的金色時鐘環改成**金色太陽輪＋有翅膀的沙漏**；聖劍保留，身邊環繞**金色疾風線條**（分給隊友的速度） |

## 4. 立繪提示詞（第 2～4 段，每段 2 個職業×男女＝4 張）
用法：**共同前綴＋職業段落＋共同結尾**接成一行送出（不要換行），附上「同職業同性別」的 `ref4_xx.png`。男女用同一段文字，只換附圖。

**共同前綴**
```
The attached image is the current fourth-tier idle sprite sheet of one character from my pixel-art RPG (4 columns x 2 rows, 8 frames, magenta background). Create ONE new sprite sheet of THE SAME CHARACTER after a fifth-tier class promotion, an even greater legendary form called the "inheritance" form, whose power radiates outward to protect and empower allies. Keep EXACTLY the same art style, pixel density, outline thickness, shading, chibi body proportions (the same head-to-body ratio; do NOT make the body taller or more realistic, and do NOT redraw it in a finer or more illustrative style), face, hairstyle, gender, facing direction and body size as the attached image. Keep the fourth-tier outfit recognizable and upgrade it as described below. The new form must look clearly more majestic than the attached fourth tier through BIGGER, more intricate and more magnificent costume details, accessories, wings and effects on and around the same-size body, not by changing the body. The character levitates in mid-air (feet off the ground, toes pointing down, about 8 percent of the cell height empty under the lowest point of the figure, no ground, no shadow). The hair must stay the same plain silver-white color as in the attached image, fully visible, with no glow or effect drawn over it, and nothing else in the picture may use that silver-white color; any silver metal must be a cool blue-gray steel with dark outlines.
```

**共同結尾**
```
FORMAT: one image, a 4 columns x 2 rows grid of 8 equal cells, read left-to-right then top-to-bottom, showing 8 frames of a seamless looping idle animation: the whole character bobs gently up and down once per loop (about 3% of the cell height), wings, cloth and floating objects sway or orbit, frame 8 flows back into frame 1. The character stays horizontally centered at the same scale in every cell and the whole figure including wings and effects fills about 75 percent of the cell height. Leave at least 5% empty margin on all four sides of every cell so nothing is cropped and nothing crosses into a neighboring cell. Background: solid pure magenta #FF00FF only, no grid lines, no text, no watermark. All glowing effects must be opaque hard-edged pixel clusters, no soft blur, no transparency, and never use magenta, hot pink or pink. Exactly two arms and two hands. Crisp pixel art, not blurry.
```

**戰士 不滅戰皇**
```
CLASS: Warrior "Undying War Emperor". The half-face oni mask becomes a dark gold and blood-red imperial half-helm that still leaves one eye and the mouth visible, its two horns now shaped like a crown; the hair stays silver-white and is not covered. The huge crimson-black wings stay fully spread and gain ornate gold armored edges. The ultra-long katana stays, held across the body or floating horizontally in front, its blade wider and wreathed in opaque blood-red flame. Behind the warrior, four smaller floating gold-and-crimson shields hover in an arc, glowing, as if guarding allies. The cape ends in trailing blood-red flame and lightning that scatter outward.
```

**巫師 萬象真理者**
```
CLASS: Wizard "Seer of All Truths". The monocle becomes a glowing third-eye circlet on the forehead (deep blue and gold). The starry cape becomes a full galaxy cape with spiral arms and star dust at the hem. The long staff in front now has a miniature spiral galaxy at its tip with a blue-white core and a gold accretion ring. Three open glowing spellbooks orbit the wizard, and streams of blue rune glyphs flow out of their pages toward the edges of the cell, as if sharing mana with allies. Rune circles around the body stay.
```

**牧師 天啟聖座**
```
CLASS: Priest "Throne of Revelation". Keep the fourth-tier gold-and-white high-collar robe with deep royal-blue lining and strong dark-blue outlines, the two layers of broad light-band wings rooted at one point on the back and fanning upward in a crescent, and the giant gold mandala halo behind the head. Add a third, longer outer layer of light-band wings. The priest now sits or half-sits on a small floating ornate golden throne with deep blue cushions, instead of standing. Three gold heart-shaped orbs of light float around the throne, as if sharing life with allies. The two floating ornate golden scales may stay small at the sides. Strong contrast: bright gold and white against deep navy.
```

**獵人 星界獵神**
```
CLASS: Hunter "Astral Hunt God". The otherworld owl behind the hunter becomes a giant constellation owl made of glowing star points connected by thin gold-white constellation lines over a deep night-blue silhouette, wings spread, facing the same direction. The bow becomes a starlight bow held horizontally and symmetrically, its string a single constellation line, both bow tips scattering into star fragments. A quiver on the back holds comet arrows with gold-white fiery tails. The wind vortex under the feet becomes a swirling starfield vortex of deep blue with star points.
```

**刺客 虛無之影**
```
CLASS: Assassin "Shadow of the Void". The black eclipse ring behind the assassin becomes a black hole ring: a pure black core with a bright blue-violet accretion ring (no pink, no magenta). The six ghost daggers become eight floating void blades orbiting the body, connected by thin shadow chains. The shadow mist below the waist is larger and its edges dissolve into deep blue-violet star specks. The two reverse-grip long curved blades stay, with glowing void-crack lines along the blades. Black flame from the eyes stays.
```

**乞丐 眾生之王**
```
CLASS: Beggar "King of All People". Keep the fourth-tier imperial robes, ermine cape and giant golden holy sword. The gold crown is now set with many small gems of different colors, representing all the people. The ermine cape is decorated with many small sewn-on patches and tiny banners in different colors. The golden Roman-numeral clock ring behind him becomes a solid golden sun wheel with a winged golden hourglass at its center (all solid and opaque). Golden wind streaks swirl around his body, as if sharing speed with allies. The small golden cup at the waist stays.
```

## 5. 五階被動圖示（第 5 段，1 張）
提示詞（單行送出，不附圖；若有四階被動圖示 `assets/icons/passive/p4_*.png` 可附上當風格參考）：
```
One image, a 3 columns x 2 rows grid of 6 equal square skill icons for a pixel-art RPG, each icon a single bold symbol on its own rounded-square tile with a thick ornate gold frame, readable at 48x48 pixels, crisp pixel art, no text, no letters. Background outside the tiles: solid pure magenta #FF00FF, never use magenta or pink inside the icons. Theme: "inheritance" passive skills that share power with allies. Top row left to right: (1) Warrior, red-orange tile: a large shield with smaller shields radiating outward behind it. (2) Wizard, blue and bright violet tile: an open glowing book with blue mana streams flowing out in several directions. (3) Priest, gold and white tile: a glowing heart with three smaller hearts radiating around it. Bottom row left to right: (4) Hunter, green and white tile: a star-shaped arrowhead with smaller stars bursting outward. (5) Assassin, black and deep violet tile: a dagger with several shadow daggers fanning out behind it. (6) Beggar, brown and gray tile: a winged boot with golden wind streaks spreading outward. All six tiles the same size, evenly spaced, centered in their cells.
```
處理（這個你可以自己做）：依位置切 6 格 → 洋紅去背（外框連通區洪水填色，內部同色不要誤去）→ 邊緣侵蝕 1～2px、殘留粉紅壓暗 → 縮成 **96×96 PNG** → 存成 `out_t5/assets/icons/passive/p5_{w,g,p,h,a,b}.png`（順序：w 戰士、g 巫師、p 牧師、h 獵人、a 刺客、b 乞丐）。給老師看 6 張放大預覽。

## 6. 上傳（老師說「可以上傳」才做；推到素材分支，不是 main）
1. `git fetch origin` 後，從 `origin/main` 建新分支：`git switch -c art-t5 origin/main`（若分支已存在就 `git switch art-t5`）。
2. 只加入這些檔案：
   - `art_raw/t5/{wm,wf,gm,gf,pm,pf,hm,hf,am,af,bm,bf}5.png`（12 張 GPT 原圖，**不要處理、不要縮小**）
   - `art_raw/t5/passive5_raw.png`（圖示原圖）
   - `assets/icons/passive/p5_{w,g,p,h,a,b}.png`（處理好的 6 張圖示）
3. 確認 `git diff --stat origin/main` 只有上面這些新增檔、沒有動到 `index.html` 或其他檔。commit 訊息：`五階立繪原圖與被動圖示（素材分支）`。
4. `git push -u origin art-t5`。**不要合併到 main、不要開 PR。**
5. 雲端 Claude 會從這個分支取圖，處理立繪（去背、切格、髮色遮罩）後連同圖示一起上 main，並把 `art_raw/` 留在分支上不上線。

## 7. 最後回報（整理成一段文字，老師貼給雲端的 Claude）
```
五階素材回報
- 分支 art-t5 commit：____
- 立繪 12 張：art_raw/t5/…5.png，各 ___×___；哪些重生過、老師改過哪些設計：____
- 被動圖示：p5_{w,g,p,h,a,b}.png 96×96；原圖 passive5_raw.png ___×___
- 其他問題：____
```
