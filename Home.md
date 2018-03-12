## ふたば支援ツール
ふたば☆ちゃんねるをFirefox Quantumで閲覧するのに便利な[Pachira氏のこしあんアドオン](https://addons.mozilla.org/ja/firefox/user/anonymous-a0bba9187b568f98732d22d51c5955a6/)。  
これらの便利なアドオンの内のいくつかをちょっとだけ改変してみました。  
また[himuro\_majika](https://github.com/himuro-majika)氏の[ふたば支援ユーザースクリプト](https://greasyfork.org/ja/scripts?set=2445)の改変版や自作の小物のユーザースクリプトもあります。スレの自動更新やカタログでのスレ本文監視などの便利な機能が追加できます。  
## <a name="section0">”非公認”です
こしあんアドオンの開発者であるPachira氏はこの改変には全く関与しておりません。 全く関係ない人物が勝手に改変しています。  
Pachira氏は既にオリジナル版の開発の中断を宣言していて、その際の「複製･改造もOK」とのお言葉に甘えて改変を行っています。  
GitHub上にオリジナル版のリポジトリが無く、またオリジナル版との混同を避けるため、改変したアドオンには区別がつくように名称に「改」などを付けています。  
## <a name="section1">こしあんアドオン改変版について
こしあんを使っていて感じるちょっとした要望に少しだけ対応した改変版です。
* スレをリロード時にページ下段のスレ消滅時刻を更新したい  
* スレをリロード時に削除された既読レスがわかるようにしたい  
* スレをリロード時にそうだねの数を更新したい  
* リロード時にスレが消えていたら2chinへのリンクを表示したい  
  → [**KOSHIAN リロード拡張 改**](https://github.com/akoya-tomo/koshian_reload_futaba_kai#koshian-%E3%83%AA%E3%83%AD%E3%83%BC%E3%83%89%E6%8B%A1%E5%BC%B5-%E6%94%B9)<BR><BR>
* レスを引用するときに画像ファイル名やレスNo.も簡単に引用したい  
  → [**KOSHIAN 引用メニュー 改**](https://github.com/akoya-tomo/koshian_quote_futaba_kai#koshian-%E5%BC%95%E7%94%A8%E3%83%A1%E3%83%8B%E3%83%A5%E3%83%BC-%E6%94%B9)<BR><BR>
* レス内の文字列を選択してマウスオーバーで引用元をポップアップさせたい   
* 数字だけの文字列をレスNo.やファイル名として引用元をポップアップさせたい   
  → [**KOSHIAN 引用をポップアップで表示 改**](https://github.com/akoya-tomo/koshian_popup_quote_kai#koshian-%E5%BC%95%E7%94%A8%E3%82%92%E3%83%9D%E3%83%83%E3%83%97%E3%82%A2%E3%83%83%E3%83%97%E3%81%A7%E8%A1%A8%E7%A4%BA-%E6%94%B9)<BR><BR>
* ~~カタログで既読スレをピックアップしたい（要futaba thread highlighter K~~）  
  （futaba thread highlighter K rev5から他のふたばアドオンにも対応しました）    
* 「合間合間に」アドオンでカタログのスレを消したのに既読マークが付いて表示されてしまう  
  → [**KOSHIAN Catalog Marker kai**](https://github.com/akoya-tomo/koshian_catalog_marker_kai#koshian-catalog-marker-kai)<BR><BR>
* 塩のファイル名はリンク化したいけど引用符付きがリンク化されると引用ポップアップ出来なくて邪魔  
* 画像プレビューをクリックで画像を開きたい  
  → [**KOSHIAN 自動リンク生成 改**](https://github.com/akoya-tomo/koshian_autolink_futaba_kai#koshian-%E8%87%AA%E5%8B%95%E3%83%AA%E3%83%B3%E3%82%AF%E7%94%9F%E6%88%90-%E6%94%B9)<BR><BR>
* imgのカタログ画像がポップアップしないときスレが消えたのか反応が遅いのかがわからない  
  → [**KOSHIAN カタログの画像をポップアップで表示 改**](https://github.com/akoya-tomo/koshian_image_popuper_kai#koshian-%E3%82%AB%E3%82%BF%E3%83%AD%E3%82%B0%E3%81%AE%E7%94%BB%E5%83%8F%E3%82%92%E3%83%9D%E3%83%83%E3%83%97%E3%82%A2%E3%83%83%E3%83%97%E3%81%A7%E8%A1%A8%E7%A4%BA-%E6%94%B9)<BR><BR>
* Firefox起動時にピン留めタブなどが複数あるとなぜか勝手にタブが閉じてしまう  
  → [~~Move　to　an　already　opened　tab　kai~~](https://github.com/akoya-tomo/move_to_an_already_opened_tab_kai#move_to_an_already_opened_tab_kai)  
    より高機能な[**Duplicate Tabs Closer**](https://addons.mozilla.org/ja/firefox/addon/duplicate-tabs-closer/)がおすすめです。  

なお、現在AMOで公開されている、改変版が無いオリジナルのこしあんアドオンは以下になります。  

* [**KOSHIAN メール欄を表示**](https://addons.mozilla.org/ja/firefox/addon/koshian-show-mail/) － メール欄を表示します  
* [**KOSHIAN NG**](https://addons.mozilla.org/ja/firefox/addon/koshian-ng/) － NGワードを表示しないようにします  
* [**KOSHIAN 返信フォームを固定**](https://addons.mozilla.org/ja/firefox/addon/koshian-float-form/) － レスフォームの位置を調整します  

* [**KOSHIAN delフォームをポップアップで開く**](https://addons.mozilla.org/ja/firefox/addon/koshian-del%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%82%92%E3%83%9D%E3%83%83%E3%83%97%E3%82%A2%E3%83%83%E3%83%97%E3%81%A7%E9%96%8B%E3%81%8F/) － delフォームをポップアップで開きます  
* [**KOSHIAN 返信フォーム拡張**](https://addons.mozilla.org/ja/firefox/addon/koshian-%E8%BF%94%E4%BF%A1%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E6%8B%A1%E5%BC%B5/) － 返信した後ページをリロードしないようにします  
* [**KOSHIAN 連投抑制**](https://addons.mozilla.org/ja/firefox/addon/koshian-%E9%80%A3%E6%8A%95%E6%8A%91%E5%88%B6/) － 連投を抑制します  

## <a name="section2">ふたば支援ユーザースクリプトについて
スレの自動更新ができる[futaba auto reloader](https://github.com/himuro-majika/futaba_auto_reloader)をこしあん用に改変しました。  
また検索キーワードでスレをピックアップできる[futaba thread highlighter](https://github.com/himuro-majika/futaba_thread_highlighter)に既読スレピックアップ機能を追加しました。こちらはこしあん以外のふたばアドオンにも対応しています。  
自作のふたば支援の小物のユーザースクリプトもあります。  
* スレを自動更新したい  
* スレを更新しながら自動スクロールで見たい
* 未読数をタブに表示したい  
* スレが消えたことをタブに表示したい
* 新着レスがあるときに通知してほしい
* レスフォームのコメントをクリアするボタンがほしい
* そうだねのついたレスを強調してほしい  
* （追加機能）スレのタブに板名を表示させたい  
  → [**futaba auto reloader K**](https://greasyfork.org/ja/scripts/36235-futaba-auto-reloader-k) \(GreasyFork\)<BR><BR>
* スレ本文を検索してカタログでスレッド監視したい  
* （追加機能）既読スレをピックアップしたい  
  （~~要KOSHIAN Catalog Marker kai~~ 既読スレマークできるふたばアドオンで利用できます）  
* （追加機能）カタログのタブに板名やソート名（新順・古順etc）を表示させたい  
  → [**futaba thread highlighter K**](https://greasyfork.org/ja/scripts/36639-futaba-thread-highlighter-k) \(GreasyFork\)<BR><BR>
* 返信フォームの添付ファイルをプレビューしたい  
* 返信フォームの添付ファイルをクリアしたい  
* 返信フォームの添付ファイルのドロップエリアを拡大したい  
  → [**futaba form image previewer**](https://greasyfork.org/ja/scripts/36659-futaba-form-image-previewer) \(GreasyFork\)<BR><BR>
* スレとカタログをダブルクリックで移動したい  
  → [**futaba move to catalog**](https://greasyfork.org/ja/scripts/36988-futaba-move-to-catalog) \(GreasyFork\)<BR><BR>
* ふたクロでタブに新着レス数やスレ消滅を表示したい  
  → [**futaba new res counter**](https://greasyfork.org/ja/scripts/37021-futaba-new-res-counter) \(GreasyFork\)<BR><BR>
* カタログでNGワードやNG画像のスレを非表示にしたい  
* カタログ上で指定したスレを非表示にしたい  
  → [**futaba catalog NG**](https://greasyfork.org/ja/scripts/37565-futaba-catalog-ng) \(GreasyFork\)<BR><BR>
* レス返信画面でshift+enterキーで返信したい  
  → [**futaba quick post**](https://greasyfork.org/ja/scripts/38262-futaba-quick-post) \(GreasyFork\)<BR><BR>
* レス返信画面でスレ画像をファビコンにしたい  
  → [**futaba favicon changer**](https://greasyfork.org/ja/scripts/39342-futaba-favicon-changer) \(GreasyFork\)<BR><BR>
## <a name="section3">お問い合わせ
[Twitter](https://twitter.com/akoya_tomo/)または各リポジトリのIssuesからお気軽にどうぞ。  
