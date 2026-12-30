# excel-vba-enshu（Excel VBA 演習）

Excel VBA を、読んで、選んで、動かして学ぶ無料の教材。ブラウザで開いて使う。

- 入口のページ：https://chro05.github.io/excel-vba-enshu/
- 情報I編：https://chro05.github.io/excel-vba-enshu/joho1.html
- ベーシック編：https://chro05.github.io/excel-vba-enshu/basic.html
- スタンダード編：https://chro05.github.io/excel-vba-enshu/standard.html
- ハンズオン 校務編：https://chro05.github.io/excel-vba-enshu/hands-on-komu.html
- ハンズオン バックオフィス編：https://chro05.github.io/excel-vba-enshu/hands-on-backoffice.html

配布元：学習教材コンテンツ事務局　制作：個人開発。無料。

## 入っているもの

| ファイル | 中身 |
|---|---|
| index.html | 入口のページ（5 つの編へのリンクと、紙・Excel のダウンロード） |
| joho1.html | 情報I編：70 問、章末の「調べて自分で書く」11 題 |
| basic.html | ベーシック編：43 問、穴埋めの発展課題 43 問、章末 7 題 |
| standard.html | スタンダード編：30 問、穴埋めの発展課題 30 問、章末 7 題、試験直前の演習 |
| hands-on-komu.html | ハンズオン 校務編：47 本 |
| hands-on-backoffice.html | ハンズオン バックオフィス編：3 本 |
| files/ | 紙と Excel で学ぶためのファイル 7 個（下の表） |
| 残タスク.md | これからやること |

files/ の中身（答えの入っていないものだけ）：

| ファイル | 中身 |
|---|---|
| joho1-mondai.pdf | 情報I編　問題編 |
| basic-mondai.pdf | ベーシック編　問題編 |
| standard-mondai.pdf | スタンダード編　問題編 |
| standard-enshu-mondai.pdf | スタンダード編　試験直前の演習（問題） |
| hands-on-komu-tejun.pdf | ハンズオン 校務編　手順編 |
| hands-on-backoffice-tejun.pdf | ハンズオン バックオフィス編　手順編 |
| kakikomi.xlsx | 書き込み用（答えを書きこむ Excel。5 つの編で 1 冊） |

版：v2.0（2026-12-30）。5 つの編のファイルは、配布形式の「学習用HTML」と 1 バイトも変えていない（名前だけ英数字にした）。

- 1 つのファイルで完結している。画像、サンプルのブック、コードは、ファイルの中に入っている。外へは通信しない
- 答えた記録と表示の設定は、開いた端末のブラウザの中（localStorage）だけに残る
- iPhone・iPad は、保存したファイルだとボタンが動かない。このページの URL から開く
- 移動のボタン（v1.9 から）：全ページの上の「教材を選ぶ」で入口へ戻る。長いページでは、3 画面ぶんより下で「↑ 上に戻る」が出る。章末の題の下に「← 前の題」「目次」「次の題 →」
- アクセシビリティ（v2.0 から）：各編の上の「表示の設定」で、ふりがな（なし・あり。コードの中には付けない）、色の「白黒反転（黒地に白い文字）」、読み上げの速さと読み上げる所を選べる。「このページを読み上げる」は、端末に入っている日本語の声で読む（通信しない）。端末の読み上げ機能（iPhone・iPad／Windows／Chromebook）の使い方も、同じ所に書いている
- 紙用の PDF（問題編、手順編、試験直前の演習の問題）と、書き込み用の Excel は、files/ に置いている。入口のページからダウンロードできる。中身は、配布形式のファイルと 1 バイトも変えていない（名前だけ英数字にした）
- 解答編の PDF と、教員用の答え合わせの Excel は、このリポジトリに入れていない（答えがだれでも取れる形になるため）
- 紙用の PDF に、ふりがなは付いていない

## 作り方

教材は、Drive 側の作成プログラムで作る。作成プログラムと本文は、このリポジトリには入れていない。

- 5 つの編：作成プログラムの make_all.py が作る「ExcelVBA演習_〇〇編_学習用.html」を、上の表の名前に変えて置く
- index.html と files/：作成プログラムの build_index.py が作る（版の数字と、ファイルの大きさも入る）
- ふりがな：画面に出る文を集めて、読みの表を作成プログラム（mk_rb.py）で作り、各編のファイルの中に入れている。読みは、形態素解析の結果を 1 語ずつ点検して直したもの

## 直すとき

1. Drive 側で教材を作り直し、公開前の点検を全部通す
2. 5 つの編のファイルを置きかえる。名前は変えない（URL が変わるため）
3. index.html と files/ を作り直し、この README の版の数字を直す
4. 点検：Drive 側の chk_site.py（入口のページ、5 つの編が配布形式と同じ中身か、URL で開いたときの記録、「教材を選ぶ」で入口へ戻れるか、iPhone・iPad と同じ系統のブラウザ）、ダウンロードの 7 個が配布形式と同じ中身か、答えの入ったファイルが入っていないか）、chk_nav.py（移動のボタン）、chk_ruby.py（ふりがな、読み上げ、白黒反転）
5. コミットの作成者は ChRo05

## 出典と商標

- 問題、コード、解説はオリジナル。調べたことの出典は、各問の解説の中に書いている（Microsoft Learn、文部科学省「高等学校情報科『情報I』教員研修用教材」など）
- Excel の画面は、画面写真を使わず、自作の図で描いている
- 本教材は株式会社オデッセイコミュニケーションズおよび Microsoft Corporation とは無関係の非公式教材。合格を保証するものではない
- Microsoft、Excel は米国 Microsoft Corporation の商標
