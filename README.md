# 後期第Ⅱ中間考査 提出物・時間割ノート（サイト）

ポルンガさん用の提出物チェックリスト＋考査時間割＋Classroom配布資料の1枚ページです。
Geminiで作ったHTML（`attachments/2026-11-29/…提出物_時間割ノート…html`）のデザイン・構成をベースに、これまでの全データ（提出物23件・時間割5日15コマ・資料12枚・参考情報）を組み込んで実装し直したものです。

## ファイル
- `index.html` … 本体。CSS・JS・データをすべてインラインで持つ単一ファイル（**外部CDNなし**・オフラインで動く）
- `sheets/` … Classroomに添付されていた範囲表PDFを1ページずつWebP画像にしたもの（幅1240px・合計約1MB）
- `README.md` … このファイル
- `tools/test_site.py` … ローカル配信＋390×844 Chromium で全機能を検証し、スクリーンショットを撮り直すスクリプト
- `tools/make_sheets.py` … `downloads/` のPDFから `sheets/*.webp` を作り直す（PyMuPDF＋Pillow）
- スクリーンショット（下記）

## デザイン（Gemini版の「紙の手帳」）
添付HTMLの雰囲気をそのまま活かしています。
- **配色**：紙の背景 `#F6F5F0`、カード `#FFFFFF`、罫線 `#E4E0D6`、本文 `#1C1B18`、補助 `#6A675F`。夜は `#141412` / `#1C1C19` / `#2E2D28` / `#EFECE6`。差し色は紺 `#223A59`（夜 `#8BB1E3`）・朱 `#C0422D`（`#EE8675`）・苔 `#2D6B4F`（`#63C196`）・黄土 `#A3681C`（`#E1A85C`）。
- **外部CDNの扱い**：添付HTMLは Tailwind CDN（実行時にCSSを生成）と Google Fonts を読んでいました。オフラインや電波の弱い場所では Tailwind が動かず**画面が丸ごと無装飾になる**ため、使っている見た目をすべて静的CSSとして書き出し、CDN依存をゼロにしました（外部リクエスト0）。フォントは端末の Hiragino Sans 系にフォールバックします。
- **上部バー**：sticky。`2年 後期第Ⅱ中間考査 / 12.3 — 12.9` の小さな行、17pxのタイトル、右に「完了 0/21」と黒い「＋ 追加」ボタン、すぐ下に2.5pxの進捗レール。
- **次の締切ストリップ**：いちばん近い時刻締切までの残り時間（18時間未満は朱色）と、右に「考査初日まで あと4日」。タップでその項目へジャンプ（枠が一瞬光る）。
- **絞り込み**：横スクロールのチップ（すべて・未完了・作業中／資料・ロイロ・紙・ノート・Forms他）。「すべて／未完了／作業中」に件数。検索欄と「簡潔表示」トグルも添付HTMLから。
- **行**：20px角丸のチェック（未＝細い枠、作業中＝黄土の点、提出済み＝苔色の塗り＋白チェック）。上段に「教科 · 提出方法 · 資料枚数」と右に時刻（締切間近・8:30・要確認・解散後すぐは朱色）、タイトル14.5px、その下に内容の箇条書き・朱色の注意・リンク・自分用メモ。提出済みは取り消し線＋薄い背景。
- **詳細シート**：下から出るシート。進み具合（未着手／作業中／提出済み）、内容・範囲、注意、外部リンク、**Classroomの資料（webp画像）**、自分用メモ、追加した項目は削除。資料画像はタップで全画面ライトボックス（「拡大」で250%表示）。
- **時間割タブ**：5日ぶんのカード。各コマに時限・開始時刻・科目・範囲メモ・教室。右の印で勉強の進み具合（未 → 復習中 → OK）を記録。コマをタップすると範囲表が開きます。カード下に「この日の提出物（タップでチェック）」、末尾に考査日の時程。
- **参考・設定タブ**：配布資料12枚（サムネイル付き・タップで拡大）、小テスト、週末課題、締切が過ぎたもの、テーマ（自動／紙／夜）、未完了リストの文章コピー、データの引き継ぎ・復元、初期化。
- **下部ナビ**：3つのタブ（提出物／時間割／参考・設定）。`env(safe-area-inset-bottom)` 対応。

## 中身のデータ（index.html の JS 冒頭）
- `SHEETS` … 配布資料12枚（`file`＝画像、`src`＝元のPDF名、`title`/`sub`＝表示名）
- `ITEMS` … 提出物23件（うち任意・参考2件）。`sheets` で資料を紐づけ
- `SCHEDULE` … 考査時間割5日×3コマ。各コマの `sheet` から範囲表を開ける
- `DAYS` … タイムラインの日付見出しと注記（11/30〜12/20）

