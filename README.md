# 後期第Ⅱ中間考査 提出物タイムライン（サイト）

ポルンガさん用の提出物チェックリスト＋考査時間割＋Classroom配布資料の1枚ページです。

## ファイル
- `index.html` … 本体。CSS・JSをインラインで持つ単一ファイル（外部CDNなし・オフラインで動く）
- `sheets/` … Classroomに添付されていた範囲表PDFを1ページずつWebP画像にしたもの（幅1240px・合計約1MB）
- `preview-mobile.png` … iPhone幅 390×844 のプレビュー（トップ画面）
- `shot-timeline-full.png` / `shot-timeline-top.png` … タイムライン全体・上部
- `shot-day1204.png` / `shot-day1208.png` … 12/4・12/8の提出物カード
- `shot-detail-sheet.png` / `shot-detail-sheet2.png` … 「範囲・資料を見る」の詳細シート（資料画像の表示）
- `shot-lightbox.png` … 資料の拡大表示（ライトボックス）
- `shot-schedule.png` / `shot-slot-sheet.png` … 考査時間割タブ・科目から開いた範囲表
- `shot-more.png` / `shot-more-full.png` … 参考タブ（配布資料一覧・小テスト・締切済み・リセット）
- `shot-dark.png` / `shot-dark-detail.png` … ダークモード

## 中身のデータ
`index.html` の JS 冒頭にまとまっています。追記・修正はここだけ触れば済みます。
- `SHEETS` … 配布資料（`file`＝画像、`src`＝元のPDF名、`title`/`sub`＝表示名）
- `ITEMS` … 提出物。`g`＝科目カラー（eng/math/sci/jp/soc/pe/otr）、`sheets`＝紐づける資料
- `SCHEDULE` … 考査時間割。各コマの `sheet` から範囲表を開ける
- `DAYS` … タイムラインの日付見出しと注記

科目カラー：英語=青、数学=紫、理科=緑、国語=臙脂、地歴公民=琥珀、保体=薔薇、その他=灰青。
ライト／ダークは `prefers-color-scheme` で切り替わります。

## デザイン（iOS Liquid Glass / iOS 26 風）
Apple HIG の Liquid Glass を3層で構成しています。
- 背景レイヤー：`.ambient` に固定のアンビエントグラデーション（ライト＝淡いスカイブルー→ラベンダー→ミント、ダーク＝ミッドナイトブルー→インディゴ）。3つの光の玉がゆっくり漂います（`prefers-reduced-motion` で停止）。
- 機能レイヤー：画面下のタブバーは左右に余白のあるフローティング・ピル型ガラスドック（`env(safe-area-inset-bottom)` 対応、選択ピルは `.tab-glider` がスプリングで移動）。詳細シートは半透明ガラス＋背景ブラー＋グラブバー、ライトボックスは暗いガラス。フィルタピル・ボタンもガラス。
- コンテンツレイヤー：カードは半透明フロスト（`backdrop-filter: blur(18px) saturate(180%)`）＋白のヘアライン縁＋上辺のスペキュラハイライトで、可読性優先。
- 動き：`cubic-bezier(.22,1,.36,1)` のスプリング、タップ時 `scale(.985〜.94)` の沈み込み。`viewport-fit=cover` / `apple-mobile-web-app-status-bar-style=black-translucent` 設定済み。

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

## 動作確認（390×844 / Chromium）
- タイムライン23枚・日付見出し9つ、絞り込み（すべて23／未完了21／資料あり19／ロイロ9／紙9／その他5）
- チェックのlocalStorage保存と再読み込み後の復元（1/21表示）
- 詳細シート：範囲の箇条書き・注意・資料画像。全19件の資料画像が `complete && naturalWidth > 0`
- 時間割タブ：5日・15コマ・科目からの範囲表ボタン12個。参考タブ：資料12件＋パネル5つ、サムネイル全読み込み
- コンソールエラー0・JS例外0・リクエスト失敗0・外部リクエスト0、横スクロールなし（ライト／ダーク両方）
- ガラス表現：`.card` blur(18px)／`.chip` blur(20px)／`.tabbar` blur(30px)／`.sheet` blur(36px)／`.topbar` blur(26px)、スプリング `cubic-bezier(.22,1,.36,1)`、タブの選択ピルが1/3幅ぶん移動（0→107px）

## 公開
GitHub Pages：https://porunnga1234.github.io/exam-checklist/
`build/exam-checklist-deploy/` が push 用のコピー（`index.html` と `sheets/` を同じ構成で置く）。

## 更新のしかた
- `tools/make_sheets.py` … `downloads/` のPDFから `sheets/*.webp` を作り直す（PyMuPDF＋Pillow。A4→幅1240px・WebP品質82）
- `tools/test_site.py` … フォルダをローカル配信して 390×844 で検証・スクリーンショット撮影（PlaywrightのChromium。`LD_LIBRARY_PATH` にChromium用ライブラリ、`TMPDIR` に十分な空きのある場所を指定して実行）
- 反映：`study/exam-checklist/` の `index.html`・`README.md`・`*.png`・`sheets/` を `build/exam-checklist-deploy/` にコピーして commit → push
