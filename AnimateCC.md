### チュートリアル
https://helpx.adobe.com/jp/animate/tutorials.html

### シンボル化
```
修正 > シンボルに変換
ムービークリップなどに変更化
```

### アクション追加
```
タイムライン上にキーフレーム追加 > アクション > javascript記述
```

### プロパティ
```
プロパティ名を指定して、それにたいしてjavascriptを実行などする
```

### プレビュー
```
制御 > プレビュー
```

### アニメーション
```
タイムライン選択 > モーショントゥーイン >　キーフレーム
```

### フェード
```
要素選択 >　カラー効果 > アルファ 
```

### javascript
メモ
```
// タイムライン再生
exportRoot.play();
// タイムライン停止
exportRoot.stop();
// フレームアクション再生
gotoAndplay();
// フレームアクション停止
gotoAndStop();
```
再生・停止制御
```
var startButton = document.getElementById('start_button');
var stopButton= document.getElementById('stop_button');
var gotoAndPlayButton = document.getElementById('goto_and_play_button');
 
exportRoot.stop();
startButton.addEventListener('click', function(){
    exportRoot.play();
});
stopButton.addEventListener('click', function(){
    exportRoot.stop();
});
gotoAndPlayButton.addEventListener('click', function(){
    exportRoot.gotoAndPlay(1);
});
```

押したキーのキーコードを取得
```
document.onkeydown = function(e) {
    var keyCode = false;
 
    if (e) event = e;
 
    if (event) {
        if (event.keyCode) {
            keyCode = event.keyCode;
        } else if (event.which) {
            keyCode = event.which;
        }
    }
 
    alert(keyCode);
};
```