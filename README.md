# 予算と決算 町の財政（日野町データポータル・非公式）

https://kken78.github.io/hino-zaisei/

滋賀県日野町の令和3〜8年度の「当初予算の概要」の附表「令和○年度に取り組む主な事業」に載った事業（6年分で1,031件）を、年度ごとに柱・款・担当課ごとの件数と予算額、事業の一覧で見るページです。柱ごとの事業費の6年分の推移と、同じ事業の年度をまたいだ予算額の推移も示します。附表に載った事業だけを集計したもので、町の予算の全体ではありません。参考として、各年度の当初予算の総額と会計ごとの額（「当初予算の概要」の「予算の規模」の表）を付記しています。

あわせて、令和3〜8年度の補正予算の回ごとの額と、令和3〜7年度の決算の額（「補正予算と決算」の画面。令和8年度は取り込んだ回まで）と、平成27〜令和6年度の財政指標（財政状況資料集の総括表）を載せています。「決算と監査」の画面には、令和3〜7年度の年度ごとに、一般会計の決算の内訳（令和3〜6年度の決算の概要）、健全化判断比率と資金不足比率（令和3〜6年度の財政状況資料集）、監査委員の監査等の結果（令和3〜7年度）を載せています。どちらも hino-town-docs の構造化の層（DOCS_SCHEMA.md §13）で、検収の済んだ行だけを使います。

