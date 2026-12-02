# 第十七關「字母戰爭」生圖與素材處理指令（給本機 Claude Code）

> 這份檔案交給 `C:\Dominic\六年三班冒險村` 裡的 Claude Code 執行（放在 GitHub 分支 `cc-notes` 的 `notes/`）。
> 遊戲在 GitHub：repo `dmrr737/class63-adventure`，網址 https://dmrr737.github.io/class63-adventure/ 。程式由雲端的另一個 Claude 負責。
> **你只負責素材**：生圖、去背、切格、合併、轉色、打包、（老師同意後）推到素材分支 `art-s17`。
> **不要改 `main` 分支、不要改 `index.html` 或任何程式。** 做法和第十六關（`math16_*`）一樣，只是主題與檔名不同。

## 0. 工作規則
1. 生圖用 `images` MCP 伺服器的 `generate_image`（需要參考圖時用 `edit_image` 或附參考圖）。尺寸一律 **1536×1024**（橫式），除非下面另外寫。
2. 原圖存 `art_raw/s17/`；成品放 `out17/`（照路徑結構，例如 `out17/assets/enemy/abc17_mob.png`）；預覽放 `preview17/`。
3. **分段執行，每段做完停下來**給老師看預覽，老師說「OK」才做下一段；老師說要重生就只重生那一張。
4. 每張最多自動重試 2 次（格數不對、背景不是純色、多出不該有的文字、Boss 有品牌標誌）。還是不行就停下來回報。
5. **第 0 段**：先把下面「設計重點」念給老師聽、問老師要不要改，老師確認後才開始生圖。

### 設計重點（給老師確認）
- 場景：巨大的兒童遊戲室，地上是字母拼圖地墊、四周字母積木塔、繪本書架、玩具箱；學生縮小了，字母和玩具都活了起來。
- 小怪 6 種：A、E、I、O、U 五個母音＋ **Y（半母音）**，身體就是字母本身，只有兩顆發光小眼睛。
- Boss：北歐家具店風格的絨毛狒狒玩偶（不放任何品牌名稱或標誌）；二階段縫線裂開、棉花往外冒（不血腥）。

## 1. 共同提示詞片段
**【STYLE】**（每個生圖提示詞的結尾都加）：
```
Pixel art game sprite, 16-bit SNES-era style, crisp hard pixel edges, no anti-aliasing, no blur, limited palette, clean dark outline. Solid flat pure magenta background (#FF00FF) filling the entire canvas, no gradient, no floor, no cast shadow on the background. No extra text, no words, no watermark, no logos or brand marks.
```
**【SHEET】**（Boss、小怪的 8 格動畫再加）：
```
Sprite sheet: 8 animation frames arranged in a grid of 4 columns × 2 rows, all cells equal size, no grid lines, no borders, no gaps drawn. The same character in every cell, same size, same position, feet on the same baseline, forming a smooth looping idle animation (frame 1 to 8 left-to-right, top row then bottom row). Leave at least 8% empty margin around the character in every cell; nothing touches the cell edges. The character faces LEFT (three-quarter view toward the left side).
```
**禁用顏色**：角色和特效**不要用粉紅、洋紅、紫紅**（會被當成背景去掉）。狒狒的臉用**淺褐／米色**，不要粉紅；紫色請偏藍紫。

## 2. 第一段：Boss 兩階段（2 張）
### 2-1 `baboon17`（一階段）→ `art_raw/s17/baboon17.png`
```
A giant living plush toy baboon, standing upright, taller than a person, in the style of a simple Scandinavian furniture-store soft toy: soft brown fuzzy fur, a light beige-tan face and muzzle (NOT pink), round black button eyes, visible stitched seams, very long floppy arms that reach the ground, a long curled tail, small round ears. It looks cute but menacing as a boss, with a wide mischievous grin made of stitches. A few large wooden alphabet blocks float around it. No brand name, no logo, no tag text. Suitable for elementary school students.
Idle animation: the long arms sway, the body squishes softly like a plush toy, alphabet blocks orbit slowly.
```
＋【SHEET】＋【STYLE】

