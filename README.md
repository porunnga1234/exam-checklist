# 後期第Ⅱ中間考査 提出物タイムライン（サイト）

ポルンガさん用の提出物チェックリスト＋考査時間割＋Classroom配布資料の1枚ページです。

## ファイル
- `index.html` … 本体。CSS・JSをインラインで持つ単一ファイル（外部CDNなし・オフラインで動く）
- `sheets/` … Classroomに添付されていた範囲表PDFを1ページずつWebP画像にしたもの（幅1240px・合計約1MB）
- `preview-mobile.png` … iPhone幅 390×844 のプレビュー（トップ画面・ライト）
- `shot-scrolled.png` … スクロールして上部の固定バー（コンパクトタイトル）が出た状態
- `shot-timeline-full.png` / `shot-timeline-top.png` … タイムライン全体・上部
- `shot-day1204.png` / `shot-day1208.png` … 12/4・12/8の提出物の行
- `shot-detail-sheet.png` / `shot-detail-sheet2.png` … 行をタップして開く詳細シート（資料画像の表示）
- `shot-lightbox.png` … 資料の拡大表示（ライトボックス）
- `shot-schedule.png` / `shot-slot-sheet.png` … 考査時間割タブ・科目から開いた範囲表
- `shot-more.png` / `shot-more-full.png` … 参考タブ（配布資料一覧・小テスト・締切済み・リセット）
- `shot-dark.png` / `shot-dark-detail.png` … ダークモード
- `tools/test_site.py` … ローカル配信＋390×844 Chromium で全機能を検証し、上の画像を撮り直すスクリプト

## 中身のデータ
`index.html` の JS 冒頭にまとまっています。追記・修正はここだけ触れば済みます。
- `SHEETS` … 配布資料（`file`＝画像、`src`＝元のPDF名、`title`/`sub`＝表示名）
- `ITEMS` … 提出物。`g`＝科目カラー（eng/math/sci/jp/soc/pe/otr）、`sheets`＝紐づける資料
- `SCHEDULE` … 考査時間割。各コマの `sheet` から範囲表を開ける
- `DAYS` … タイムラインの日付見出しと注記

科目カラー：英語=青、数学=紫、理科=緑、国語=臙脂、地歴公民=琥珀、保体=薔薇、その他=灰青。
ライト／ダークは `prefers-color-scheme` で切り替わります。

## デザイン（iOS 標準 / Human Interface Guidelines）
Apple 純正アプリ（リマインダー・カレンダー・設定）に寄せた、装飾を削った HIG 準拠の UI です。グラデーション背景・光るガラス・進捗リング・カラフルな左ボーダー・大きな青いボタンは使っていません。
- **カラー**：iOS のシステムカラーをそのまま。ライト `--bg:#F2F2F7`（systemGroupedBackground）/ グループ `#FFFFFF` / セパレータ `rgba(60,60,67,.18)` の 0.5px / アクセント `#007AFF`。ダークは `#000000` / `#1C1C1E` / `rgba(84,84,88,.65)` / `#0A84FF`。影・グラデーションは 0。
- **ナビゲーションバー**：上に 44px の半透明バー（`backdrop-filter: saturate(180%) blur(20px)`）。スクロールするとコンパクトタイトルと「0/21」が現れ、0.5px の下線が付きます。その下が Large Title（34px Bold）＋「12/3 – 12/9 · あと4日」。
- **リスト**：日付ごとの 13px グレーのセクションヘッダ＋1つの白い角丸グループ（`border-radius:12px`）。行はリマインダー風で、左に 22px の丸チェック（未完了は細いリング、完了で `#007AFF` 塗り＋白チェック）、中央にタイトル 17px・サブ 13px（`8:30 · 英語 · ロイロ`）・注意はオレンジの 13px テキスト（箱なし）、右に資料アイコンと枚数＋シェブロン。行のどこをタップしても詳細シートが開きます（チェックだけは独立）。
- **絞り込み**：UISegmentedControl（角丸 9px・`rgba(118,118,128,.12)` のトラックに白いサム）。すべて／未完了／資料／ロイロ／紙／その他。
- **タブバー**：画面下端に密着する UITabBar（幅 100%・上辺 0.5px・半透明・アクティブは `#007AFF` のアイコンと 10px ラベル・`env(safe-area-inset-bottom)` 対応）。
- **詳細シート**：`#F2F2F7` 背景の標準モーダルシート。グラブバー＋タイトル＋右上「完了」、中はインセットグループドリストで「詳細・注意点」と「Classroomの資料」。資料画像はタップでライトボックス拡大。
- **動き**：シートは `cubic-bezier(.32,.72,0,1)` の 0.34s で下から。`prefers-reduced-motion` で停止。

## 検証と撮り直し
```
LD_LIBRARY_PATH=/workspace/scratch/chlibs/usr/lib/x86_64-linux-gnu TMPDIR=/workspace/scratch \
  FONTCONFIG_FILE=tools/fonts.conf python3 tools/test_site.py
```
チェック保存（localStorage `exam-checklist-2026-2b-v1` に保存→再読込後も保持）、絞り込み件数、行タップの詳細シート、提出物19件ぶんの資料画像の読み込み、時間割タブ、参考タブ、ライト／ダークの横スクロールなし、コンソールエラー0・外部リクエスト0 を確認し、上の png を撮り直します（`external_requests` が空であることも検査）。