### 保存（この端末のブラウザのみ）
- チェック・メモ・進捗・追加した項目 … `localStorage` の **`exam-checklist-2026-2b-v1`**（従来と同じキー）
  - 旧版の `{done:{id:true}}` 形式も読み込み時に自動で引き継ぎます。保存時は `status` / `memos` / `study` / `custom` に加えて互換用の `done` も書きます。
- テーマ … `exam-theme-2026-2b`
- 通信は行いません（オフラインで動作）。氏名・出席番号・メールアドレスなどの個人情報は載せていません。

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
| jikoku.webp | 後期第Ⅱ中間考査　時間割.pdf | 時間割タブの「教室掲示の時間割」・時程カード |
| kobun-weekend.webp | 古典探究課題について　自走.pdf | 参考タブの週末課題 |
| kobun-test.webp | 古典探究中テストについて　訂.pdf | 参考タブの文法・句形テスト |
| koukyou-old.webp | (生徒用)2026年後期第２中間までの提出物と見通し.pdf | 参考タブのみ（11/5版・p123を含む旧版） |

履修外（日本史探究・世界史探究・生物基礎・地学基礎・文系物理基礎・フードデザイン）のPDFは入れていません。

## 検証（390×844 / Chromium、2026-11-29）
`tools/test_site.py` で確認した結果：
- タイムライン23項目・9日ぶん。絞り込み：すべて23／未完了21／資料19／ロイロ9／紙9／その他5
- チェックは `exam-checklist-2026-2b-v1` に保存され、再読込後も保持（1/21表示・進捗レール4.8%）。旧 `{done}` 形式からの引き継ぎも確認
- 詳細シート：23項目すべてを開き、資料を持つ19項目・画像19枚がすべて `complete && naturalWidth > 0`（不正0）。ライトボックスと250%拡大も動作
- 時間割：5日・15コマ（うち待機2・講演1は進捗ボタンなし＝12個）、その日の提出物9件、時程6行。勉強の進み具合は再読込後も保持。コマから範囲表が開く
- 参考：配布資料12枚のサムネイル全読み込み、ライトボックス、テーマ切替（夜 `#141412`）が動作。追加→削除も確認
- コンソールエラー0・JS例外0・リクエスト失敗0・**外部リクエスト0**。横スクロールなし（ライト／夜とも）
- 指定値：紙 `#F6F5F0`／カード白／角丸12px／チェック20px角丸6px／タイトル17px・700

## スクリーンショット
- `preview-mobile.png` / `preview-mobile-dark.png` … iPhone幅390×844のトップ（紙／夜）
- `shot-timeline-top.png` / `shot-timeline-full.png` … タイムライン上部・全体
- `shot-compact.png` … 簡潔表示
- `shot-day1204.png` / `shot-day1208.png` / `shot-memo-row.png` … 各日の提出物・メモ付きの行
- `shot-detail-sheet.png` / `shot-detail-sheet2.png` … 行タップの詳細シート（資料画像）
- `shot-detail-memo.png` … メモ入力中の詳細シート
- `shot-lightbox.png` / `shot-lightbox-zoom.png` … 資料の拡大表示（100%／250%）
- `shot-schedule.png` / `shot-schedule-bottom.png` / `shot-schedule-slot.png` … 時間割タブ・末尾の時程・コマ周辺
- `shot-slot-sheet.png` … コマから開いた範囲表
- `shot-more.png` / `shot-more-full.png` … 参考・設定タブ
- `shot-dark-more.png` / `shot-dark-detail.png` … 夜テーマ
- `shot-add.png` / `shot-backup.png` / `shot-reset.png` … 追加・引き継ぎ・初期化のシート
- `shot-desktop.png` / `shot-desktop-detail.png` … PC幅（1280×900）の表示

## 検証と撮り直し
```
cd study/exam-checklist
LD_LIBRARY_PATH=/workspace/scratch/chlibs/usr/lib/x86_64-linux-gnu TMPDIR=/workspace/scratch \
  FONTCONFIG_FILE=tools/fonts.conf python3 tools/test_site.py
```
（`FONTCONFIG_FILE` は撮影用。欧文がセリフに落ちるのを防ぐだけで、ページ自体は端末のフォントで表示されます）

## 公開
GitHub Pages：https://porunnga1234.github.io/exam-checklist/
`build/exam-checklist-deploy/` が push 用のコピー（`index.html` と `sheets/` を同じ構成で置く）。

## 更新のしかた
- データの追記・修正は `index.html` 冒頭の `SHEETS` / `ITEMS` / `SCHEDULE` / `DAYS` だけ触れば済みます
- 反映：`study/exam-checklist/` の `index.html`・`README.md`・`*.png`・`sheets/` を `build/exam-checklist-deploy/` にコピーして commit → push