### 2-2 `baboon17p`（二階段「拆線」）→ `art_raw/s17/baboon17p.png`
**附上 `baboon17.png` 當參考圖**：
```
The same plush baboon as the reference image, now in an enraged "torn seams" mode: several seams have split open and white cotton stuffing bursts out of them, loose threads dangle, one button eye hangs crooked by a thread, the stitched grin is wider and angrier, the long arms are raised menacingly, and cotton puffs swirl around it. Not gory at all: only cotton stuffing and thread, no blood. Same size, same position and same baseline as the reference so the two phases line up. Face stays beige-tan, never pink.
Idle animation: cotton puffs swirl, loose threads whip, the body heaves.
```
＋【SHEET】＋【STYLE】

做完：用 §5 去背、切格，產生預覽（8 格一列，棋盤格背景）＋ GIF，停下來給老師看。

## 3. 第二段：背景（1 張）→ `art_raw/s17/bg17.png`
**不要加【STYLE】和【SHEET】**：
```
Pixel art battle background for a side-view turn-based RPG, 16-bit style, wide landscape. A giant children's playroom seen from the size of a tiny hero: the floor is a huge colorful interlocking foam puzzle mat with alphabet-shaped cutouts, receding in perspective. Towers of giant wooden alphabet blocks, a tall bookshelf full of picture books, and an open toy chest stand in the background. At the far left and far right edges, a giant stack of alphabet blocks and a giant crayon stand like pillars (only within the outer 12% of the width). Warm afternoon light from a window. The letters on blocks are simple single capital letters, no words. The center of the image is wide open and clean, the upper middle is empty for a large boss, the bottom-right corner has no tall objects. Slightly muted colors so characters stand out. No characters, no watermark, no pink or magenta.
```
做完：轉成 `out17/assets/bg/battle/bg17.jpg`（JPEG 品質 85，尺寸不變），給老師看。

## 4. 第三段：小怪 6 張、特效 6 張、圖示 2 張
### 4-1 小怪（每張都加【SHEET】＋【STYLE】）
所有小怪：**身體就是那個大寫英文字母本身**（立體、有厚度），沒有人臉，只有兩顆發光小眼睛；除了這個字母，畫面上不能有其他字母或文字。
| 檔名（art_raw/s17/） | 提示詞 |
|---|---|
| `a17.png` | `A sturdy guard creature whose whole body is a big thick capital letter A made of red-orange painted wood like a giant toy block letter, the triangle shape like a fortress, holding a small round shield. Two glowing eyes in the hole of the A. Idle: steady stance, shield shifts slightly.` |
| `e17.png` | `A floating mage creature whose whole body is a big capital letter E made of glossy blue plastic like a toy letter, the three arms of the E crackling with small blue sound-wave rings. Two glowing eyes on the spine. Hovering. Idle: sound rings pulse outward from the three arms.` |
| `i17.png` | `A slim assassin creature whose whole body is a tall thin capital letter I made of dark green metal like a spear, the top and bottom serifs sharpened like blades. Two glowing eyes near the top. Idle: leans forward, ready to lunge, slight sway.` |
| `o17.png` | `A floating healer creature whose whole body is a big round capital letter O, a thick golden-yellow ring like a toy ring, with a soft warm light glowing in the hole. Two glowing eyes on the ring. Hovering. Idle: slowly spins, warm light pulses.` |
| `u17.png` | `A mischievous creature whose whole body is a big capital letter U shaped like a horseshoe magnet: red body with silver-gray tips, small sparks jumping between the two tips. Two glowing eyes on the curve. Idle: wobbles, sparks flicker between the tips.` |
| `y17.png` | `An archer creature whose whole body is a big capital letter Y made of teal wood like a slingshot, a stretched band between the two upper arms holding a small pebble. Two glowing eyes at the fork. Half of its body is teal and half is light purple-blue, showing a double identity. Idle: pulls the slingshot band back and forth.` |

