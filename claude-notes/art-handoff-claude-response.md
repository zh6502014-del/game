整合完成，沒有 commit、沒有 push，也沒有刪除或移動任何舊素材（`git ls-files --deleted` 是空的）。最重要的結論是：**任務 1 的四組借用引用，查過後都不是借用，所以程式一處都沒改。** repo 程式裡完全沒有續篇（J1–J4）的劇情、章節或角色，這些引用都是前傳角色用自己的圖。

## 1. 借用圖引用：全部保留
所有引用處都是前傳角色本人，所以沒有改指到新檔：

| 舊圖 | 引用處 | 實際用途 |
|---|---|---|
| `rin.webp` | `src/js/game.js:612` 決鬥英雄 assassin；`story-stage-assets.js` A1 等場景 | 凜 |
| `gran-young.webp` | `story-stage-assets.js:42-44`（T1–T3） | 少年格蘭（撤離蘭維爾） |
| `shuo.webp` | `story-campaign.js:19`（B1、C4、C5、H1 的我方朔）、`story-energy-ui.js:69`、`game.js:612` | 前傳成年朔 |
| `enemy-blade.webp` | `story-campaign.js:19,22,415`（研究區追兵、外廊看守、王室衛兵 · 劍、查勤劍衛、士兵 · 劍） | 前傳刀兵 |

- `story-campaign.js` 有個 H1 敵人叫「路易斯 · 移夜之主」，那是前傳的 boss，不是續篇的璐易絲。
- `story-art.js` 和 `story-chapter-art.js` 沒有引用這四張圖（`c5-eve-gun-rin.webp` 只是檔名裡剛好有 rin）。
- 等續篇劇情加進程式時，再直接引用 `sequel/` 的新檔就好。

## 2. 移動立繪
這 10 張都還沒被 git 追蹤，所以用 `mv`，從 `assets/story/actors/` 移到 `assets/story/actors/sequel/`：luis、luis-cmd、shuo-steam、shuo-steam-damaged、serson、serson-wheelchair、serson-mecha、serson-blackmarket、mecha-body、royal-officer。舊立繪都留在原位。

## 3. 逐檔修改
- **`docs/design/art/handoff-MANIFEST.md`**
  - 10 列的「目標路徑」改成 `sequel/`。「交接檔案」欄是交接資料夾的原始位置，所以沒改。
  - 更新疑義第 7、8、9 項和第 48 列的說明。
  - 文末新增「整合紀錄」。
- **`docs/design/art/art-bible.md`**：原本指向 repo 外 `/workspace/nightfall/...` 和 `out/...` 的參考圖路徑，改成 `docs/design/art/bible/` 和 `assets/story/actors/sequel/`（共 3 處）。
- **`docs/design/art/sequel-gallery.html`（新增）**：續篇素材展示頁，列出全部 47 個遊戲素材，並標明「尚未接入遊戲」。
- **`art-gallery.html`**：在既有展示頁連結列加一個連結，指向上面這頁。
- **`config/art-budgets.json`**：新增規則 `assets/ui/status/*` → `icon`。這是新資料夾，原本沒有規則，檢查腳本會報錯。
- **`assets/README.md`**：在資料夾說明加上 `story/actors/sequel/`、`story/fx/sequel/`、`story/fx/skill-cards/`、`ui/status/`，也在 enemies 註明 royal-guard。
- **`src/js/preload-manifest.js`**：由腳本重新產生，沒有手改。唯一的變化是 `royal-guard.webp` 進了 core，因為腳本規定 `assets/characters/` 底下的檔案全部是 core；`story` 清單沒有變化。
- **`index.html`、`duel.html`、`story.html`**：由 `version-assets.py` 自動更新，只改了 `preload-manifest.js?v=` 的雜湊值。
- **`sw.js`**：沒改。它沒有素材清單，只在第一次用到 `/assets/` 的檔案時才快取，新檔都是新網址，所以不需要更新快取版本。
- **特效、技能卡、狀態圖示、背景、CG**：都沒有接進遊戲流程，只登錄在展示頁。

**展示頁為什麼放在 docs/：** `preloader.js:148` 會在背景下載 `M.story` 清單裡的所有檔案，而 `build-preload-manifest.py` 會掃描根目錄的每個 `*.html`。如果把素材直接放進 `art-gallery.html`，玩家會在背景多下載大約 6 MB 遊戲根本沒用到的續篇圖，所以改放在 docs/ 底下。

## 4. 執行的腳本與結果
- `check-art-budget.py --strict`（47 個新遊戲素材）：**WITHIN_BUDGET，0 個超出**。第一次跑時 `ui/status/` 沒有規則所以報錯，補上規則後才通過。
- `check-art-budget.py`（全專案稽核）：0 個超出，但 exit 2，原因是 `assets/app-icons/*.png` 共 4 個檔案沒有規則。這是原本就有的問題，和這次無關，我沒有處理。
- `build-preload-manifest.py`：core 76 個檔案、7.5 MB；story 154 個檔案、27.9 MB；版本從 d3e41c04f5 變成 2bca82c048。
- `version-assets.py`：更新了 3 個頁面，CSS 重建後沒有差異。
- README 說要跑的 `tests/tooling/asset-versions.py` **在 repo 裡不存在**，沒辦法執行。

## 5. 最後確認
- 展示頁的 47 個路徑全部存在。
- 交接清單的 53 個目標路徑全部存在。
- art-bible 引用的 `bible/*.png` 全部存在。
- 程式和文件裡已經沒有舊的根目錄立繪路徑。

## 需要人工確認
1. **璐易絲取代哪張舊圖**：art-bible 寫璐易絲是「成年**磷**」，但交接清單寫她取代的是 `rin.webp`，那是**凜**。程式裡凜的引用確定都是凜本人；美術 Bot 原本想取代的可能是 `phosphor.webp`，請確認。
2. **前傳的「王室衛兵 · 劍」**目前用 `enemy-blade.webp`。新的 `royal-guard.webp` 是續篇皇權派衛兵，我沒有換。要不要換牽涉劇情設定，需要你決定。
3. **royal-guard 會被預載**：依腳本規則，它會進 core 預載，所以每個玩家都會下載這張約 114 KB 的圖，即使遊戲還沒用到它。可以接受的話就不用改。
4. **展示頁位置**：如果你比較想把展示放在根目錄的 `art-gallery.html` 裡，就要接受約 6 MB 的背景下載，或者改 `build-preload-manifest.py` 讓它略過展示頁。
5. 交接清單原本就提過的兩點：`bg-hub-station` 三面旗的配色還是暫定；`app-icons` 沒有預算規則，要不要補請你決定。