## 資料（sheets/）の対応
| 画像 | 元のPDF | 紐づけた提出物・時間割 |
|---|---|---|
| kokugo.webp | 10.後期第Ⅱ中間考査（国語）.pdf | 古典探究（12/7 1限）・文学国語（12/9 1限） |
| suugaku.webp | 20.後期第Ⅱ中間考査（数学）.pdf | 数学B完成ノート、数学C（12/3）・数学Ⅱ（12/7）・数学B（12/9） |
| eigo.webp | 30.後期第Ⅱ中間考査（英語）.pdf | 長文精構Part1-8、学習ノート各回、Cutting Edge、英語提出物一式、論表Ⅱロイロ7件・WORKBOOK |
| kagaku.webp | 40.後期第Ⅱ中間考査(理系　化学前半).pdf | 問題集ノート、化学補習、化学前半（12/8） |
| butsuri.webp | 41.後期第Ⅱ中間考査(理系　物理基礎).pdf | 物理基礎のファイル提出、物理基礎（12/3） |
| chiri.webp | 52.後期第Ⅱ中間考査(地理総合).pdf | ウィニングコンパス、振り返りフォーム、地理総合（12/7） |
| koukyou.webp | 53.後期第Ⅱ中間考査（公共）.pdf | 授業ノート・後期課題④、公共（12/4） |
| hoken.webp | 60.後期第Ⅱ中間考査（保健）訂正版.pdf | 保健の提出物、2保健（12/4） |
| jikoku.webp | 後期第Ⅱ中間考査　時間割.pdf | 時間割タブの「教室掲示の時間割を見る」 |
| kobun-weekend.webp | 古典探究課題について　自走.pdf | 参考タブの週末課題 |
| kobun-test.webp | 古典探究中テストについて　訂.pdf | 参考タブの文法・句形テスト |
| koukyou-old.webp | (生徒用)2026年後期第２中間までの提出物と見通し.pdf | 参考タブのみ（11/5版・p123を含む旧版） |

履修外（日本史探究・世界史探究・生物基礎・地学基礎・文系物理基礎・フードデザイン）のPDFは入れていません。
氏名・出席番号・生徒番号・メールアドレスなどの個人情報は、PDF本文にも画像にもありません（テキスト抽出と全ページ目視で確認）。

## 確認した事実（2026-11-29 16:30、範囲表PDFは11/25配信）
- ロイロの募集中提出箱：英ComⅡ⑦ 6件（11/30 11:39〜、12/1 11:41）、48回生英語2年 3件（うちPart1-8＝11/30 8:30）、科学•技術（数物化）② 研究要旨PDF（11/30 17:36）、論表Ⅱ② 7件（すべて12/8 8:30）
- いずれも本人は**未提出**（クラス全体も未提出の状態）
- 2体育③男子バドミントンの「自己評価シート」提出箱は**締切が11/13(金)**で閉じている（Classroomの案内は11/30）。提出口の確認が必要
- Classroom：11/28以降の新規投稿は0件。最新は11/27（年次の投票再掲、公共⑦のp123訂正、化学前③の補習案内）
- 地理の振り返りフォームは範囲表にも「12月20日(日)23時59分まで」と記載あり

## 動作確認（390×844 / Chromium、2026-11-29 再検証）
- タイムライン23項目（うち情報3）＋「次の締切」1行、日付見出し9つ。絞り込み：すべて23／未完了21／資料あり19／ロイロ9／紙9／その他5
- チェックは `localStorage` の `exam-checklist-2026-2b-v1` に保存され、再読み込み後も保持（1/21表示、チェックは `#007AFF` 塗り＋白チェック）
- 行をタップで詳細シート：「詳細・注意点」＋「Classroomの資料」。19件ぶんの資料画像がすべて `complete && naturalWidth > 0`（不正0）、ライトボックスも開く
- 時間割タブ：5日・15コマ（タップで開くコマ12）・時程6行。参考タブ：資料12件＋セクション5つ、サムネイル全読み込み
- コンソールエラー0・JS例外0・リクエスト失敗0・外部リクエスト0、横スクロールなし（ライト／ダーク両方）
- 装飾の残り：グラデーション0・影0・`.ambient`／`.ring`／`.card` 0。上部バーは `sticky` で、スクロール時にコンパクトタイトルと 0.5px 下線が出る
- 指定値：Large Title 34px/700、グループ角丸12px、行の 0.5px ヘアライン `rgba(60,60,67,.18)`、チェック22px円、セグメント角丸9px（トラック `rgba(118,118,128,.12)`）、タブバーは幅390pxで下端固定

## 公開
GitHub Pages：https://porunnga1234.github.io/exam-checklist/
`build/exam-checklist-deploy/` が push 用のコピー（`index.html` と `sheets/` を同じ構成で置く）。

## 更新のしかた
- `tools/make_sheets.py` … `downloads/` のPDFから `sheets/*.webp` を作り直す（PyMuPDF＋Pillow。A4→幅1240px・WebP品質82）
- `tools/test_site.py` … フォルダをローカル配信して 390×844 で検証・スクリーンショット撮影（PlaywrightのChromium。`LD_LIBRARY_PATH` にChromium用ライブラリ、`TMPDIR` に十分な空きのある場所を指定して実行。この環境は fontconfig の既定設定が無く欧文がセリフに落ちるので、`FONTCONFIG_FILE=tools/fonts.conf` を付けると撮影が端末の見た目に近づく（tools/fonts.conf は撮影用の fontconfig。欧文がセリフに落ちるのを防ぐだけで、ページ自体は端末の SF Pro / Hiragino で表示される））
- 反映：`study/exam-checklist/` の `index.html`・`README.md`・`*.png`・`sheets/` を `build/exam-checklist-deploy/` にコピーして commit → push
