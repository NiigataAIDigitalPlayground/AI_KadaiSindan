# AI課題診断（NIIGATA AI Digital Playground）

10問の4択に答えると、自社のAI活用の課題を整理し、課題に合うAI開発者の提案をおすすめする診断ページです。
[NIIGATA AI Digital Playground](https://niigata-ai.jp/) のホームページからリンクで開いて使います。

- HTML・JavaScript だけで動きます（サーバーの設定は不要。GitHub Pages にそのまま置けます）
- 提案・課題は、開くたびに [HPのマッチングページ](https://niigata-ai.jp/matching) の最新の内容を読み込みます
  （読み込めないときは data.js に入っている内容を使います）
- 結果の前に「記録への同意」と会社情報を入力してもらい、同意した人の結果を事務局のスプレッドシートに記録します

## 開き方（2通り）

| URL | 使い方 |
|---|---|
| `https://…/` | 通常。応募フォーム・提案ページはボタンで直接開きます（HPからのリンク、説明会など） |
| `https://…/?kiosk` | 会場モード。応募フォーム・提案ページはQRコードで表示し（来場者のスマホで読み取る）、2分間操作がないと最初の画面に戻ります。入力欄はブラウザの入力候補を出しません |

## ファイル

| ファイル | 内容 |
|---|---|
| index.html | 診断画面（全機能版 `data-mode="full"`） |
| data.js | 質問・診断結果・提案・課題・フォームの設定（マスタデータから自動生成） |
| qrcode.js | QRコードの表示（会場モードで使います） |
| .nojekyll | GitHub Pages でファイルをそのまま配信するための空ファイル |

## GitHub Pages で公開する

1. GitHub で新しいリポジトリを作る（例：`ai-kadai-shindan`、公開設定は Public）
2. このフォルダの中身をすべてアップロードする
   - ブラウザの場合：リポジトリの「Add file」→「Upload files」に、このフォルダの中のファイルをドラッグして「Commit changes」
     （`.nojekyll` と `.gitignore` は Mac の Finder では見えないことがあります。見えないときは「command + shift + .」で表示）
   - git の場合：
     ```
     git init
     git add .
     git commit -m "AI課題診断を公開"
     git branch -M main
     git remote add origin https://github.com/（アカウント名）/ai-kadai-shindan.git
     git push -u origin main
     ```
3. リポジトリの「Settings」→「Pages」で、Source を「Deploy from a branch」、Branch を「main」「/ (root)」にして「Save」
4. 1〜2分後に `https://（アカウント名）.github.io/ai-kadai-shindan/` で開けます

## HP（Studio）からリンクする

Studio の編集画面でボタン（またはテキスト）を置き、リンク先に上のURLを入れます。
新しいタブで開く設定にしておくと、HPに戻りやすくなります。

## 内容を更新する

質問・提案の結びつき・キーワードなどを変えたときは、マスタデータ（Excel）から作り直した data.js をアップロードし直します
（同じ名前のファイルを「Upload files」で上書き → Commit）。数分でページに反映されます。

HPに新しく載った提案は、data.js を作り直さなくても自動で取り込まれ、キーワードの照合で合う回答を選んだ人におすすめされます。

## 診断結果の記録

- 記録先：事務局の Google スプレッドシート（Google Apps Script のウェブアプリ経由。送信先のURLは data.js の `record.url`）
- 記録するのは、最後に「同意して結果を見る」を押した人の、会社情報・回答・診断結果・おすすめした提案のみです
- 送信できなかった記録はその人のブラウザに残り、次に開いたときに送り直します（同じ記録は重ねて記録されません）
- 送信先のURLはページから見える状態になりますが、このURLでスプレッドシートの中身を見ることはできません

## 事務局用の機能（通常は非表示）

診断記録の保存・閲覧・CSV書き出しと、結果画面の「会社情報を登録する（事務局用）」は、通常の表示では出しません。
URLの末尾に `?staff` を付けて開いたときだけ使えます（記録はその端末のブラウザの中だけに保存されます）。
HPから来た人の結果は、同意があれば事務局のスプレッドシートに届きます。

## 公開しないもの

次のファイルはこのリポジトリに入れないでください（`.gitignore` で除外しています）。

- マスタデータ（課題診断_マスタデータ_*.xlsx）、make_data.py などの作業用ファイル
- 会場のPCの診断記録（CSV）、スプレッドシートの記録
- 記録用スクリプト（.gs）
