[赤福Extended版](https://toshiakisp.github.io/akahuku-firefox-sp/)と併用可能なKOSHIAN改アドオンやふたば支援スクリプトは以下の通りです。  
\(動作確認環境： Windows10 April 2018 Update + Firefox 63.0.1 + 赤福Extended 6.0a2\)  
* (18/11/15追加） mayやレイアウト板などで「フォームを固定」オプションを有効にすると返信フォームが表示されない問題が発生しています。  
  [KOSHIAN 返信フォームを固定 改](https://github.com/akoya-tomo/koshian_float_form_kai/)をインストールして赤福Extendedのフォームと表示位置をずらすことでとりあえず返信フォームを固定して表示することができます。  
  - 引用操作でスクロールするのを抑止するため、赤福Extendedの「フォームを固定」オプションは有効のままにしてください。  

## 動作確認できたもの  
一部動作に制限があるアドオン・スクリプトがあるので、以下の説明をご確認ください。  　 
* [**KOSHIAN カタログの画像をポップアップで表示 改**](https://github.com/akoya-tomo/koshian_image_popuper_kai/)  
  カタログの画像ポップアップで動画再生したいときに。
  - 赤福のオプション「カタログ1 → ズーム」は無効にすること。  
  - ~~KOSHIAN改の「ポップアップのリンクを有効」オプションは無効を推奨。~~  
    v1.5.4から既に開いているスレをポップアップのリンクから開いても同じタブに移動するようになりました。  
* [**KOSHIAN delフォームをポップアップで開く 改**](https://github.com/akoya-tomo/koshian_del_kai/)  
  カタログから直接del送信したいときに。  
  - ~~カタログのdelフォームを開くときは、レス数を右クリックしてdelフォームを開いてください。~~  
    - v2.0.6から赤福Extendedのカタログのズームからdelフォームを開けるようになりました。  
    - KOSHIAN カタログの画像をポップアップで表示 改v1.5.3からリンクを無効にしたポップアップの上からdelフォームが開けるようになりました。  
  - ~~赤福のオプション「リンク → delフォームをインラインで開く」を有効にすること。~~  
    v2.0.5から赤福Extendedのリロードに対応しました。
* [**KOSHIAN NG 改**](https://github.com/akoya-tomo/koshian_ng_kai/)  
  レス送信モードでレスをNGにして非表示にしたいときに。
* [**KOSHIAN 画像保存ボタン**](https://github.com/akoya-tomo/koshian_image_save_button/)  
  ボタンをクリックでファイル保存ダイアログを開きたいときに。
* [**futaba thread highlighter K**](https://greasyfork.org/ja/scripts/36639-futaba-thread-highlighter-k) \(GreasyFork\)  
  スレ本文をキーワードで検索してピックアップしたいときに。  
  - ピックアップした既読スレのスタイルを  
    `OPENED_THREAD_MARKER_STYLE = "background-color:#ffcc99"`  
    のように設定してください。  
  - ~~既に開いているスレをピックアップから開くと別のタブに開くので、[Duplicate Tabs Closer](https://addons.mozilla.org/ja/firefox/addon/duplicate-tabs-closer/)などの重複したタブを閉じて既に開いているタブへ移動するアドオンを併用してください。~~  
    rev18からピックアップから開いても同じタブに移動するようになりました。  
* [**futaba catalog NG**](https://greasyfork.org/ja/scripts/37565-futaba-catalog-ng) \(GreasyFork\)  
  カタログでスレの本文や画像でNGにして非表示にしたいときに。  
* [**futaba move to catalog**](https://greasyfork.org/ja/scripts/36988-futaba-move-to-catalog) \(GreasyFork\)  
  レス送信モードのページからダブルクリックでカタログに移動したいときに。  

おまけ

* [**赤餡**](https://github.com/akoya-tomo/akaan/)  
  ちょっとだけおまけ機能を追加します。  

## 動作しないもの
* **futaba auto reloader K**
  - KOSHIAN リロード拡張（改）専用の為[**futaba auto reloader**](https://github.com/himuro-majika/futaba_auto_reloader)をご利用ください。

## 赤福Extended版に実装されていて不要なもの
* **KOSHIAN 返信フォーム拡張 改**
* **KOSHIAN リロード拡張 改**
* **KOSHIAN 引用メニュー 改**
* **KOSHIAN 引用をポップアップで表示 改**
* **KOSHIAN カタログマーカー 改**
* **KOSHIAN 返信フォームを固定 改**
* **KOSHIAN 自動リンク生成 改**
* **futaba quick post**
* **futaba favicon changer**
* \(New\) **futaba form image previewer**  

※**動作しないものと赤福Extended版に実装されていて不要なものについては開発を終了しました。**  
