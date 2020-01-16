# コールバック関数
- 他の関数に引数として渡される関数。
- イベントハンドラとして多く用いられる。イベントハンドラとはボタンクリック時や通信完了時など、何らかのイベントが発生した際に実行する関数。
## 基本の書き方
以下のサンプルはコールバック関数func1を、func2の引数として渡している。
```
var func1 = function() { // 関数の定義 }
func2(func1);
```
## 同期型と非同期型
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8" />
  <title>sample</title>
</head>
<body>
  <button onclick="sayHello()">あいさつ（同期型コールバック）</button>
  <button onclick="sayHello2()">あいさつ（非同期型コールバック）</button>
  <script language="javascript" type="text/javascript">

  // 同期型コールバック

  // コールバックで呼ばれる関数
  function funcPrint(name) {
    console.log("こんにちは！", name, "さん");
  }

  // コールバックを呼ぶ関数
  function hello(name, callback) {
    callback(name);
  }

  // ボタンを押した時に呼ばれる関数
  function sayHello() {
    hello('煌木 太郎', funcPrint);
  }

  // 非同期型コールバック

  var funcPrint2 = function (response) {
    // コールバックで呼ばれる関数
    var data = this.response;
    console.log("こんにちは！", data.name, "さん");
  }

  // ボタンを押した時に呼ばれる関数
  function sayHello2() {
    var request = new XMLHttpRequest();
    request.open('GET', 'https://jsonplaceholder.typicode.com/users/1', true);
    request.responseType = 'json';
    // コールバックを呼ぶ関数
    // レスポンスが返って来た時にfuncPrint2が実行される。
    request.addEventListener('load', funcPrint2);
    request.send();
  }
  </script>
</body>
</html>
```

## 引用元
https://techacademy.jp/magazine/21421