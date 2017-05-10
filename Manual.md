## 1.導入

まず、relesesのタブをクリックして、そこからAbnormalDamage.zipをダウンロードします。(解凍も行って下さい)

そして解凍したフォルダ内にあるdrop_AbnormalDamage.jsを拡張版のフォルダ内にあるscriptフォルダ内にコピーします。

<img src="http://i.imgur.com/1KDsAAi.png" width="400px">

その後、拡張版を起動します。


* メモリに余裕がある方へ

航海日誌拡張版についているlogbook.exeは割り振られているメモリの量が少ないため、処理にかなり時間がかかってしまいます。

そこで、メモリに余裕があるなら[【赤仮】航海日誌拡張版](https://github.com/noratako5/logbook)をダウンロードした際についているメモリ拡張版に置き換えることをおすすめします。

## 2.オプション機能

* 最初起動した際のドロップ報告書のイメージ

<img src="http://i.imgur.com/sSanGbH.png" width="400px">


最初起動してドロップ報告書を開いた際、動作イメージとは違って「？」の表示が出ていますが、これは初期設定によるものです。

ここからオプションを弄っていくことにより、動作イメージ通りの出力をさせることが出来ます。

### オプションの場所について

オプションはダウンロードしてきたdrop_AbnormalDamage.jsを弄る**のではなく**、scriptフォルダ内に自動生成されたsetting_AbnormalDamage.jsonを弄くります。


* setting_AbnormalDamage.jsonの中身

<img src="http://i.imgur.com/bk77RUK.png" width="600px">

色々と文字が並んでいますが、配列の中身を変えたり、falseをtrueに変えたりすることで様々な指定ができます。

### オプションの変え方

**ポイント**
* drop_AbnormalDamage.js自体は弄くらない

全てsetting_AbnormalDamage.jsonから行って下さい。

※自動更新かかった際に設定が全て飛ぶため

入力形式はJSONと同一です。JSONの書き方についてはWebで調べてもらえればたくさん出てくると思います。

オプション一覧は[こちら](https://github.com/Nishisonic/AbnormalDamage/wiki/Option)

変更した後は保存、そして拡張版の[ドロップ報告書]→[操作]→[データベースの再読み込み]をクリックして反映させて下さい。

これで終わりです。