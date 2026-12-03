# 第十八關「失控實驗室」生圖與素材處理指令（給本機 Claude Code）

> 這份檔案交給 `C:\Dominic\六年三班冒險村` 裡的 Claude Code 執行（放在 GitHub 分支 `cc-notes` 的 `notes/`）。
> **git repo 在 `site\` 這一層**（遠端 `dmrr737/class63-adventure`）；所有 git 指令都在 `site\` 執行。
> 遊戲網址 https://dmrr737.github.io/class63-adventure/ 。程式由雲端的另一個 Claude 負責。
> **你只負責素材**：生圖、去背、切格、合併、轉色、打包、（老師同意後）推到素材分支 `art-s18`。
> **不要改 `main` 分支、不要改 `index.html` 或任何程式。** 做法和第十七關（`89c`、`tools\proc17.mjs`）完全一樣，只是主題與檔名不同。

## 0. 工作規則
1. **先把 `tools\proc17.mjs` 複製成 `tools\proc18.mjs`**，只改檔名、列表與輸出路徑（`s17`→`s18`、`out17`→`out18`、`abc17`→`lab18`、`icons17`→`icons18`），去背、分格、對齊、圖集、轉色、打包的演算法都不要改。
2. 生圖用 `images` MCP 的 `generate_image`（要參考圖時用 `edit_image`）。尺寸一律 **1536×1024**（橫式），圖示另外寫。
3. 原圖存 `art_raw/s18/`；成品放 `out18/`（照路徑結構，例如 `out18/assets/enemy/lab18_mob.png`）；預覽放 `preview18/`。
4. **分段執行，每段做完停下來**給老師看預覽，老師說「OK」才做下一段；老師說要重生就只重生那一張。
5. 每張最多自動重試 2 次（格數不對、背景不是純色、多出文字、出現血腥或粉紅色）。還是不行就停下來回報。
6. **第 0 段**：先把下面「設計重點」念給老師聽，老師確認後才開始生圖。

### 設計重點（給老師確認）
- 場景：學校的自然教室，學生被縮小了；實驗桌、燒杯架、酒精燈、顯微鏡、星座圖、窗邊盆栽。
- 小怪 6 種：酒精燈、燒杯、顯微鏡、槓桿、溫度計、電池，每個都是活過來的實驗器材，只有兩顆發光小眼睛。
- Boss 一階段：教室的半邊人體解剖模型（塑膠玩具質感、不血腥）；二階段：皮膚和零件掉光，剩一副會丟肋骨的骨骼標本。

## 1. 共同提示詞片段
**【STYLE】**（每個生圖提示詞的結尾都加）：
```
Pixel art game sprite, 16-bit SNES-era style, crisp hard pixel edges, no anti-aliasing, no blur, limited palette, clean dark outline. Solid flat pure magenta background (#FF00FF) filling the entire canvas, no gradient, no floor, no cast shadow on the background. No extra text, no words, no numbers, no watermark, no logos or brand marks. Cartoonish and friendly for elementary school students, absolutely no blood or gore.
```
**【SHEET】**（Boss、小怪的 8 格動畫再加）：
```
Sprite sheet: 8 animation frames arranged in a grid of 4 columns × 2 rows, all cells equal size, no grid lines, no borders, no gaps drawn. The same character in every cell, same size, same position, feet on the same baseline, forming a smooth looping idle animation (frame 1 to 8 left-to-right, top row then bottom row). Leave at least 8% empty margin around the character in every cell; nothing touches the cell edges. The character faces LEFT (three-quarter view toward the left side).
```
**禁用顏色**：角色和特效**不要用粉紅、洋紅、紫紅**（會被當成背景去掉）。人體模型的內臟零件用**紅、橘、黃、藍、綠**的塑膠色，**絕對不要粉紅**；皮膚用米色／淺膚色；紫色請偏藍紫。

## 2. 第一段：Boss 兩階段（2 張）
### 2-1 `body18`（一階段「人體模型」）→ `art_raw/s18/body18.png`
```
A giant living classroom anatomy model come to life as a boss, standing upright, taller than a person. It is a plastic school science toy: the left half of its body has smooth beige plastic skin, the right half is open and shows colorful removable plastic organ pieces (a red heart, orange-yellow lungs, a yellow-brown stomach, blue intestines) and white bones, like a toy puzzle. Glowing yellow eyes, a stiff mechanical grin, visible joint seams and a small metal stand base under its feet. It looks like a toy, cute but menacing, clean and bright, not realistic, no blood, no gore, organs are plastic toy parts only, no pink colors.
Idle animation: the arms swing stiffly, joints click, one plastic organ piece wobbles in and out of its slot.
```
＋【SHEET】＋【STYLE】

### 2-2 `bone18`（二階段「骨骼標本」）→ `art_raw/s18/bone18.png`
**附上 `body18.png` 當參考圖**：
```
The same classroom model as the reference image, but now all the plastic skin and organ pieces have fallen off, leaving only a white school skeleton model with a big ribcage clearly showing many separate ribs (12 pairs). Glowing yellow eyes in the skull, a wide clattering jaw, bony hands raised menacingly, still standing on the small metal stand base. A few single rib bones float around it, ready to be thrown. Cartoon toy skeleton, not scary-realistic, no blood. Same size, same position and same baseline as the reference so the two phases line up.
Idle animation: the jaw clatters, the ribcage rattles, floating ribs orbit slowly.
```
＋【SHEET】＋【STYLE】

做完：用 §5 去背、切格，產生預覽（8 格一列，棋盤格背景）＋ GIF，停下來給老師看。

## 3. 第二段：背景（1 張）→ `art_raw/s18/bg18.png`
**不要加【STYLE】和【SHEET】**：
```
Pixel art battle background for a side-view turn-based RPG, 16-bit style, wide landscape. An elementary school science classroom seen from the size of a tiny hero: the floor is the top of a huge wooden lab table receding in perspective. In the background: shelves with glass flasks and test tube racks, a poster of constellations, a big periodic-table-style grid poster with no readable letters, potted plants on a sunny windowsill, a blackboard with simple chalk diagrams (no words). At the far left and far right edges, a giant glass beaker and a giant test tube stand like pillars (only within the outer 12% of the width). Bright afternoon light. The center of the image is wide open and clean, the upper middle is empty for a large boss, the bottom-right corner has no tall objects. Slightly muted colors so characters stand out. No characters, no words, no numbers, no watermark, no pink or magenta.
```
做完：轉成 `out18/assets/bg/battle/bg18.jpg`（JPEG 品質 85，尺寸不變），給老師看。

## 4. 第三段：小怪 6 張、特效 6 張、圖示 2 張
### 4-1 小怪（每張都加【SHEET】＋【STYLE】）
所有小怪：**身體就是那個實驗器材本身**，沒有人臉，只有兩顆發光小眼睛（可以有很短的小手小腳）；畫面上不能有文字或數字。每隻在原圖裡大約一樣高（about the same height as a standing person）。
| 檔名（art_raw/s18/） | 提示詞 |
|---|---|
| `lamp18.png` | `A living glass alcohol lamp creature: a round clear glass bottle body with a metal cap and a cotton wick on top burning with a bright blue-and-orange flame like hair. Two glowing eyes on the glass. Idle: the flame flickers and grows, the body bobs.` |
| `beaker18.png` | `A living glass laboratory beaker creature, filled with bubbling bright green liquid, bubbles popping out of the top, a few drips running down the outside. Two glowing eyes on the glass. Short stubby legs. Idle: the liquid sloshes and bubbles.` |
| `scope18.png` | `A living school microscope creature: a sturdy dark blue metal microscope with a big round eyepiece and lens, the lens glows like a third eye with a soft cyan light. Two glowing eyes on the arm of the microscope. Idle: the tube focuses up and down, the lens light pulses.` |
| `lever18.png` | `A living wooden lever creature: a thick wooden plank balanced on a solid triangular metal fulcrum like a seesaw, with a heavy iron weight on one end and a small pulley wheel with rope on the other. Two glowing eyes on the fulcrum. Sturdy and heavy looking. Idle: the plank tilts back and forth, the weight swings.` |
| `thermo18.png` | `A living glass thermometer creature, tall and slim, standing upright; the upper half of its body is icy blue with frost, the lower half is hot red with a small heat shimmer, the liquid line moves up and down. Two glowing eyes near the top. Idle: the liquid line rises and falls, frost and heat flicker.` |
| `battery18.png` | `A living big cylindrical battery creature: a yellow and black battery body with a silver metal top terminal, small electric sparks jumping around it, a tiny glowing light bulb floating above its head. Two glowing eyes on the body. No letters, no plus or minus signs. Idle: sparks crackle, the bulb flickers.` |

### 4-2 特效（每張加【STYLE】，**不要加【SHEET】**，改加【FXSHEET】）
**【FXSHEET】**：
```
Effect sprite sheet: 8 frames in a grid of 4 columns × 2 rows, equal cells, no grid lines. The effect is centered in every cell, grows from frame 1, peaks around frame 4-5, and fades/dissipates by frame 8. Leave 8% empty margin in each cell. Bright, high contrast, no characters.
```
| 檔名（art_raw/s18/） | 提示詞 |
|---|---|
| `fx_quiz18.png` | `A glowing blank quiz card appearing in a burst of white and gold light, surrounded by floating small glass flasks and bubbles, sparkles. No writing on the card.` |
| `fx_burn18.png` | `A burst of blue-and-orange alcohol flame engulfing a center point, with embers and heat waves.` |
| `fx_acid18.png` | `A splash of bright green acid liquid with bubbles and hissing green vapor spreading outward.` |
| `fx_lock18.png` | `A big glowing cyan magnifying lens circle with a crosshair locking onto a center point, with a scanning ring closing in.` |
| `fx_rib18.png` | `A single white curved rib bone spinning fast as a projectile, flying from right to left with white speed lines and a small impact flash at the left end.` |
| `fx_spin18.png` | `A whirlwind of many white bones spinning in a circle around a center point, with dust and motion lines.` |

### 4-3 圖示（加【STYLE】，**不加**【SHEET】，尺寸 1024×1024）
| 檔名（art_raw/s18/） | 提示詞 |
|---|---|
| `badge_lab18.png` | `A single round gold medal badge, centered: a small glass flask with bubbling green liquid in front of a tiny microscope, a ribbon below. Simple and readable at small size.` |
| `gear_goggles18.png` | `A single legendary item icon, centered: a pair of clear laboratory safety goggles with a thick blue rubber strap, the lenses reflecting a glowing cyan shine, warm golden legendary aura. Simple and readable at small size.` |

做完：小怪與特效各產生一張合併圖預覽（§5），圖示產生 128×128 與 80×80 的預覽，停下來給老師看。

## 5. 處理規格（同第十七關，用 `proc18.mjs`）
### 5-1 去背
1. 與 (255,0,255) 的色差（RGB 歐氏距離）< 110 視為背景 → alpha 0；從四邊往內填滿判斷。
2. 邊緣去洋紅溢色：靠近背景、偏洋紅的邊緣像素直接清掉（不要調色成粉紅）；邊緣侵蝕 1～2 px。
3. **alpha 二值化**：alpha ≥ 128 → 255，其餘 → 0。
4. 清除面積 < 0.3% 最大連通塊的小雜點。**注意：`bone18` 飄浮的肋骨、`fx_spin18` 的骨頭是分開的小塊，不要被當雜點清掉**（門檻必要時調低，處理後檢查預覽）。

### 5-2 切格
- 依前景連通塊的「中心點」落在哪個 4×2 格子來分配（`toFrames()`），不要用固定格線硬切。
- 順序：上排左到右第 1～4 格，下排第 5～8 格。

### 5-3 對齊與裁切
- 以第 1 格為準，前景遮罩互相關對齊其餘 7 格；保留 ±2% 格高以內的起伏。
- 8 格聯集邊界框一起裁切。**不要縮放**；必須縮放時用最近鄰。

### 5-4 合併成圖集
| 成品 | 列（由上到下） | 格子尺寸 | 對齊 |
|---|---|---|---|
| `out18/assets/enemy/lab18_mob.png` | `lamp18`、`beaker18`、`scope18`、`lever18`、`thermo18`、`battery18` | 6 隻裁切後的最大寬、最大高各加 16 px，所有列同一尺寸 | 每格水平置中、**底部對齊**（內容底邊離格底 8 px） |
| `out18/assets/enemy/lab18_boss.png` | `body18`、`bone18` | 兩隻的最大寬高各加 16 px | 水平置中、底部對齊；**兩階段位置必須一致**（用兩者聯集框一起裁） |
| `out18/assets/fx/lab18_fx.png` | `fx_quiz18`、`fx_burn18`、`fx_acid18`、`fx_lock18`、`fx_rib18`、`fx_spin18` | 6 種的最大寬高各加 16 px | 水平、垂直都置中 |
- 每列 8 格由左到右；圖集寬＝格寬×8，高＝格高×列數。
- 小怪體型差很多（溫度計細長、燒杯矮胖）時不要個別縮放，維持原圖比例。

### 5-5 轉 256 色
- sharp：`png({ palette: true, colors: 256, dither: 0, compressionLevel: 9 })`；轉前轉後並排存比較圖給老師看。

### 5-6 圖示與圖示包
- `badge_lab18` → 去背 → **128×128**（等比、置中、透明邊）→ 鍵 `assets/icons/badge/lab18.png`。
- `gear_goggles18` → 去背 → **80×80** → 鍵 `assets/icons/gear/goggles18.png`。
- 縮小用 lanczos。打包成 `out18/assets/pack/icons18.js`，格式完全照這個：
```
window.ICONPACK=window.ICONPACK||{};
window.ICONPACK["assets/icons/badge/lab18.png"]="data:image/png;base64,....";
window.ICONPACK["assets/icons/gear/goggles18.png"]="data:image/png;base64,....";
```

### 5-7 預覽
- 每張圖集另存放大 2 倍、棋盤格背景的預覽 PNG；每隻角色另存 GIF（8 格、每格 120 ms）到 `preview18/`。

## 6. 上傳（老師說「可以上傳」才做；推到素材分支，不是 main）
在 `site\` 執行：
1. `git fetch origin` 後從 `origin/main` 建分支：`git switch -c art-s18 origin/main`（已存在就 `git switch art-s18`）。
2. 只加入：
   - `assets/enemy/lab18_mob.png`、`assets/enemy/lab18_boss.png`、`assets/fx/lab18_fx.png`、`assets/bg/battle/bg18.jpg`、`assets/pack/icons18.js`（從 `out18/` 複製到 repo 對應路徑）
   - `art_raw/s18/` 全部原圖（不處理、不縮小，方便雲端重做）
3. `git diff --stat origin/main` 確認只有新增這些檔、**沒有動到 `index.html` 或其他檔**。commit 訊息：`第十八關素材（素材分支）`。
4. `git push -u origin art-s18`。**不要合併到 main、不要開 PR。** 推完切回 `main`。

## 7. 最後回報（整理成一段文字，老師貼給雲端的 Claude）
```
第十八關素材回報
- 分支 art-s18 commit：____
- lab18_mob.png：圖集 ___×___，格 ___×___，6 列（lamp18, beaker18, scope18, lever18, thermo18, battery18），___ KB
  各列內容在格內的上緣 y（像素）：lamp18 __、beaker18 __、scope18 __、lever18 __、thermo18 __、battery18 __
- lab18_boss.png：圖集 ___×___，格 ___×___，2 列（body18, bone18），___ KB；內容高度 __
- lab18_fx.png：圖集 ___×___，格 ___×___，6 列（quiz, burn, acid, lock, rib, spin），___ KB
- bg18.jpg：___×___，___ KB
- icons18.js：___ KB，鍵：assets/icons/badge/lab18.png、assets/icons/gear/goggles18.png
- 哪些圖重生過、老師要求改過什麼：____
```