### 4-2 特效（每張加【STYLE】，**不要加【SHEET】**，改加【FXSHEET】）
**【FXSHEET】**：
```
Effect sprite sheet: 8 frames in a grid of 4 columns × 2 rows, equal cells, no grid lines. The effect is centered in every cell, grows from frame 1, peaks around frame 4-5, and fades/dissipates by frame 8. Leave 8% empty margin in each cell. Bright, high contrast, no characters.
```
| 檔名（art_raw/s17/） | 提示詞 |
|---|---|
| `fx_quiz17.png` | `A glowing blank quiz card appearing in a burst of white and gold light, surrounded by a few floating blank alphabet tiles (no letters on them), sparkles.` |
| `fx_echo17.png` | `Concentric blue sound-wave rings blasting outward, echoing twice, with small blue spark particles.` |
| `fx_impale17.png` | `A long dark green spear thrust stabbing forward from left to right with a sharp white flash at the tip and speed lines.` |
| `fx_orbit17.png` | `A warm golden ring of light orbiting and closing around a center point, with soft golden healing sparkles and a thin shield shimmer.` |
| `fx_magnet17.png` | `Red and silver magnetic field lines pulling glowing orbs toward the center, with small electric sparks.` |
| `fx_cotton17.png` | `A violent storm of white cotton stuffing puffs and loose threads bursting outward in all directions, soft but chaotic.` |

### 4-3 圖示（加【STYLE】，**不加**【SHEET】，尺寸 1024×1024）
| 檔名（art_raw/s17/） | 提示詞 |
|---|---|
| `badge_abc17.png` | `A single round gold medal badge, centered: three small stacked wooden alphabet blocks (plain blocks, no readable letters) with a tiny plush monkey sitting on top, a ribbon below. Simple and readable at small size.` |
| `gear_vowel17.png` | `A single legendary necklace item icon, centered: a golden chain necklace with five small round gem pendants in different colors (red, blue, green, yellow, teal), glowing warm aura. No letters. Simple and readable at small size.` |

做完：小怪與特效各產生一張合併圖預覽（§5），圖示產生 128×128 與 80×80 的預覽，停下來給老師看。

## 5. 處理規格（同第十六關）
### 5-1 去背
1. 像素與 (255,0,255) 的色差（RGB 歐氏距離）< 110 視為背景 → alpha 0（GPT 的背景常是 250,2,252，一樣算）。
2. 邊緣去洋紅溢色：靠近背景、偏洋紅的邊緣像素直接清掉（不要調色成粉紅）；邊緣侵蝕 1～2 px。
3. **alpha 二值化**：alpha ≥ 128 → 255，其餘 → 0。
4. 清除面積 < 0.3% 最大連通塊的小雜點。

### 5-2 切格（重要：五階立繪時 GPT 沒有對齊四等分格線）
- **不要用固定 384×512 格線硬切**：先找前景連通塊（可先膨脹幾像素），依每塊的「中心點」落在哪個 4×2 格子來分配，整塊搬進該格；這樣翅膀、特效不會被切掉，也不會混到隔壁格。
- 順序：上排左到右是第 1～4 格，下排左到右是第 5～8 格。

### 5-3 對齊與裁切（同一隻角色的 8 格）
- GPT 每格的位置可能不一致。以**第 1 格為準，用前景遮罩互相關（或質心）把其餘 7 格對齊**；對齊後可以保留很小的上下起伏（±2% 格高），不要讓角色跳來跳去。
- 對齊後算 8 格的聯集邊界框，8 格都用這個框裁切。**不要縮放**；萬一必須縮放，用最近鄰。

