### ※5/4に発生したアドオンの署名に使用されている証明書の期限切れにより、KOSHIAN改を含むアドオンが無効化されることがあります。またアドオンの新規インストールや更新も出来なくなることがあります。修正プログラムが適用されるまでそのままお待ちください。  
**→問題の詳細と対処については<a href="https://forest.watch.impress.co.jp/docs/news/1182954.html" target="_blank">こちら（窓の杜）</a>（但し日付の変更は非推奨）**

## <sub><img src="images/futaba_icon_48.png"></sub> ふたば閲覧支援ツール
ふたば☆ちゃんねるをFirefox Quantumで閲覧するのに便利なアドオン[KOSHIAN](https://addons.mozilla.org/ja/firefox/user/anonymous-a0bba9187b568f98732d22d51c5955a6/)（こしあん）の非公式改変版を公開しています。  
また[himuro\_majika](https://github.com/himuro-majika)氏の[ふたば支援ユーザースクリプト](https://greasyfork.org/ja/scripts?set=2445)の改変版や自作の小物のユーザースクリプトも公開しています。スレの自動更新やカタログでスレ本文を監視してピックアップなどの便利な機能が追加できます。 

※[赤福Extended版](https://toshiakisp.github.io/akahuku-firefox-sp/)との併用については[こちら](https://github.com/akoya-tomo/futaba_auto_reloader_K/wiki/赤福Extended版との併用について)にまとめました。  
　  
## <sub><img src="images/addon_icon_48.png"></sub> KOSHIAN改変版
ふたば閲覧Firefoxアドオン[KOSHIAN](https://addons.mozilla.org/ja/firefox/user/anonymous-a0bba9187b568f98732d22d51c5955a6/)（こしあん）を小改変したもので、オリジナルと置き換えて使用できます。  
KOSHIANは機能ごとにアドオンが分かれているので、必要な機能のアドオンをインストールして下さい。  

※ふたばのリロードの仕様変更により[リロード]ボタンで追加されたレスへ各KOSHIAN（改）アドオンを機能をさせるには[KOSHIAN リロード拡張 改](https://github.com/akoya-tomo/koshian_reload_futaba_kai#-koshian-リロード拡張-改)のインストールが必要です。  
（赤福Extended版と併用している場合はKOSHIAN リロード拡張 改のインストールは不要です）  

※ふたばの返信フォームの仕様変更により返信後に追加されたレスへ各KOSHIAN（改）アドオンを機能をさせるには[KOSHIAN 返信フォーム拡張 改](https://github.com/akoya-tomo/koshian_form_futaba_kai#-koshian-返信フォーム拡張-改)のインストールが必要です。  
（赤福Extended版と併用している場合はKOSHIAN 返信フォーム拡張 改のインストールは不要です）

* [**KOSHIAN リロード拡張 改**](https://github.com/akoya-tomo/koshian_reload_futaba_kai#-koshian-リロード拡張-改) － マウスホイールでリロード・ページ更新せずに新着レス取得
  - 追加：スレ消滅時刻、削除レス情報、ID表示情報、そうだねの更新  
* [**KOSHIAN 引用メニュー 改**](https://github.com/akoya-tomo/koshian_quote_futaba_kai#-koshian-引用メニュー-改) － コンテキストメニューに引用メニューを追加  
  - 追加：レスNo.をクリックで引用・画像ファイル名やレスNo.の引用・引用メニューに"ID･IP"・"No."を追加  
* [**KOSHIAN 引用をポップアップで表示 改**](https://github.com/akoya-tomo/koshian_popup_quote_kai#-koshian-引用をポップアップで表示-改) － 引用元をポップアップ表示  
  - 追加：選択文字列から引用元ポップアップ・数字だけの文字列をレスNo.やファイル名として引用元ポップアップ・レスへの返信を探してレス番号を表示  
* [**KOSHIAN カタログマーカー 改**](https://github.com/akoya-tomo/koshian_catalog_marker_kai#-koshian-カタログマーカー-改) － 開いたスレや古いスレをマーク・レスの増加数を表示  
  - 変更：[futaba thread highlighter K](https://greasyfork.org/ja/scripts/36235-futaba-auto-reloader-k)で既読スレをピックアップできるように変更  
* [**KOSHIAN カタログの画像をポップアップで表示 改**](https://github.com/akoya-tomo/koshian_image_popuper_kai#-koshian-カタログの画像をポップアップで表示-改) － カタログのスレ画をポップアップ表示  
  - 追加：ポップアップにスレ本文とレス数表示・ポップアップをクリックでスレを開く・ポップアップ画像にサムネを使用  
* [**KOSHIAN 返信フォームを固定 改**](https://github.com/akoya-tomo/koshian_float_form_kai#-koshian-返信フォームを固定-改) － 返信フォームの位置を固定  
  - 追加：返信フォームの幅、表示位置の変更  
* [**KOSHIAN 返信フォーム拡張 改**](https://github.com/akoya-tomo/koshian_form_futaba_kai#-koshian-%E8%BF%94%E4%BF%A1%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E6%8B%A1%E5%BC%B5-%E6%94%B9) － 返信した後のページのリロードを抑制  
  - 追加：添付ファイルの[貼り付け][クリア]ボタン、プレビュー、ドロップエリア追加・返信時に状態やエラーメッセージを表示  
  - 修正：返信後に添付ファイルがクリアされない問題  
* [**KOSHIAN 自動リンク生成 改**](https://github.com/akoya-tomo/koshian_autolink_futaba_kai#-koshian-自動リンク生成-改) － URLや塩のファイル名からリンクを作成  
  - 追加：YouTubeのプレビューの横幅を設定・引用された塩のファイル名をリンク作成しない    
* [**KOSHIAN NG 改**](https://github.com/akoya-tomo/koshian_ng_kai#-koshian-ng-改) － NGワードを表示しないようにする  
  - 追加：判定範囲にメール欄、題名、Name、ID、IPを追加・NGワードの「大文字/小文字を区別しない」設定・ツールバーボタンからNGワードを登録  
* [**KOSHIAN delフォームをポップアップで開く 改**](https://github.com/akoya-tomo/koshian_del_kai#-koshian-delフォームをポップアップで開く-改) － delフォームをポップアップで開く  
  - 追加：カタログからdelフォームをポップアップで開く・delしたスレやレスを非表示にする  
* [~~Move　to　an　already　opened　tab　kai~~](https://github.com/akoya-tomo/move_to_an_already_opened_tab_kai#-move-to-an-already-opened-tab-kai) － 既に開いている同じタブへ移動  
  - 修正：Firefox起動時に複数のタブが存在すると閉じることがある問題  
    より高機能な[**Duplicate Tabs Closer**](https://addons.mozilla.org/ja/firefox/addon/duplicate-tabs-closer/)がおすすめです。  

なお、現在AMOで公開されていて改変版が無いオリジナルのKOSHIANは下の二つになります。  
上の改変版と併用することが出来ます。

* [**KOSHIAN メール欄を表示**](https://addons.mozilla.org/ja/firefox/addon/koshian-show-mail/) － メール欄を表示します  
* [**KOSHIAN 連投抑制**](https://addons.mozilla.org/ja/firefox/addon/koshian-%E9%80%A3%E6%8A%95%E6%8A%91%E5%88%B6/) － 連投を抑制します  

下のアドオンは自作ですが、他のKOSHIANと連携しているのでKOSHIANの名前で公開しています。  
* [**KOSHIAN 画像保存ボタン**](https://github.com/akoya-tomo/koshian_image_save_button#-koshian-画像保存ボタン) － 画像（動画）ファイル名の横に保存ボタンを追加  
　  
## <sub><img src="images/userscript_icon_48.png"></sub> ふたば支援ユーザースクリプト
ふたば☆ちゃんねるの閲覧を支援するユーザースクリプトです。  
ユーザースクリプトが動作する環境なら一部を除いてブラウザやアドオンに関わらず使用できます。  
#### KOSHIAN リロード拡張（改）専用
* [**futaba auto reloader K**](https://greasyfork.org/ja/scripts/36235-futaba-auto-reloader-k) \(GreasyFork\) - スレを自動更新し、新着レス数やスレ消滅をタブに表示  
#### 汎用（一部のアドオンを除く）
* [**futaba thread highlighter K**](https://greasyfork.org/ja/scripts/36639-futaba-thread-highlighter-k) \(GreasyFork\) - カタログで検索ワードや既読スレをピックアップ  
* [**futaba form image previewer**](https://greasyfork.org/ja/scripts/36659-futaba-form-image-previewer) \(GreasyFork\) - 返信フォームに添付ファイルのプレビューとドロップエリアとクリアボタンを追加  
* [**futaba catalog NG**](https://greasyfork.org/ja/scripts/37565-futaba-catalog-ng) \(GreasyFork\) - カタログにNGワードやNG画像機能を追加  
* [**futaba move to catalog**](https://greasyfork.org/ja/scripts/36988-futaba-move-to-catalog) \(GreasyFork\) - ダブルクリックでスレとカタログ間を移動  
* [**futaba favicon changer**](https://greasyfork.org/ja/scripts/39342-futaba-favicon-changer) \(GreasyFork\) - ファビコンをスレ画像に変更  
* [**futaba quick post**](https://greasyfork.org/ja/scripts/38262-futaba-quick-post) \(GreasyFork\) - shift + enterキーでレス送信    
#### ふたクロ専用
* [**futaba new res counter**](https://greasyfork.org/ja/scripts/37021-futaba-new-res-counter) \(GreasyFork\)　- LIVE中のタブに新着レス数やスレ消滅を表示  
#### KOSHIAN暫定対応
* [~~futaba lightbox~~](https://github.com/akoya-tomo/futaba_lightbox#%E3%81%AA%E3%81%AB%E3%82%B3%E3%83%AC)　- ふたば☆ちゃんねるの画像をギャラリー風に表示  
  - オリジナル版の[**futaba lightbox**](https://github.com/himuro-majika/futaba_lightbox)がv1.2.6でKOSHIANでも動作するようになったのでこちらをご利用ください。  
　 
## 注意事項
* 2018年3月31日以前にインストールされたKOSHIAN改変版はアドオンの自動更新が有効になっていない場合があります。最新バージョンに自動更新されていない場合はお手数ですが手動で最新バージョンを上書きでインストールして下さい。（設定は残るので再設定は不要です）  
* KOSHIANの開発者である[Pachira](https://addons.mozilla.org/ja/firefox/user/anonymous-a0bba9187b568f98732d22d51c5955a6/)氏はこの改変には全く関与しておりません。 全く関係ない人物が勝手に改変しています。Pachira氏がimgのKOSHIANスレでオリジナル版の開発の中断を宣言した際の「複製･改造もOK」とのお言葉に甘えて改変を行っています。  
* GitHub上にオリジナル版のリポジトリが無く、またオリジナル版との混同を避けるため、改変したアドオンには区別がつくように名称に「改」「kai」を付けています。  
  
## 更新履歴  
右のサイドバーに最終更新日の降順で各ソフトが記載されているので更新内容はリンク先をご確認ください。  
全体の更新内容の確認にはTwitterの[モーメント](https://twitter.com/i/moments/955157488122253312)でまとめているのでご利用ください。  
　 
## お問い合わせ
[Twitter](https://twitter.com/akoya_tomo/)または各リポジトリのIssuesからお気軽にどうぞ。  
* **赤福Extendedと併用できないふたば閲覧支援ツール（対象は[こちら](https://github.com/akoya-tomo/futaba_auto_reloader_K/wiki/赤福Extended版との併用について#動作しないもの)）については開発を終了しました。**  
  （不具合などの対応は継続していますのでお問い合わせください）  
