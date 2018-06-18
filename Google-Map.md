## Google Map仕様変更について

■Google MAP新料金体系変更による注意事項メモ<br>
・APIキー無しのGoogleマップ表示も6月11日以降はサポートされなくなり、現在、表示されていたとしても、エラー表示になってしまう<br>
・「Google Cloud Platform」でAPIキーを設定していても請求先アカウントとプロジェクト(APIキー)を紐づけていないと表示されなくなる可能性あり<br>
・Google Mapの埋め込み機能を利用する場合はAPIキーは不要<br>
・１日あたり地図の生成回数が 25,000回以上で90日連続以上の連続した場合に Googleから課金の連絡がある<br>
https://nendeb.com/276<br>
<br>
■対応の有無<br>
・現在、AGAはGoogleMapAPIキーで設定してある。<br>
・無料プランのため、請求先アカウントと紐づけないの必要なし。<br>
・現在使用しているAPIキーの制限がされていないため、Google Mapの修正対応が必要かどうかの確認お願いします。<br>
<br>
■対応手順<br>
1. Google Maps API Google Developersにて、 APIキー取得<br>
https://developers.google.com/maps/web/<br>
2. 「認証情報」の設定<br>
APIキーの利用制限 > アプリケーションの制限 > HTTP リファラー （ウェブサイト）<br>
※APIキーがわかるとだれでもつかえてしまうので制限<br>
※複数設定不可のため、テストと本番でAPIキーを変える必要あり<br>
入力例：）<br>
スキン本番   　   ⇒　https://www.agaskin.net/*<br>
スキンテスト      ⇒　https://dev.agaskin.net/*<br>
スキン本番L用    ⇒　https://www.agaskin.info/*<br>
スキンテストL用 ⇒　https://dev.agaskin.info/*<br>
<br>
ナビ本番   　   ⇒　https://www.aganavi.jp/*<br>
ナビテスト      ⇒　https://dev.aganavi.jp/*<br>
ナビ本番L用    ⇒　https://www.aganavi.info/*<br>
ナビテストL用 ⇒　https://dev.aganavi.info/*<br>
<br>
3. ページの修正<br>
APIキーがテストと本番で異なるのでグローバル関数等を用いる以下参考<br>
AdDisplaySwitch_functions.php　など
```
<?php
  function testmap($testmap) {
    if ($testmap == "test") {
      echo 'XXXXXXXXXXXXXXXXXXXXXXXXXX';
    }
  }
?>
```
```
<script src="https://maps.googleapis.com/maps/api/js?key=<?php testmap('test'); ?>&language=ja" type="text/javascript"></script>
```
※「?sensor=false」は不要になったので削除<br>
<br>
■Google Maps JavaScript API の使用制限メモ<br>
> プロジェクトへの課金を有効にしない限り、1 日の無料のマップロード数上限は 25,000 回に制限されています。プロジェクトで課金を有効にすると、標準の Google Maps JavaScript API で 1 日に 100,000 回のマップロードが可能になります。課金を有効にして 1 日の割り当てを引き上げない限り、ウェブサイトの 1 日のマップロード回数が 25,000 回を超えると、その日の終わりまで API が機能しなくなります。<br>
<br>
https://developers.google.com/maps/documentation/javascript/usage?hl=ja<br>
<br>
・課金を有効にする場合<br>
プロジェクトを選択 > 課金プロファイルの設定や選択を行う > プロジェクトの課金を有効にする<br>
<br>
・プロジェクトを作成すると、トラフィックを確認することができる<br>
Google Developers Console<br>
https://console.developers.google.com/project<br>