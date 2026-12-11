# iken-yaritori-hantei-2026-11-13.tsv

決算の質疑で決算審査の意見書に触れたやりとり17（iken-yaritori.tsv の sid_q）について、依頼者が、質疑の全文とその年度の意見書の全部（各会計のまとめの意見と、本文の全ページ）を並べて見比べ、踏まえている箇所を当てた結果（2026-11-13。確認ページ）。

- 1行は やりとり × 当てた箇所。hantei は「当てた」「載せない」。basho は、意見の表の行（hino-town-docs data/struct/kessan-iken.tsv の doc/bubun/kaikei/n）か、意見書のページ（`page:<doc>/<紙面に印刷されたページ番号>`）。
- dogu_hikikata・dogu_basho は、道具（tools/build_links.py）が付けていた引き方と箇所。比べるために並べた。
- これは判定の記録で、画面の材料ではない。意見書の引き方についての見立て（hino-ronten docs/kasetsu.md の H-13）の材料にする。

2026-12-12 に、この判定を iken-yaritori.tsv の status に移した（依頼者の決定 A-3）。「当てた」のやりとりの16行を confirmed、「載せない」の3行を rejected にし、reviewer と date_kakunin はこの表の値（kken78、2026-11-13）にした。当てた箇所は、行ごとに note に書いた。語だけ（go）の行の箇所は、ADR-9（案）の決まりでは insatsu_page・iken の列に書けないので、note だけにある。
