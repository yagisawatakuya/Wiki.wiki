#### Google Map仕様変更について（2018/06）

■ Google MAP新料金体系変更による注意事項メモ<br>
・APIキー無しのGoogleマップ表示も6月11日以降はサポートされなくなり、現在、表示されていたとしても、エラー表示になってしまう<br>
・「Google Cloud Platform」でAPIキーを設定していても請求先アカウントとプロジェクト(APIキー)を紐づけていないと表示されなくなる可能性あり<br>
・Google Mapの埋め込み機能を利用する場合はAPIキーは不要<br>
https://nendeb.com/276<br>
<br>
■ 対応の有無<br>
・現在、AGAはGoogleMapAPIキーで設定してある。<br>
・無料プランのため、請求先アカウントと紐づけない必要なし。<br>
・現在使用しているAPIキーの制限がされていないため、Google Mapの修正対応が必要かどうかの確認お願いします。<br>
<br>
■ 対応手順<br>
1. Google Maps API Google Developersにて、 APIキー取得<br>
https://developers.google.com/maps/web/<br>
2. 「認証情報」の設定<br>
APIキーの利用制限 > アプリケーションの制限 > HTTP リファラー （ウェブサイト）<br>
※APIキーがわかるとだれでもつかえてしまうので制限<br>
※複数設定不可のため、テストと本番でAPIキーを変える必要あり<br>
<br>
3. ページの修正<br>
```
body {
  -webkit-text-size-adjust: 100%;
}
<script src="https://maps.googleapis.com/maps/api/js?key=XXXXXXXXXXXXXXXXXXXXXXXXXX&language=ja" type="text/javascript"></script>
```
```
<script src="https://maps.googleapis.com/maps/api/js?key=XXXXXXXXXXXXXXXXXXXXXXXXXX&language=ja" type="text/javascript"></script>
```
※「?sensor=false」は不要になったので削除<br>
<br>

#### 管理画面
Google Developers Console<br>
https://console.developers.google.com/project<br>


#### 追記
> [追記]……Googleは、Google Maps Platformの提供開始日を、6月11日から7月16日に延期した。これに伴い、新プランの価格の適用およびStandard PlanユーザーのGoogle Maps Platformへの移行も、7月16日になる。

https://internet.watch.impress.co.jp/docs/special/1124760.html