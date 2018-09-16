[赤福Extended版](https://toshiakisp.github.io/akahuku-firefox-sp/)と併用可能なKOSHIAN改アドオンやふたば支援スクリプトは以下の通りです。  
\(動作確認環境： Windows10 April 2018 Update + Firefox 62.0 + 赤福Extended 6.0a1\)  
## 動作確認できたもの  
一部動作に制限があるアドオンがあるので、以下の説明をご確認ください。  　 
* [**KOSHIAN カタログの画像をポップアップで表示 改**](https://github.com/akoya-tomo/koshian_image_popuper_kai/)  
  カタログの画像ポップアップで動画再生したいときに。
  - 赤福のオプション「カタログ1 → ズーム」は無効にすること。  
  - ~~KOSHIAN改の「ポップアップのリンクを有効」オプションは無効を推奨。~~  
    v1.5.4で既に開いているスレをポップアップのリンクから開いても同じタブに移動するように修正しました。  
* [**KOSHIAN delフォームをポップアップで開く 改**](https://github.com/akoya-tomo/koshian_del_kai/)  
  カタログから直接del送信したいときに。  
  - ~~カタログのdelフォームを開くときは、レス数を右クリックしてdelフォームを開いてください。~~  
    - v2.0.6で赤福Extendedのカタログのズームからdelフォームを開けるようになりました。  
    - KOSHIAN カタログの画像をポップアップで表示 改v1.5.3でリンクを無効にしたポップアップの上からdelフォームが開けるようになりました。  
  - ~~赤福のオプション「リンク → delフォームをインラインで開く」を有効にすること。~~  
    v2.0.5で赤福Extendedのリロードに対応しました。
* [**KOSHIAN NG 改**](https://github.com/akoya-tomo/koshian_ng_kai/)  
  レス送信モードでレスをNGにして非表示にしたいときに。
* [**KOSHIAN 画像保存ボタン**](https://github.com/akoya-tomo/koshian_image_save_button/)  
  ボタンをクリックでファイル保存ダイアログを開きたいときに。
* [**futaba thread highlighter K**](https://greasyfork.org/ja/scripts/36639-futaba-thread-highlighter-k)  
  スレ本文をキーワードで検索してピックアップしたいときに。  
  - 既に開いているスレをピックアップから開くと別のタブに開くので、[Duplicate Tabs Closer](https://addons.mozilla.org/ja/firefox/addon/duplicate-tabs-closer/)などの重複したタブを閉じて既に開いているタブへ移動するアドオンを併用してください。  
* [**futaba catalog NG**](https://greasyfork.org/ja/scripts/37565-futaba-catalog-ng)  
  カタログでスレの本文や画像でNGにして非表示にしたいときに。  
* [**futaba form image previewer**](https://greasyfork.org/ja/scripts/36659-futaba-form-image-previewer)  
  添付ファイルのドロップエリアの設定や添付ファイルの\[クリア\]ボタンを配置したいときに。  
  - 赤福の「フォーム → その他 → 添付ファイルをプレビュー」を無効にすること。  
* [**futaba move to catalog**](https://github.com/akoya-tomo/futaba_move_to_catalog/)  
  レス送信モードのページからダブルクリックでカタログに移動したいときに。  

おまけ

* [**赤餡**](https://github.com/akoya-tomo/akaan/)  
  ちょっとだけおまけ機能を追加します。  

## 動作しないもの
* **KOSHIAN 返信フォーム拡張 改**
  - [貼り付け]ボタン・プレビューは動作しましたが、送信後のページ更新に失敗しました。
* **futaba auto reloader K**
  - KOSHIAN リロード拡張（改）専用の為[**futaba auto reloader**](https://github.com/himuro-majika/futaba_auto_reloader)をご利用ください。

## 赤福Extended版に実装されていて不要なもの
* **KOSHIAN リロード拡張 改**
* **KOSHIAN 引用メニュー 改**
* **KOSHIAN 引用をポップアップで表示 改**
* **KOSHIAN カタログマーカー 改**
* **KOSHIAN 返信フォームを固定 改**
* **KOSHIAN 自動リンク生成 改**
* **futaba quick post**
* **futaba favicon changer**
