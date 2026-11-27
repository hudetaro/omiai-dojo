# assets/ — 素材の置き場・名前・大きさ（正本）

data/*.json が参照するメディアをここに置く。**素材の置き場・名前・大きさの正本はこのファイルだけ**（CLAUDE.md・AGENTS.md・企画ひな形・一撃生成スキル・素材発注書は、ここを指すだけにする。v5.0 の全体点検で統一）。

## フォルダ構成

```
assets/
├ title/                 ← トップ画面（★v5.0）＝キービジュアル keyart.jpg（1120×840）・過去作品のカードの絵（560×420）
├ bg/                    ← 背景 bg_<場所>_<時間>.jpg
├ cg/<シーンID>/         ← イベントCG <カットID>.jpg
├ portrait/              ← 立ち絵 <キャラID>_<服装ID>_<表情ID>.png（全身 1 枚・透過）。キャラごとのフォルダ portrait/<キャラID>/ も可
├ portrait_video/<立ち絵ID>/ ← 動く立ち絵（任意）idle.webm など
├ video/<シーンID>/      ← ノベル動画 <カットID>__<種別>.mp4
├ osawari/<シーンID>/    ← おさわりの動画 <台帳ID>.mp4
├ sprites/               ← 歩行スプライト（セル 48×64・3 列×4 行＝144×256）
├ audio/
│  ├ bgm/  se/           ← BGM・効果音（声以外の音）
│  └ voice/<キャラ>/     ← セリフボイス・喘ぎループ（voice/aegi/）
├ items/  ui/  tools/  minigame/<ゲーム名>/  tutorial/
└ tilemaps/  tilesets/  field3d/  world3d/   ← フィールド（semantic から生成・3D の素材）
```

## ★素材の一覧（置き場・名前・大きさ）

| 素材 | 置き場・名前 | 大きさ |
|---|---|---|
| **イベントCG** | `assets/cg/<シーンID>/<カットID>.jpg`（カットID はシーンID で始める。例 `h_akane_01/h_akane_01_c03.jpg`）。旧来の `assets/cg/cg_*.{png,jpg}`（直下）も読める | **横 4:3**＝Anima 1152×864／NovelAI 1024×768。**縦は禁止** |
| 背景 | `assets/bg/bg_<場所>_<時間>.jpg`（例 `bg_classroom_evening.jpg`）。`assets/cg/bg_*` は旧来の置き場＝道具は読める（**`bg_` で始まれば背景**として扱う）が、新しく置かない | 1920×1080（16:9） |
| 立ち絵 | `assets/portrait/<キャラID>_<服装ID>_<表情ID>.png`（全身 1 枚・透過）。キャラごとのフォルダ `assets/portrait/<キャラID>/…` も可（道具は中のフォルダまで読む） | **縦 3:4**＝Anima 864×1152／NovelAI 768×1024 |
| 動く立ち絵（任意） | `assets/portrait_video/<立ち絵ID>/`（立ち絵ID＝静止画の立ち絵のファイル名から拡張子を外した物）に `idle.webm`＋リーズナブル仕様は `talk_intro.webm`・`talk_loop.webm`／高品質仕様は `mouth.json`＋口の絵 `mouth_0〜3.png`（tachie-lipsync の `ゲーム用/` に出た物を全部入れる。声の間に描くのは 1〜3・`mouth_0` は mouth.json の idle が指す立ち絵だけ描く）。対応表＝`game/src/modules/novel/portraitVideos.json`（下の「動く立ち絵」） | 静止画と同じ縦横比（tachie の標準 672×896・透過 WebM VP9） |
| 動画（ノベル） | `assets/video/<シーンID>/<カットID>__<種別>.mp4`（種別＝`loop`／`intro`／`to_<行き先>` など） | 横 4:3（元の CG と同じ比率） |
| おさわりの動画 | `assets/osawari/<シーンID>/<台帳ID>.mp4` | 枠と同じ比率 |
| 歩行スプライト | `assets/sprites/<キャラ>_<variant>.png`（例 `akane_normal.png`） | セル 48×64・3 列×4 行＝**144×256**（12 コマ・下/左/右/上） |
| ボイス | `assets/audio/voice/<キャラID>/<行ID>.mp3`（行ID＝シナリオの text の id・下の「ボイス」） | — |
| BGM | `assets/audio/bgm/bgm_<key>_-20LUFS.mp3`（**−20 LUFS にそろえて名前に書く**・下の「音の大きさ」） | 音の大きさ −20 LUFS |
| トップのキービジュアル（★v5.0） | `assets/title/keyart.jpg`（別の名前は `game.config.ts` の `titleKeyart`）。「クリック／タップで開始」の画面も同じ絵 | **1120×840**（4:3・真ん中に収めて出し、周りは同じ絵をぼかす） |
| 過去作品のカード（★v5.0） | `assets/title/works/<名前>.jpg`（`data/title/works.json` の `image`）。何枚かを 1 枚に並べたまとめ画像でもよい（`cell` で何番目か・見本 `assets/title/works_sheet.jpg`） | 1 枚 **560×420**（4:3） |
| 起動の導入の動画（任意・★v5.0） | `assets/video/title/opening.mp4`・`pv.mp4` など（`data/title/intro.json` に書いた物だけ流す） | 画面いっぱいに収める（contain） |
| 効果音のループ・喘ぎのループ | `assets/audio/se/…/<名前>_-26LUFS.mp3`・`assets/audio/voice/aegi/<キャラ>_aegi_lv3_-30LUFS.ogg` のように**測った音の大きさを名前に書く**（名前に無い物は `npm run audio:measure` が測って表に書く・下の「音の大きさ」） | 名前に書いた LUFS |

- **1 枚絵のイベントCGは横だけ**。ゲーム画面は横で絵の全体を見せる表示＝縦の CG は左右の帯が広がり、見せ場で絵が小さくなる。縦を使ってよいのは立ち絵だけ。
- **Anima と NovelAI の大きさはどちらでもよい**（同じ比率なので、エンジンが表示の大きさを合わせる）。ただし 1 作品の中で画像のエンジンは混ぜない（画風の統一・CLAUDE.md §素材エンジンの使い分け）。
- 画面は 16:9 だが、CG を 16:9 に合わせて作り直さない（左右の帯はキットの仕様・CLAUDE.md の「16:9 の画面に合わせない」）。
- 大きさの検査＝`npm run ledger`（値は作品の `game/pipeline.config.mjs` の `assetSizeRules`）。

## 名前の決まり

### シーンID（すべてを貫く 1 つの名前）
シナリオのラベル・CG のフォルダ名・gallery.json の ID・素材マニフェスト・発注書で**同じ ID を使う**：

```
Hシーン       : h_<キャラ>_<通し番号2桁>[_<slug>]   例 h_akane_01 / h_akane_03_hokenshitsu
一般イベント   : ev_<slug>                          例 ev_confession / ev_hokenshitsu_evening
エンディング   : ed_<キャラ>_<type>                 例 ed_akane_true / ed_common_bad
```

### CG（カット）
```
assets/cg/<シーンID>/<シーンID>_c01.jpg … c02, c03, …
```
- **カットID＝`<シーンID>_c<番号2桁>`**（差分も同じ形で番号を続ける）。量産のスロット ID＝カット ID（英小文字・数字・`_` だけ）で、`event-cg-pipeline` の納品（`deliver.py`）がこの名前で入れる。シーンID＝カットID の最後の `_c<2桁>` より前。
- 体位・局面（挿入→ピストン→絶頂→事後）が動くたびにカットを足す（密度の決まり＝CLAUDE.md §CG・Hシーンの絵の作り方）。
- **ゲームに入れるのは jpg（品質 92）**。NovelAI の png 原本（プロンプトと seed 入り）は作業フォルダ（`games/<作品>/作業/CG/<バッチ名>/`）に残し、ゲームには入れない。
- 採用した絵を決まりの名前で assets へ写すのは `event-cg-pipeline` の納品（`scripts/deliver.py`・古い版は `_納品履歴/<日時>/` へ）。

### 背景
- `assets/bg/bg_<場所>_<時間>.jpg`。場所だけの絵（キャラが写らない）は背景として扱う。
- 旧来の `assets/cg/bg_*` に置いた作品はそのままでよい（道具は `bg_` で始まる名前を背景として読む）。新しい背景は `assets/bg/` に置く。

### 立ち絵（★基本＝全身 1 枚式）
```
assets/portrait/<キャラID>_<服装ID>_<表情ID>.png   例 akane_school_smile.png / akane_home_open_shy.png
```
- 表情ごとに**独立した全身 1 枚の絵**（体は同じで顔だけ違う。NovelAI＝`--expr`・Anima＝`anima-expression-set` の後掛け）。DSL は `cast`（在室全員）／`cast_update`（1 人の表情・服装の差し替え）／`portrait src:"…"`。
- **キャラID・服装ID＝画像エンジンの正本のキー**（NovelAI＝作品の `presets/characters.json`・`presets/outfits.json`／Anima＝`ClaudeCode/企画/キャラ確定プロンプト.yaml` の characters と衣装キー）。シーン設計のステージング表・台本の【在室】・§0 画像設計表の「服装」列・立ち絵の名前で、全部同じ ID を書く。ID は英小文字で書く（例 キャラ `akane`・服装 `home`。キャラID は英小文字と数字だけ＝`_` と `-` は使わない）。状態（はだけ・下着・裸）は ID の末尾で表す（例 `home` → `home_open`・`underwear`・`nude`）。NovelAI の `presets/outfits.json` はキャラをまたぐキーなので `<キャラID>-<服装ID>`（例 `akane-home`）＝立ち絵の名前では `akane_home_…`。
- **表情ID＝14 表情**：`normal` `shy` `aroused` `toro` `smile` `angry` `tears` `frustrated` `troubled` `shocked` `climax` `tired` `smirk` `determined`（Anima の `anima-expression-set` と NovelAI の `expression-set.md` の先頭 14 は同じ名前）。
- **画面での置き方（★v5.0＝立ち絵の置き方の規格）**：下の端＝画面の下の端・高さ＝画面の高さの 92%・幅＝高さ×絵の縦横比（絵の縦横比のまま箱を作る＝下の端が必ずそろう）。女性は横 70%・相手は 30%。絵の下の端（膝の上で切った立ち絵の切り口）は画面の下の端＝窓の裏に来る。1 キャラの立ち絵は全部同じ大きさ・同じ縦横比で書き出す（表情の差分は同じ置き方になる）。衣装ごと・キャラごとの大きさ・上下の微調整は `game/src/modules/novel/portraitLayout.json` の `per`（決まり＝`game/AGENTS.md`「立ち絵の置き方の規格」）。
- **立ち絵の一覧**（予定・実在・使われているラベル・大きさ・足りない物）＝`npm run portraits`（`ClaudeCode/企画/台帳_立ち絵.csv`／縮小画像つきの `台帳_立ち絵.html`）。手で台帳を作らない。予定（キャラ・服装・表情の一覧）は `ClaudeCode/企画/キャラ素材表.json`（書式＝企画ひな形 `045`）。

**例外＝重ね式（base＋face）** — `see-through-decompose` で 1 枚絵を**パーツに分解した時だけ**：
```
assets/portrait/<キャラ>/<キャラ>_base_<服装>.png   ＋   assets/portrait/<キャラ>/<キャラ>_face_<表情>.png
```
- 全部同じキャンバス・透過 PNG。DSL は `portrait layers:[…]`。**在室（cast）では使えない**。一撃生成・見本・雛形の標準にはしない。
- 表情の後掛け（ADetailer）は「顔だけ差し替えた全身の絵」を出す＝顔だけの透過レイヤーはできない。後掛けで作った立ち絵は必ず 1 枚式。

### 動く立ち絵（任意・上位の道）
```
assets/portrait_video/akane_home_smile/idle.webm   ← assets/portrait/akane_home_smile.png の動く版
```
- 作り方＝`tachie-video`（待機・口パクのループ）／`tachie-lipsync`（声に合わせて口だけ開け閉め）。基本は静止画の立ち絵で、動かすのは高品質にしたい作品だけ（`001` の「立ち絵＝動く」・`pipeline.config.mjs` の `portraitMode: 'video'`）。
- **静止画の PNG も必ず置く**（動画の用意ができるまで・Safari／iPhone・動画が読めない時に出す）。1 立ち絵で数 MB＝合計を見積もってから入れる。
- 対応表＝`game/src/modules/novel/portraitVideos.json`（ここに ID を足した立ち絵だけが動く。無い立ち絵は静止画のまま）：
  `{ "root": "assets/portrait_video/", "ids": ["akane_home_smile", "akane_home_normal"], "mouth": { "akane_home_smile": [300, 214, 378, 298] } }`
  - `ids`＝動く立ち絵の ID／`mouth`＝声に合わせて口だけ開け閉めする立ち絵の印（値は口の範囲の目安 [左,上,右,下]＝tachie-lipsync の口.json の「口の位置」）／`root`＝動画の置き場の親（既定 `assets/portrait_video/`）。
  - 印なし（リーズナブル仕様）＝`idle.webm`・`talk_intro.webm`・`talk_loop.webm`（tachie-video の `透過/`）。印あり（高品質仕様）＝`idle.webm`＋`mouth.json`・口の絵 `mouth_0〜3.png` など（tachie-lipsync の `ゲーム用/` の中身をそのまま全部・エンジンは名前を決め打ちせず mouth.json の sprites・idle の名前で読む）。**`mouth.json` はその `idle.webm` で作ってある＝組で入れる**（別の待機の動画と混ぜない）。
  - ファイルの中身と流し方の詳細＝`tachie-lipsync` の `references/ゲーム組み込み.md`。DSL は変わらない（`game/AGENTS.md` の「動く立ち絵」）。
- **確かめ方**＝`npm run portraits`（`台帳_立ち絵.csv` の「動く立ち絵」「動画のファイル」「動画の状態」の列＝対応表に載っているか・ファイルがそろっているか・mouth.json が指す絵があるか・静止画があるか・置き場にあるのに対応表に無い動画）。`npm run release:check` も同じ物を見る（欠けは警告＝エンジンは静止画か待機だけに戻る・フォルダやファイルの名前の大文字小文字の違いは止める＝exe の中でだけ見つからない）。

### 動画
- **ノベル動画**＝`assets/video/<シーンID>/<カットID>__<種別>.mp4`（元の CG と同じ 4:3。例 `h_akane_01_c03__loop.mp4`・`h_akane_01_c03__to_c04.mp4`）。採用した動画も `deliver.py` がこの名前で入れる。動画の台帳＝`ClaudeCode/企画/台帳_動画.json`（1 テイク 1 行・納品が書く）。導入→ループの続け方・ループの切れ目で替える書き方（`then`・`atLoopEnd`）＝`game/AGENTS.md` の「ノベル動画」。
- **動画の音は鳴らない**＝ゲームの動画はループか遷移だけ・口パクさせない（エンジンは消音で流す・音は喘ぎの音 `aegi`・SE・BGM で付ける）。例外＝制作者がフルアニメを指定した場面だけ、口パク・声入りの動画を video の `sound` で鳴らす（`game/AGENTS.md`「ノベル動画」）。
- **おさわりの動画**＝`assets/osawari/<シーンID>/<台帳ID>.mp4`。**背景込みの不透明な mp4 が標準**（枠と同じ比率）。おさわりの素材とイベントCGは互いに流用しない。
- **背景の透明な動画**（立ち絵・キャラ絵を背景に重ねる時だけ）＝webm（VP9 の透過）。作り方＝`h3-transparent-video`。

### スプライト・ボイス
```
assets/sprites/<キャラ>_<variant>.png              例 akane_normal.png（セル48×64・3列×4行＝144×256px・下/左/右/上）
assets/audio/voice/<キャラID>/<行ID>.mp3                例 akane/h_akane_01_012.mp3（行ID＝シナリオの text の id）
```
- **ボイスの名前は行 ID（★v5.0）**＝シナリオの text 命令の `id`（`<ラベル>_NNN`。台本往復と merge が振り、本文を直しても変わらない）＝行を足しても消しても声と行がずれない。入れるのと配線は `npm run voice:wire`（Irodori・ElevenLabs の出力を `<行ID>.mp3` の名前で採用のフォルダに集めて流す）。声を付ける行の一覧と方式ごとの下書きは `npm run voice:lines`（`台帳_声の行.csv`）。
- 前の形（`<ラベル名>_<行番号2桁>.mp3`）で配線した作品は、そのまま鳴る（配線済みの `voice` は道具が変えない）。
- 形式は mp3 が標準（Irodori・ElevenLabs の出力がそのまま置ける）。声優の納品が wav/ogg でもエンジンはそのまま鳴らせる＝変換は不要。
- 声優に依頼した分（`seiyuu-order`）は、収録台本のファイル名（例 `HRN_A03_0140.wav`）のまま同じ `voice/<キャラ>/` に置く＝再録の依頼で名前を照合するので変えない。AI 音声と併用しても、どちらも台本の `voice=`（DSL の `voice`）で行に紐付く。
- 喘ぎループは `voice/aegi/<キャラ>_aegi_lv3_-30LUFS.ogg`（音の大きさを名前に書く＝下の「音の大きさ」。DSL `aegi`／`aegi_stop`＝`game/AGENTS.md`）。作り方＝`irodori-tts-game-voice` の `references/喘ぎアンビエント制作ガイド.md`。
- **音は「誰が出す音か」で分ける**：キャラの声（セリフ＋喘ぎ）＝`voice/`、声以外（パンパン音・水音・環境・UI）＝`se/`（`se/ero/`・`se/env/`・`se/ui/`）。
- 男性の声は `voice/<男性のキャラID>/` に置き、そのキャラ ID を `public/data/audioMix.json` の `maleVoices` に書く（声の間の下げ方が「男性の発話」になり、設定画面に「男性の声」の音量のバーが出る・`game/AGENTS.md`「音量配分」）。

### 音の大きさ（BGM・効果音のループ・喘ぎのループ・★v5.0）
エンジンは「声（セリフ）＝1.0」に対する比率でほかの音を鳴らす（音量配分＝`game/AGENTS.md`「音量配分」）。比率は**ファイルの音の大きさ（LUFS）をそろえてから**掛ける＝どの効果音・喘ぎ・曲でも同じ数字が同じ意味になる。そのため音の大きさを**ファイル名に書く**。
- **効果音のループ（環境音 `bgs`）・喘ぎのループ（`aegi`）**＝測った音の大きさを名前の最後に書く：`<名前>_-26LUFS.mp3`（整数でよい・マイナスを付ける）。
- **BGM**＝**−20 LUFS にそろえて** `bgm_<key>_-20LUFS.mp3`。ME（短い曲）も BGM と同じ計算で鳴る＝同じように書くとそろう。
- **名前に無い時**＝`public/data/audioMix.json` の `lufs` の表（**`npm run audio:measure` が測って書く**・素材の名前は変えない）→ それも無ければ −20 LUFS として鳴る（今の作品もそのまま鳴る）。表にも無いまま実際の大きさが違うと、そのぶん大きく・小さく鳴る（例：市販の曲や生成した曲はたいてい −14〜−11 LUFS＝6〜9dB 大きめ）＝**音を入れたら `npm run audio:measure`**。
- **単発の SE は名前に書かなくてよい**（声の間も下げない・そろえない＝SE 音量のバーのまま鳴る）。
- **小さすぎる素材**（比率どおりに鳴らすのに音量が 1 を超える物）は 1 に丸めて鳴る＝`npm run audio:measure` の④と、開発中のコンソールの `[音量配分] … 小さすぎて` が「何 dB 大きくする」を出す。素材を大きくして測り直す。
- 測り方（ffmpeg）：`npm run audio:measure` がまとめて測る。1 本だけ見るなら `ffmpeg -hide_banner -nostats -i <ファイル> -af ebur128 -f null -` の最後の `I:` の値。
- BGM を −20 にそろえる：`ffmpeg -i <元の曲> -af loudnorm=I=-20:TP=-1.5:LRA=11 -ar 44100 -b:a 192k bgm_<key>_-20LUFS.mp3` → 測り直して名前の値と合っているか確かめる（±1 でよい）。
- 名前を変えたら、data/*.json・マップの参照も同じ名前にする（大文字小文字まで）。

### 声の大きさ（ノウハウ・★v5.0）
- **声は 1 本ずつ大きさをそろえない**。全部に一律の上げ幅（例 +10dB＝作品で 1 回決める）を掛けて、リミッターだけ通す（1 本ずつそろえると、ささやきと叫びの差が消える）。例：`ffmpeg -i <声> -af "volume=10dB,alimiter=limit=0.95" <出力>`。
- **物差し（`voiceRefLufs`）＝作品の声の大きさ**。声を入れたら `npm run audio:measure` が声（`voice/<キャラID>/`・`voice/aegi/` は除く）の大きさの中央値を測って `public/data/audioMix.json` に書く（比率はそのまま使える）。声がまだ無い作品は −20。
- **落とし穴：録音の大きさが外れた 1 本**が混ざると「声が出ていない」と指摘される（実作で、ふつう −27dB のところ −46dB の 1 本があった）。`npm run audio:measure` の②が、中央値から ±8 LU（`-- --outlier 6` などで変える）以上外れた声と無音の声を一覧にする＝一律の上げ幅の決まりの例外として、その 1 本だけ直す。1 本の平均の大きさを見るなら `ffmpeg -hide_banner -nostats -i <声> -af volumedetect -f null -` の `mean_volume`。

## 守ること
- **見本の素材は練習と見本のための物**：販売作品では作品の素材に替える。見本の中だけで使う素材（`tools/vessel/never_ship.json`）は `take:sample` が仮の絵に替えて写し、作品に入っていれば `release:check`・`package`・`patch` が止める。
- **名前は大文字小文字まで、参照（data/*.json）と実ファイルを完全に一致させる**（exe の中では区別される）。
- **同じ名前で置けば差し替わる**：data 側のパスに合わせて同名で置けば即反映。
- **候補・生成途中・大きい中間素材は assets に置かない**＝作品の作業フォルダ（`games/<作品>/作業/CG/<バッチ名>/`・動画は `作業/動画/<バッチ名>/`・立ち絵は `作業/立ち絵/<バッチ名>/`）へ。消さずに残す。
- **仮の素材（プレースホルダ）**：素材が未完成でも、`game` フォルダで `npm run placeholders`（＝`node ../../../tools/placeholder-gen.mjs --game .`）を流すと、素材マニフェスト（`ClaudeCode/企画/oneshot/素材マニフェスト.json`）から足りない物を規格の大きさで作る＝ゲームは最初から最後まで遊べる（CG 1152×864・立ち絵 864×1152・背景 1920×1080・スプライト 144×256・表情レイヤーは透明・ボイスは無音・動画は ffmpeg があれば 1 秒の黒。`pipeline.config.mjs` の `imageEngine: 'novelai'` なら CG 1024×768・立ち絵 768×1024）。既にある実ファイルには触らない。
  - **★骨格実装（v5.0・CLAUDE.md §0.7④）＝シナリオ・データが指しているのに無い素材を全部**作るなら `npm run placeholders:missing`（先に `-- --dry-run` で作る物の一覧・マニフェストは要らない）。シナリオにはこの表の決まりの名前で絵・動画・声・BGM・効果音のパスを書いてから流す。見る所＝本編のシナリオ・おさわり・`public/data` の JSON（回想・マップ・データベース・トップ）・作品のコードの `"assets/…"`（見本だけの物とエンジンのコードは数えない）。大きさは上と同じ・トップのキービジュアル 1120×840・過去作品のカード 560×420・画面の部品 256×256。音は無音（mp3・wav は ffmpeg なし・ogg は ffmpeg があれば）＝声 0.4 秒・効果音 0.3 秒・BGM／環境音／喘ぎのループ 2 秒（名前の `_-NNLUFS` もそのまま）。動く立ち絵の動画は作らない（無ければ静止画で出る）。今ある仮の素材と種類ごとの差し替えの道具＝`npm run placeholders -- --list`（CG・ノベル動画＝`deliver.py`・声＝`npm run voice:wire`・BGM・効果音＝⑧音声で同じ名前に置く）
  - 立ち絵の不足だけ作るなら `npm run portraits` のあと `npm run placeholders -- --manifest ../ClaudeCode/企画/台帳_立ち絵_不足.json`。
  - 仮の素材には印（`YOFU_PLACEHOLDER`＝PNG の tEXt・JPEG の COM・MP4／WebM の comment・MP3 の ID3 COMM・WAV の ICMT・OGG の comment）が入り、立ち絵の台帳・`npm run ledger`（数えるだけ）と `npm run release:check`（製品にする前の検査＝仮の素材が残っていたら止める）が見つける。声の道具は仮の声を「まだ録っていない行」として扱い、`npm run audio:measure` は仮の音を測らない。
  - 実の素材ができたら**同じ名前で上書きするだけ**で差し替わる。仮の絵の上に描いて保存すると印が残ることがある＝描き直す時は新しく書き出す。
- 素材の台帳は手書きしない（画像＝`npm run ledger`／立ち絵＝`npm run portraits`／動画＝`台帳_動画.json`＝`event-cg-pipeline` の納品が書く）。