### 5-4 合併成圖集
| 成品 | 列（由上到下） | 格子尺寸 | 對齊 |
|---|---|---|---|
| `out17/assets/enemy/abc17_mob.png` | `a17`、`e17`、`i17`、`o17`、`u17`、`y17` | 6 隻裁切後的最大寬、最大高各加 16 px，所有列同一尺寸 | 每格水平置中、**底部對齊**（內容底邊離格底 8 px） |
| `out17/assets/enemy/abc17_boss.png` | `baboon17`、`baboon17p` | 兩隻的最大寬高各加 16 px | 水平置中、底部對齊；**兩階段在格子裡的位置必須一致**（用兩者聯集框一起裁） |
| `out17/assets/fx/abc17_fx.png` | `fx_quiz17`、`fx_echo17`、`fx_impale17`、`fx_orbit17`、`fx_magnet17`、`fx_cotton17` | 6 種的最大寬高各加 16 px | 水平、垂直都置中 |
- 每列 8 格由左到右；圖集寬＝格寬×8，高＝格高×列數。
- 小怪如果體型差很多（例如 I 很細、O 很圓），不要個別縮放，維持原圖比例即可；只要每隻在 GPT 原圖裡大約一樣高就好（重生時可要求 "about the same height as a standing person"）。

### 5-5 轉 256 色
- 三張圖集都用 sharp：`png({ palette: true, colors: 256, dither: 0, compressionLevel: 9 })`；轉前轉後並排存一張比較圖給老師看。

### 5-6 圖示與圖示包
- `badge_abc17` → 去背 → **128×128**（等比、置中、透明邊）→ 鍵 `assets/icons/badge/abc17.png`。
- `gear_vowel17` → 去背 → **80×80** → 鍵 `assets/icons/gear/vowel17.png`。
- 縮小用 lanczos。
- 打包成 `out17/assets/pack/icons17.js`，格式**完全照這個**：
```
window.ICONPACK=window.ICONPACK||{};
window.ICONPACK["assets/icons/badge/abc17.png"]="data:image/png;base64,....";
window.ICONPACK["assets/icons/gear/vowel17.png"]="data:image/png;base64,....";
```

### 5-7 預覽
- 每張圖集另存放大 2 倍、棋盤格背景的預覽 PNG；每隻角色另存 GIF（8 格、每格 120 ms）到 `preview17/`。

## 6. 上傳（老師說「可以上傳」才做；推到素材分支，不是 main）
1. `git fetch origin` 後從 `origin/main` 建分支：`git switch -c art-s17 origin/main`（已存在就 `git switch art-s17`）。
2. 只加入：
   - `assets/enemy/abc17_mob.png`、`assets/enemy/abc17_boss.png`、`assets/fx/abc17_fx.png`、`assets/bg/battle/bg17.jpg`、`assets/pack/icons17.js`（從 `out17/` 複製到 repo 對應路徑）
   - `art_raw/s17/` 全部原圖（不處理、不縮小，方便雲端重做）
3. `git diff --stat origin/main` 確認只有新增這些檔、**沒有動到 `index.html` 或其他檔**。commit 訊息：`第十七關素材（素材分支）`。
4. `git push -u origin art-s17`。**不要合併到 main、不要開 PR。**

## 7. 最後回報（整理成一段文字，老師貼給雲端的 Claude）
```
第十七關素材回報
- 分支 art-s17 commit：____
- abc17_mob.png：圖集 ___×___，格 ___×___，6 列（a17, e17, i17, o17, u17, y17），___ KB
  各列內容在格內的高度（像素）：a17 __、e17 __、i17 __、o17 __、u17 __、y17 __
- abc17_boss.png：圖集 ___×___，格 ___×___，2 列（baboon17, baboon17p），___ KB；內容高度 __
- abc17_fx.png：圖集 ___×___，格 ___×___，6 列（quiz, echo, impale, orbit, magnet, cotton），___ KB
- bg17.jpg：___×___，___ KB
- icons17.js：___ KB，鍵：assets/icons/badge/abc17.png、assets/icons/gear/vowel17.png
- 哪些圖重生過、老師要求改過什麼：____
```
