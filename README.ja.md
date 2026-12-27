<p align="center"><img src="handheld.png" width="900" alt="PYXEL POCKET — 携帯ゲーム機のイメージイラスト"></p>
<p align="center"><a href="README.md">English</a> · <strong>日本語</strong></p>

<p align="center"><strong>携帯ゲーム機で、Pyxelの作品をもっと身近に。</strong><br>
AndroidでPyxelのゲームを探して、集めて、遊べる非公式アプリ<br>
開発・運営　athumb24</p>

<p align="center"><strong><a href="https://github.com/athumb24/pyxel-pocket/releases/download/v0.4.0-beta.4/PYXEL-POCKET-v0.4.0-beta.4.apk">Android版をダウンロード</a></strong><br>
公開ベータ版 4 · v0.4.0-beta.4 · Android 8.0以上<br>
<a href="https://github.com/athumb24/pyxel-pocket/releases/tag/v0.4.0-beta.4#日本語">配布情報・SHA-256</a> · <a href="https://github.com/athumb24/pyxel-pocket/releases">リリース一覧</a></p>

<p align="center"><img src="gallery-ja.png" width="800" alt="公式サンプルのゲームが横に4作品並ぶ画面"><br>
<sub>公式サンプル全7作品のうち4作品（開発時の画面。現行版とは表示が一部異なります）</sub></p>

---

休憩中に見つけたゲームをライブラリに登録して、帰りの電車でもうひと遊び。非営利で運営し、完全無料・広告なし・アプリ内課金なしでお使いいただけます。

## 次はどの作品で遊ぶ？

<p align="center">
<img width="32%" src="https://raw.githubusercontent.com/kitao/pyxel/5d8e7b4f37c106684c1e91692772569a32a5e3d4/python/tests/references/apps/megaball_f90.png" alt="Megaball">
<img width="32%" src="https://raw.githubusercontent.com/kitao/pyxel/5d8e7b4f37c106684c1e91692772569a32a5e3d4/python/tests/references/apps/space_rescue_f60.png" alt="Space Rescue">
<img width="32%" src="https://raw.githubusercontent.com/kitao/pyxel/5d8e7b4f37c106684c1e91692772569a32a5e3d4/python/tests/references/apps/vortexion_f200.png" alt="Vortexion">
<br><sub>Megaball · Space Rescue · Vortexion</sub>
</p>

上の3作品も「公式サンプル」から選べます。ゲーム画面は[Pyxel公式リポジトリ](https://github.com/kitao/pyxel)より。冒頭の携帯ゲーム機はイメージイラストです。

## 公開ベータ版 4 の変更点

- **ライブラリの並べ替え**　検索とお気に入りの絞り込みを解除し、カードを約0.5秒長押しします。そのまま好きな場所に移動して指を離すと、並び順が保存されます。
- **クイックメニュー**　Web版とDL版で共通の操作に同じアイコンを使い、文字を読みやすくしました。Web版の物理ボタン設定でX・Yを交換したときの入力も改善しました。
- **作品ごとの互換性**　一部のダウンロード作品で、ゲームファイルに応じてPyxel 3.0.5と従来の2.xを自動で切り替えます。対応状況は作品や配布バージョンによって異なります。
- **セーブ復元**　バックアップからセーブを復元する前のZIP検査を強化しました。

公開ベータ版 3から直接更新できます（Android 14エミュレーターで上書き更新と起動を確認）。大切なセーブデータは事前にバックアップし、インストール済みのアプリは削除せず、新しいAPKを上書きしてください。

## まずは公式サンプルで遊んでみよう

1. [Android版APKをダウンロード](https://github.com/athumb24/pyxel-pocket/releases/download/v0.4.0-beta.4/PYXEL-POCKET-v0.4.0-beta.4.apk)してインストールします。最低動作要件はAndroid 8.0です。[配布情報・SHA-256](https://github.com/athumb24/pyxel-pocket/releases/tag/v0.4.0-beta.4)
2. 「ゲームを探す」→「公式サンプル」から作品を選び、「登録して遊ぶ」を押すと、配布元から直接ダウンロードします。
3. 次回は「ライブラリ」から起動できます。「ゲームを探す」では作品名や作者名でも検索できます。Web版や作者の投稿を開く項目もあります。

対応作品では物理ボタンやタッチで操作できます。画面表示やボタンの割り当てはクイックメニューから調整できます。アプリの表示は日本語・英語に対応し、ゲーム内の言語は原作のままです。

## ご利用前に

- **セーブデータについて**　更新時はアプリを残したまま、新しいAPKを上書きインストールしてください。アンインストールやデータの消去により、セーブデータが失われる場合があります。更新できない場合は、アプリを残したままエラー内容を添えてお問い合わせください。
- Web版には通信が必要です。操作・音声・動作速度は作品により異なります。DOTANのダウンロード版でMat4エラーが出た場合はWeb版をお試しください。
- Android 8.0は最低動作要件であり、すべての端末・作品の動作を保証するものではありません。AYN Thor（Android 13）では内部検証版で実機確認を行いました。今回の公開APKの端末固有の最終確認は未完了です。Retroid Duo Liteは未検証です。小さな画面では公式サンプルの見出しが折り返すことがあります。

## Obtainiumでの更新確認（任意）

アプリのソースURLには、個別のリリースタグではなく[一般公開リポジトリ](https://github.com/athumb24/pyxel-pocket)を指定してください。Obtainium経由の更新処理全体はまだ検証が完了していません。より新しい内部検証版を導入している場合は、古い公開APKを上書きしないでください。上記の手動更新方法も引き続き利用できます。

## お問い合わせ・掲載取り下げ

[athumb24.support@gmail.com](mailto:athumb24.support@gmail.com)

- **プレイヤーの方へ**　端末名、Androidとアプリのバージョン、作品名、起動方法、再現手順をお知らせください。
- **作者の方へ**　表記の訂正、画像の非表示、掲載取り下げをご希望の場合は、作品名、公開URLまたは作品番号、ご希望の対応をメールでお知らせください。公開投稿は不要です。

[Pyxel](https://github.com/kitao/pyxel)を開発された北尾崇さんと、作品を公開してくださる作者の皆さまに感謝いたします。各作品の権利は作者の方に帰属します。プレビュー画像は元のURLから表示し、作品集のゲーム本体を独自に再配布しません。作品ごとの利用条件を守ってお楽しみください。
