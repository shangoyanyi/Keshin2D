# 這個 fork 改了什麼

`shangoyanyi/Keshin2D` 是 [rotejin/Keshin2D](https://github.com/rotejin/Keshin2D) 的 fork，給 [my-keshin2d-models](https://github.com/shangoyanyi/my-keshin2d-models)（Hiyori 宇宙角色的口播模型）用。上游的說明（`README.md`、`AGENTS.md`）照原樣保留；這份只寫 fork 多加的東西。

- **基準：** 上游 0.2.0（`ff2cfd9`）。
- **改到的檔案：** 只有 `js/avatar.js`。
- **給 my-keshin2d-models 用的版本：** tag `hiyori-v1`（以後引擎有新改動就打新的 tag，my-keshin2d-models 的 `AGENTS.md` 會寫目前搭配哪一個）。

## 新增的設定（寫在模型的 `model.json`）

| 設定 | 作用 | 沒寫時 |
|---|---|---|
| `hairClumps[名稱].amp` | 該房的擺動倍率 | 1，和上游一樣 |
| `hairClumps[名稱].flare` | 擺動時毛先往外開的角度（弧度，左負右正），停下來回原位 | 0，和上游一樣 |
| `hairCurve` | 各種房的擺動曲線指數，例如 `{"back": 2}` 讓後髮以 t² 擺動、髮根幾乎不動 | 1.55，和上游一樣 |
| `crownWeld` | `{layers, shell, y0, y1}`：頭頂（y0 以上）讓列出的圖層用同一套動作（`shell: "front"` 跟前殼，預設後殼），到 y1 漸漸回到各自的動作，轉頭時頭頂不錯開 | 不作用，和上游一樣 |
| `crownTopDepth` | 0～1。頭頂前殼在頭頂的深度比例：0 讓頭頂輪廓轉頭時不往轉向那側滑（長直髮），1 讓頭頂的角保持圓（蓬鬆短髮） | 0（**和上游不同**，見下） |
| `chinZ` | 下巴（頰以下）轉頭時往前凸的倍率，V 字尖下巴的模型調小（例如 0.4）可避免轉頭時下巴凸出 | 1，和上游一樣 |
| `backZ` | 後髮的房（`clumpBack`）轉頭時，往顏的反方向偏移的量的倍率；調小可以讓後腦的頭髮和前髮轉頭時不明顯錯層（例如 0.4） | 1，和上游一樣 |
| `motion` | 設成 `"workbench"` 時，整個頭身的動作改照 Rin 工作台的公式：頭部轉動（臉、五官、耳、髮飾的視差位移與整頭 roll）、呼吸（`sin(2t)*3`）、瞳孔視線、髮束分段位移與彈簧（髮尾、呆毛、墜飾）、領巾與珍珠、手臂 FK、裙擺。嘴型對嘴、眨眼與眼型過渡、眉毛、表情淡入仍用引擎原本的。網址加 `wb=0` 可暫時關掉（對照用） | 不作用，和上游一樣 |
| `wbHair` | 設成 `2` 時（要和 `motion: "workbench"` 一起用），髮束的式改成工作台 v0.1.3（日和）的版本：頭頂顱骨鎖定（`crownX = hx*0.03`）、後頭部奧 L115 跟著動、後髮 0.28～0.78 轉為視差、前髮與前髮側束剛性跟頭（毛尾才微擺）。不寫或寫 `1` 是 Rin 的式 | 不作用，和 `motion` 的 Rin 式一樣 |
| `eyeOpenClip` | 大於 0 時，眼球改成限制在「瞇起的眼縫」內：白目遮罩依表情的開口比例（ジト目 0.48、怒り 0.56、困り 0.76，同工作台）在垂直方向壓縮，`1` 為完全照工作台比例。解決瞇眼美術下半沒有眼白、眼球露到眼皮外的問題 | 眼球只被整顆白目遮罩住 |
| `eyeOpenAnchor` | 搭配 `eyeOpenClip`：壓縮的基準線，白目高度的比例（0 為上緣、1 為下緣），預設 `0.84`。日和 v3 用 `0.55` | `0.84` |
| `joints.armR`／`joints.armL` | 手臂的肩（`sh`）、肘（`el`）、腕（`wr`）座標，各自 `[x, y]`。`motion: "workbench"` 的手臂 FK 用這組，一個角色一組 | 不寫就用 Rin 的座標（和前一版相同） |

**和上游不同的預設：** 前殼（`clumpFront`）的深度改成從頭頂往下漸增，`crownTopDepth` 沒寫時等於 0。上游的行為接近 `crownTopDepth: 1`。這是日和需要的預設；要和上游一樣，模型寫 `"crownTopDepth": 1`。

## 逐格驅動（錄口播影片用）

網址加 `?ext=1` 時，畫面不自己動，改由外部程式呼叫 `window.__ext(t, dt, draw)` 逐格推進並取回畫面（PNG data URL）；外部程式可以設 `window.__track(t, applyVowels, setExpr, mouse)`，每格套用嘴型、表情與視線。my-keshin2d-models 的 `shared/video/drive.py` 用這個輸出透明背景畫格。沒加 `?ext=1`、沒設 `__track` 時和上游一樣。

## 跟上游更新

```bash
git remote add upstream https://github.com/rotejin/Keshin2D   # 第一次
git fetch upstream
git merge upstream/main        # 有衝突就照上面的表把功能保留下來
```

合併後用 my-keshin2d-models 的 `shared/tools/snap.py` 截日和、梨夏的正面、左右轉頭、頭髮晃動，和合併前比對，沒問題再打新的 tag，並更新 my-keshin2d-models 的 `AGENTS.md`。
