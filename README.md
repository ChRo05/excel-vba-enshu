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
| index.html | 入口のページ（5 つの編へのリンク） |
| joho1.html | 情報I編：70 問、章末の「調べて自分で書く」11 題 |
| basic.html | ベーシック編：43 問、穴埋めの発展課題 43 問、章末 7 題 |
| standard.html | スタンダード編：30 問、穴埋めの発展課題 30 問、章末 7 題、試験直前の演習 |
| hands-on-komu.html | ハンズオン 校務編：47 本 |
| hands-on-backoffice.html | ハンズオン バックオフィス編：3 本 |
| 残タスク.md | これからやること |

版：v1.9（2026-12-30）。5 つの編のファイルは、配布形式の「学習用HTML」と 1 バイトも変えていない（名前だけ英数字にした）。

- 1 つのファイルで完結している。画像、サンプルのブック、コードは、ファイルの中に入っている。外へは通信しない
- 答えた記録と表示の設定は、開いた端末のブラウザの中（localStorage）だけに残る
- iPhone・iPad は、保存したファイルだとボタンが動かない。このページの URL から開く
- 移動のボタン（v1.9 から）：全ページの上の「教材を選ぶ」で入口へ戻る。長いページでは、3 画面ぶんより下で「↑ 上に戻る」が出る。章末の題の下に「← 前の題」「目次」「次の題 →」
- 紙用の PDF と、書き込み用の Excel は、このリポジトリには入れていない

## 作り方

教材は、Drive 側の作成プログラムで作る。作成プログラムと本文は、このリポジトリには入れていない。

- 5 つの編：作成プログラムの make_all.py が作る「ExcelVBA演習_〇〇編_学習用.html」を、上の表の名前に変えて置く
- index.html：手で直す。版の数字（いちばん下）を、5 つの編と同じにする

## 直すとき

1. Drive 側で教材を作り直し、公開前の点検を全部通す
2. 5 つの編のファイルを置きかえる。名前は変えない（URL が変わるため）
3. index.html と、この README の版の数字を直す
4. 点検：Drive 側の chk_site.py（入口のページ、5 つの編が配布形式と同じ中身か、URL で開いたときの記録、「教材を選ぶ」で入口へ戻れるか、iPhone・iPad と同じ系統のブラウザ）と chk_nav.py（移動のボタン）
5. コミットの作成者は ChRo05

## 出典と商標

- 問題、コード、解説はオリジナル。調べたことの出典は、各問の解説の中に書いている（Microsoft Learn、文部科学省「高等学校情報科『情報I』教員研修用教材」など）
- Excel の画面は、画面写真を使わず、自作の図で描いている
- 本教材は株式会社オデッセイコミュニケーションズおよび Microsoft Corporation とは無関係の非公式教材。合格を保証するものではない
- Microsoft、Excel は米国 Microsoft Corporation の商標