出典：日野町の各年度の「予算」のページ（例 [令和8年度予算](https://www.town.shiga-hino.lg.jp/0000008534.html)）の「当初予算の概要」の附表（PDF）。年度の中の動きは、令和3〜8年度の各回の「補正予算の概要」（PDF）と、令和3〜7年度の「決算審査意見書」（PDF）。財政指標の推移は、各年度の「財政状況資料集」（Excel）。決算と監査は、令和3〜6年度の「決算の概要」（PDF）、財政状況資料集、令和3〜7年度の「監査等の結果」（PDF）。年度ごとの URL は `data.js` と画面の「データについて」にあります。

## ファイル

| ファイル | 中身 |
|---|---|
| `index.html` | 画面。`data.js` を読むだけで、外部の CSS・JavaScript・フォントは読み込まない |
| `DESIGN.md` | 画面の設計の決定（ADR） |
| `inputs.lock.json` | 材料のファイルごとの、リポジトリ・コミット・パス・sha256（`inputs`。3リポジトリ・132ファイル）と、このリポジトリに置いた写しの sha256 と写しのもと（`copies`。`data/links/fuhyo-years.tsv` の1ファイル） |
| `data/totals-r3.json` 〜 `data/totals-r8.json` | 各年度の当初予算の会計ごとの予算規模（千円）。各年度の「当初予算の概要」の「予算の規模」の表から転記した正本で、出典の URL・バイト数・sha256・ページ・取得日と、hino-town-docs の台帳の id（`docs_id`）も持つ |
| `data.js` | 材料から作る画面用のファイル。直接編集しない |
| `tools/build_data.py` | 材料を検算して `data.js` を作る（標準ライブラリのみ） |
| `og.png`・`assets/og.svg` | OGP 画像（1200×630）と、その編集元 |
| `updates.tsv` | ポータルのトップの「更新情報」に出す行（hino-portal DESIGN.md 2.6） |
| `data/links/fuhyo-years.tsv` | 附表の事業の年度をまたぐ対応の台帳（818行）。hino-ronten の同じ名前の表の写しで、`tools/build_data.py` が読む（下の「hino-ronten から写した対応の表」。DESIGN.md ADR-10） |
| `data/links/gian-yosan.tsv`・`hosei-fuhyo.tsv` | 予算の議案と補正予算の回の対応（115行）と、補正予算の主な内容と附表の事業の対応（201行）。hino-ronten の同じ名前の表の写しで、画面には使っていない（同上） |
| `data/links/kessan-nagare.tsv`・`iken-yaritori.tsv`・`inputs.json` | 決算審査の議会での流れと、決算審査の意見書を踏まえた質疑のやりとりのつなぎの表（候補。DESIGN.md ADR-9）と、読んだ材料の版。画面にはまだ使っていない |
| `tools/build_links.py`・`tools/test_build_links.py` | つなぎの表の候補を作り、確かめる道具と、その検査（下の「決算審査の流れと意見書を踏まえた質疑のやりとり（候補）」） |
| `tools/watch.py`・`data/watch.tsv` | 町の予算のページの巡回（下の「町のページの巡回」）と、使っている原典12件（各年度の当初予算の概要・附表）の URL・bytes・sha256 |

附表の材料は、年度をまたぐ対応の台帳（`data/links/fuhyo-years.tsv`）のほかはこのリポジトリに置かず、次の3つのリポジトリから読みます。

| リポジトリ | ファイル | 中身 |
|---|---|---|
| [shiga-hino-plans](https://github.com/kken78/shiga-hino-plans) | `data/fuhyo/fuhyo-r3.json` 〜 `fuhyo-r8.json` | 附表の事業（書式は PLAN_SCHEMA.md §9） |
| | `data/audit_log/fuhyo-r3.tsv` 〜 `fuhyo-r8.tsv` | 附表を原典の PDF と照らした検収の台帳 |
| | `data/source_issues/fuhyo-r3.tsv` 〜 `fuhyo-r8.tsv` | 段3（文章の点検）の指摘と、その判断 |
| | `data/sources_index.tsv` | 原典の台帳（fuhyo-r3〜r8 の行の PDF の URL を使う） |
| | `data/plans/jisshi.json` | 第6次日野町総合計画 実施計画（事業名を引く） |
| [hino-ronten](https://github.com/kken78/hino-ronten) | `links/fuhyo.tsv` | 令和8年度の附表の事業と実施計画の事業の対応の台帳（書式は LINK_SCHEMA.md） |
| [hino-town-docs](https://github.com/kken78/hino-town-docs) | `data/sources.tsv` | 町の公開資料の台帳（`yosan-r3-gaiyou` 〜 `yosan-r8-gaiyou` の行で、当初予算の概要の URL・バイト数・sha256 を確かめる。補正予算の概要・決算審査意見書・財政状況資料集の題と URL を引く） |
| | `data/struct/hosei-kai.tsv`・`hosei-shiryo.tsv` | 補正予算の回（年度・会計・号、前の回）と、回と資料のページの対応（書式は DOCS_SCHEMA.md §13.6） |
| | `data/struct/hosei-kan.tsv` | 補正予算の款の表の行（歳入合計の行を使い、款の和などの検算に全部の行を使う） |
| | `data/struct/hosei-kaikei.tsv` | 補正予算の特別会計の表・企業会計の表の会計ごとの額 |
| | `data/struct/hosei-maru.tsv` | 補正予算の主な内容の行（特別会計の金額が「－千円」の、繰越明許費だけを定める回を確かめる） |
| | `data/struct/kessan-kai.tsv`・`kessan-gaku.tsv` | 決算の回と額（§13.7。令和3〜7年度の決算審査意見書の円の額を使う） |
| | `data/struct/zaisei-shihyo.tsv`・`zaisei-ichi.tsv` | 財政指標の値（平成27〜令和6年度）と、値の原典の中の位置（§13.8） |
| | `data/struct/audit/hosei-r3.tsv` 〜 `hosei-r8.tsv`・`kessan.tsv`・`zaisei.tsv` | 構造化の層の検収の台帳（§13.10）。使う行がすべて検収済みであることを確かめる |
| | `data/struct/kessan-uchiwake.tsv`・`issues/kessan-r3-gaiyou.tsv` | 一般会計の決算の内訳（決算の概要の円グラフの項目。万円）と、その原典の誤りの記録（§13.7・§13.11。「決算と監査」の画面。DESIGN.md ADR-8） |
| | `data/struct/kansa-kekka.tsv`・`kansa-jiko.tsv`・`audit/kansa.tsv` | 監査の結果の報告・事項と、その検収の台帳（§13.15） |
| | `data/text/kansa-*.txt`（80本） | 監査の結果の文字の層。結果の文（報告の表の kekka_from〜kekka_to の行）を引く |
| | `data/text/zaisei-r3-shiryoshu/01.tsv` 〜 `zaisei-r6-shiryoshu/01.tsv` | 財政状況資料集の総括表の文字。注釈 ※4・※6 の字が各年度にあることを確かめる |
| | `data/struct/issues/yosan-r5-hosei-02.tsv`・`yosan-r6-hosei-09.tsv`・`yosan-r7-hosei-09.tsv`・`yosan-r8-hosei-06-tsuika.tsv` | 補正予算の原典の誤りの記録（§13.11）。検算で合わない値を、ここに「原典のまま持つ」とされた行のものに限って通す（DESIGN.md ADR-6） |

## hino-ronten から写した対応の表

いくつもの資料をまたぐ対応の表3つを、[hino-ronten](https://github.com/kken78/hino-ronten)（b52ba30）の `links/` から、同じ名前で、字を変えずに `data/links/` に写しました（DESIGN.md ADR-10）。列とキーの形は、hino-ronten の LINK_SCHEMA.md にあります。

| ファイル | 中身 | 行の数（status ごと） | 使う所 |
|---|---|---|---|
| `fuhyo-years.tsv` | 附表の事業の年度をまたぐ対応（LINK_SCHEMA.md「年度の台帳」） | 818行（confirmed 818） | `tools/build_data.py` |
| `gian-yosan.tsv` | 予算の議案と補正予算の回の対応（同「議案と回の台帳」） | 115行（confirmed 24・candidate 91） | 論点ノート（[hino-context](https://github.com/kken78/hino-context)）が読むために置く。`tools/build_data.py` は読まない |
| `hosei-fuhyo.tsv` | 補正予算の主な内容と附表の事業の対応（同「○の行と附表の台帳」） | 201行（confirmed 42・candidate 159） | 同上 |

- hino-ronten は作業を閉じているので、続き（新しい年度の行など）は、このリポジトリの表に足します。hino-ronten の表は消さずに残します。
- `gian-yosan.tsv` と `hosei-fuhyo.tsv` の candidate の行は、題や名前の字の一致で処理が作った行です。人が1行ずつ判定する形にはせず、使う側は「機械で付けた対応」として使います。confirmed の行は、確定のまま使います。
- 令和8年度の附表の事業と実施計画の事業の対応の台帳（hino-ronten の `links/fuhyo.tsv`）は写していません。いままでどおり hino-ronten から読みます。

## 共通の部品

`index.html` の共通の見出し・分野のナビ・ページの一覧・フッターと、その CSS は、[hino-portal](https://github.com/kken78/hino-portal) の `shared/` の正本の写しで、`<!-- portal-shared:〈名前〉 start/end -->` で囲んでいます（DESIGN.md ADR-1）。正本と同じかと文字の大きさ（hino-portal DESIGN.md 5.2、DESIGN.md ADR-3）は `python3 ../hino-portal/shared/check.py --fonts index.html` で、幅 360px と 1024px での文字の実寸と横のはみ出しは `node ../hino-portal/shared/check_mobile.mjs index.html`（Playwright が要る。置き方は hino-portal の shared/README.md）で確かめ、GitHub Actions（`check.yml`）でも確かめます。

## 作り直し方

1. このリポジトリと同じフォルダに、shiga-hino-plans・hino-ronten・hino-town-docs を置く（例 `~/GitHub/hino-zaisei` と `~/GitHub/shiga-hino-plans`・`~/GitHub/hino-ronten`・`~/GitHub/hino-town-docs`）。
   各リポジトリは `inputs.lock.json` の commit の版にする（`git -C ../shiga-hino-plans checkout <commit>` など）。別の場所に置いたときは、次の手順で `--src <フォルダ>` を付ける。
2. `python3 tools/build_data.py` を実行する。次の検算がすべて合ったときだけ `data.js` が書き出される。合わなければ、合わない行を表示して終了コード 1 で止まる。
   - 材料の sha256 が `inputs.lock.json` の `inputs` と一致する。このリポジトリに置いた写し（`data/links/fuhyo-years.tsv`）の sha256 が、`copies` と一致する。写しがもとの hino-ronten の表と同じ字か、続きを足した版かを表示する
   - 附表：年度ごとの事業数が 155・166・168・177・184・181 件で、key が重複しない。柱の番号と名前が6年で同じ。年度ごとの予算額の合計を数えて表示する
   - 検収の台帳：全行の checked が ✓ か空で、✓ でない行の note が PLAN_SCHEMA §11.3 の理由の表にある。照合の状況（対象・済み・内訳・済んでいないものと理由・人の抜き取り）を、shiga-hino-plans の計画ページと同じ数え方（PLAN_SCHEMA §11.2）で数える
   - 段3の台帳：status が決まった語彙（未判断・ダッシュボードで対応・原典どおり掲載・原典どおり掲載(注記)・対象外）のどれか。未判断の件数を数える
   - 対応の台帳 `links/fuhyo.tsv`（令和8年度。hino-ronten の LINK_SCHEMA.md §5・§11 に合わせた5つ）
     - 全行の from が `fh:fuhyo-r8/<key>`、to が `node:jisshi/<key>` か `none:jisshi`、method が fuhyo、status が confirmed か rejected（candidate が残っていれば止める）
     - confirmed の行の from が附表にあり、事業名を LINK_SCHEMA §4 で正規化した値が context と同じ
     - confirmed の node の行の事業が jisshi.json にあり、事業名が to_label と同じ
     - confirmed の none の行の to_label が「記載なし」
     - 附表の各事業が、confirmed の node が1行以上か、confirmed の none が1行だけ
   - 年度の台帳 `data/links/fuhyo-years.tsv`（このリポジトリの中の写し）
     - 全行の from・to が `fh:fuhyo-r<n>/<key>` で、from の年度が to の年度より前。method が name か manual、status が confirmed か rejected（candidate が残っていれば止める）
     - confirmed の行の両端が附表にあり、from の事業名を正規化した値が context と同じ、to の事業名が to_label と同じ
     - 1つの事業から同じ年度へのつながりは1つだけ、同じ年度から1つの事業へのつながりも1つだけ。つないで束ねた1本の中に、同じ年度の事業が2つ無い
   - `data/totals-r<n>.json`：単位が千円で、会計ごとの和が合計と一致し、出典の title・url・bytes・sha256 が hino-town-docs の台帳の `yosan-r<n>-gaiyou` の行と一致し、pdf_page・printed_page がある
   - 構造化の層（hino-town-docs `data/struct/`。補正予算と決算の画面は `KOZO_YEARS` の年度、いまは令和3〜8年度。検算は年度ごとに同じものを通す）
     - 使う行（款の行・会計の額・決算の額・財政指標の値）が、検収の台帳に同じ照合キー（DOCS_SCHEMA.md §13.10）であり、✓ で、要人確認が残っていない
     - 補正予算の款の表：回ごとに、款の和＝歳入合計・歳出合計（目的別）、内訳の和＝親の行、2つめの列＋今回補正額＝補正後予算額（総額と一般財源）、歳入合計＝歳出合計（目的別）＝歳出合計（性質別）、回のつながり（前の回の補正後予算額＝次の回の2つめの列）
     - 会計の額：会計の和＝合計、2つめの列＋今回補正額＝補正後予算額、会計ごとの回のつながり、当初予算額が資料の間で同じ
     - 款の表と会計の額の検算で合わない値は、原典の誤りの記録で「原典のまま持つ」とされた行のものだけなら通し、年度ごとに件数を表示する（DESIGN.md ADR-6）
     - 繰越明許費だけを定める回（主な内容の行の金額が空）：主な内容の行が検収済みで、説明に「繰越明許費のみ」があり、会計の額の表の今回補正額が 0
     - 当初予算との一致：一般会計の最初の回の補正前の額（款の表の歳入合計の2つめの列）と、会計の額の表の当初予算額（特別会計の合計、企業会計の支出の収益的と資本的の和）が、`data/totals-r<n>.json` の一般会計・特別会計・企業会計の額と同じ。特別会計の表・企業会計の表の無い年度（令和8年度の企業会計）は、その会計の回も無いことを確かめ、会計ごとの行を出さない
     - 決算：その年度の決算審査意見書の行がある年度（令和3〜7年度）だけ。出す会計のすべてに行がそろい、会計ごとに、歳入総額−歳出総額＝歳入歳出差引額（介護保険特別会計は勘定ごと）
     - 財政指標：載せる9つの指標が10年そろう（抜けた年度があれば表示して止める）。財政比較分析表の当該団体の値が総括表の値と同じ（4指標）
   - 決算と監査（令和3〜7年度。DESIGN.md ADR-8）
     - 決算の内訳：使う行がすべて検収済み、出典が決算の概要、単位が万円。外側の項目の和＝内側の区分の和（歳入・性質別の歳出）
     - 健全化判断比率：使う値がすべて検収済み。各年度の総括表に注釈 ※4・※6 の字がある
     - 監査の結果：台帳の kansa の行（令和3〜7年度）ごとに1件。check が ok の本は報告の表にあり、報告と事項の値が検収の台帳と同じ。検収の済んでいない行のある本は、題と PDF だけにする。結果の文をつないだ字が文字の層の字と同じで、団体の監査は「イ．指摘事項」の後ろの字が報告の表の指摘事項と同じ
3. 実行すると、年度ごとの事業数と予算額の合計、柱ごとの予算額、検収の状況、年度の台帳の件数、当初予算の総額、構造化の層の行数と検算の結果を表示する。

材料を新しい版にするときは、各リポジトリを `git pull` し、`inputs.lock.json` の各ファイルの commit（`git -C <リポジトリ> rev-parse HEAD`）と sha256（`shasum -a 256 <ファイル>`）を書き換えてから、手順2を行う。`inputs.lock.json` と `data.js` は同じコミットで直す。`data/links/fuhyo-years.tsv` に行を足したときは、`copies` の sha256 をその表の値に書き換え、表・`inputs.lock.json`・`data.js` を同じコミットで直す（写しのもとを書いた `moto` は変えない）。新しい年度や資料を画面に載せる PR では、`updates.tsv` の先頭（見出し行のすぐ下）に、date を空にして「〜を追加しました。」の形の行を足す（ポータルのトップの「更新情報」に出る。hino-portal DESIGN.md 2.6）。検収の状況の出し直しやデータの直しだけのときは足さない。

### 検収の状況を出し直すとき

令和3〜7年度の附表の段4（人の抜き取り）と段3の指摘の判断は、2026年11月6日に済み、同じ日に lock を上げて画面の「原典との照合」を出し直しました（5年度とも、抜き取りが対象と同じ数、段3の未判断 0件）。shiga-hino-plans の検収が進んだときは、次の手順で出し直します。

1. `git -C ../shiga-hino-plans pull` で、判断を取り込んだ版にする。`python3 ../shiga-hino-plans/tools/audit_autocheck.py fuhyo-r3 --status`（r4〜r7 も同じ）が「完了」になっていることを見る。
2. `inputs.lock.json` の shiga-hino-plans の行（20ファイル）の commit と sha256 を書き換える。附表の JSON を直していれば `data/fuhyo/fuhyo-r<n>.json` の sha256 も変わる。附表の JSON の任意の項目 `sic`（読みの注。PLAN_SCHEMA §9）は `tools/build_data.py` が形だけ確かめて読み飛ばし、画面には出さない。
3. `python3 tools/build_data.py` を実行する。検収の台帳の表示で、人の抜き取りの「済み」が対象と同じ数になり、段3の未判断が 0 になることを確かめる。附表の JSON が直っていれば、事業数・予算額の合計も変わるので、`tools/build_data.py` の `EXPECTED_ITEMS` を原典で確かめた数に直す。
4. `inputs.lock.json` と `data.js` を同じコミットにして、作業ブランチから PR を作る。

「補正予算と決算」の画面の決算の額は、決算審査意見書のある年度（令和3〜7年度）だけを載せます。原典（決算審査意見書）の円の値だけを `data.js` に持ち、画面で千円に四捨五入して表示します（「表示のための換算。原典は円」と注記し、円の値を添える）。決算の事業ごとの数字は町のサイトに無いので、事業の単位の決算は出しません。

画面に載せるのは、各年度の附表の事業の key・柱・区分・款・事業名・概要・内訳・予算額（千円）・担当課・原典のページ、年度の台帳でつながる他の年度の事業、令和8年度については対応の台帳で confirmed の実施計画の事業（e番号と事業名）です。原典の文字は直しません（誤字と思われる箇所も含めそのまま）。担当課が2つ以上ある事業は、担当課別の表では「複数の課」の行に数えます（課ごとの金額の内訳が附表に無いため）。増減は、負の値に「△」を付け、正の値に印を付けません。表のセルでは「△」と数だけを書き、列の見出しに「△ は減」と書きます。カードと文では、向きを文言（増・減・同額・増減なし）でも示します。前の年度が無いなど、値の無いセルは空けます。色は付けません（hino-portal DESIGN.md 3.3）。

## 決算審査の流れと意見書を踏まえた質疑のやりとり（候補）

令和3〜6年度の決算について、意見書が議会を通る流れ（`data/links/kessan-nagare.tsv`）と、意見書を踏まえた質疑のやりとり（`data/links/iken-yaritori.tsv`）のつなぎの表を、[hino-council-search](https://github.com/kken78/hino-council-search) の会議録の公開データ（`public/data/`）と hino-town-docs の決算審査の意見の表（`data/struct/kessan-iken.tsv`）から作ります（DESIGN.md ADR-9）。道具が候補（status が candidate）を作り、依頼者が確かめた行を confirmed・rejected にします。画面にはまだ使っていません。

1. hino-town-docs と hino-council-search を、このリポジトリと同じフォルダに置く（別の場所なら `--src`・`--council` で指定する）。
2. `python3 tools/build_links.py` で候補を作り直す。confirmed・rejected の行と、候補の行に人が書いた値（iken など）は保つ。「監査委員」が人を指す言い方だけの発言は候補にせず、sid と理由を表示する。読んだ材料の commit と sha256 を `data/links/inputs.json` に書く。
3. `python3 tools/build_links.py --check` で、表が指す sid が会議録にあること、iken のキーが意見の表にあること、範囲の前後、材料の sha256 を確かめる。合わなければ終了コード 1。
4. `python3 -B tools/test_build_links.py` で道具の検査をする。

## 町のページの巡回

毎月1日の朝と、当初予算が出る2〜4月は毎週月曜の朝（JST）に、GitHub Actions（`.github/workflows/watch.yml`）が町の「予算」のページ（町政情報 > 行財政運営 > 予算）を巡回し、見つけたものを Issue にします。道具は `tools/watch.py`（標準ライブラリだけ。取得は1秒に1件以内。約30秒）です。

| 見つけるもの | 確かめ方 |
|---|---|
| 新しい年度の予算のページ | 「予算」の分類のページにある「令和○年度予算」のうち、`data/watch.tsv` に無い年度。そのページの PDF のリンク（当初予算の概要・附表など）も Issue に載せる |
| 差し替え | `data/watch.tsv` の12件の PDF に HEAD を送り、Content-Length が bytes と同じで Last-Modified が取得日より後でなければ変更なし。それ以外は GET して sha256 を比べる |
| 取れない | 404 など。または、年度のページからその PDF へのリンクが無くなった |

巡回は見つけるだけで、`data/totals-r<n>.json`・`data.js`・`inputs.lock.json` は変えません。Issue の本文の「次にやること」に、転記と検収の手順（附表は shiga-hino-plans、年度の対応と予算の規模はこのリポジトリ）があります。新しい年度を取り込んだら、`data/watch.tsv` にその年度の2行（fuhyo・gaiyou。hino-town-docs の台帳の bytes・sha256・fetched を写す）を足します。巡回そのものに失敗したときは、ワークフローが失敗して「巡回に失敗した」Issue ができます。同じ内容の Issue が開いていれば作りません。手元では `python3 tools/watch.py` で確かめられます。定期実行は60日間コミットが無いと止まるため、`.github/workflows/keepalive.yml` が毎月1日に有効化し直します。

## 残りの作業（2026-12-12 時点。事実だけを書く）

- 材料の shiga-hino-plans は fb87d61 のまま。main（2026-12-12 の時点で 4aefbff）では、読むファイルのうち `data/sources_index.tsv`（附表以外の行の text_chars・text_method）と `data/plans/jisshi.json`（theme と系列の色の印を消したもの）が変わっている。試しに上げて作り直すと、`data.js` で変わるのは材料の版の行だけだった。上げるかどうかは決めていない。
- 作業ブランチ `seiri-iken-gikai`（もとは `iken-gikai`。2026-11-12）：決算審査の議会での流れの表 `data/links/kessan-nagare.tsv`（38行）と、意見書を踏まえた質疑のやりとりの表 `data/links/iken-yaritori.tsv`（19行）、道具 `tools/build_links.py` と検査、DESIGN.md ADR-9（案）。ADR-9 は依頼者の確認が済むまで案で、main に取り込んでいない。依頼者が 2026-11-13 に当てた結果（`data/links/iken-yaritori-hantei-2026-11-13.tsv`、23行）は、このブランチで iken-yaritori.tsv の status に移した。kessan-nagare.tsv の38行は、依頼者が 2026-12-12 に確認ページで見て、36行を confirmed にした。令和3年度の「提案の説明」「決算の説明」の2行は、依頼者の回答が「分からない」（ほかの年度との違いがあるかないか）で、candidate のまま。採決の段階の言葉（決算の議決の内容は「認定」であること。依頼者のメモ）も決まっていない。

## ライセンス

コードは MIT License（[LICENSE](LICENSE)）。`data.js` の構造は CC BY 4.0（表示は https://github.com/kken78/hino-zaisei ）。転記した文字と数字は日野町の公表資料によるもので、このリポジトリのライセンスの対象外。

`data/links/` の対応の表は、hino-ronten から写したときの区分のままとする。from・to・method・where・status・reviewer・date・note（判定と注記）は CC BY 4.0。evidence・context・to_label と、note のうち原典から写した名称と「」で引いた文言は、会議録・計画・町の資料から転記した部分で、このリポジトリのライセンスの対象外。
