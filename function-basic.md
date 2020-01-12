# 関数の基本
- 関数とは、同じ処理をまとめて定義し、何度も使い回しができるかたちにしたもの。
- 都度、処理を書くかわりに、その関数を呼び出すというかたちで置き換える。プログラムがすっきりスマートになる。
- 処理の部分に共通の変更点が生じた際にも、変更が一箇所で済むというメリットもある。
## 関数宣言
- 以下はsampleという名前をつけた関数の宣言。
- 関数名は自分で決めてよいが（ユーザー定義関数）、処理の内容がわかる名前をつけること。
- 関数の名前を記述せず、function(引数)とする書き方は、関数リテラル、無名関数、匿名関数と呼ばれる。
```
function sample() {
 
    //ここに処理を書いていく
 
}
```
### 引数を持たせる
```
function sample(引数名1, 引数名2,...) {
 
    //ここに処理を書いていく
 
}
```
## 変数だけの記述に関数を使うとどうなるか
```
<!DOCTYPE html>
<html lang = "ja">
  <head>
    <meta charset = "utf-8">
    <title>JavaScriptの練習</title>
  </head>
  <body>
    <script>
      const money = "○○○○"; // 「1000」や「5000」などの数値を入れる
      if (money > 5000) {
        document.write("お金持ち");
      } else if (money > 3000) {
        document.write("普通");
      } else {
        document.write("貧乏");
      }
    </script>
  </body>
</html>
```
関数を使わない場合は、処理をしたい分だけ同じプログラムを書かなければならない。
```
<script>
  const money = 10000;
  if (money > 5000) {
    document.write("お金持ち");
  } else if (money > 3000){
    document.write("普通");
  } else {
    document.write("貧乏");
  }
</script> //実行結果 : お金持ち

<script>
  const money = 4000;
  if (money > 5000) {
    document.write("お金持ち");
  } else if (money > 3000){
    document.write("普通");
  } else {
    document.write("貧乏");
  }
</script> // 実行結果 : 普通

<script>
  const money = 2000;
  if (money > 5000) {
    document.write("お金持ち");
  } else if (money > 3000){
    document.write("普通");
  } else {
    document.write("貧乏");
  }
</script>　 // 実行結果 : 貧乏
```
### 共通の処理の部分をまとめて関数として切り出す
```
function judge(money) {
  if (money > 5000) {
    document.write("お金持ち");
  } else if (money > 3000){
    document.write("普通");
  } else {
    document.write("貧乏");
  }
}

judge(10000); // お金持ち
judge(4000); // 普通
judge(2000); // 貧乏
</script>
```
### 返り値returnを使う
- document.writeを使わず、判断結果の文字列を返すことができる。
- resultという変数に、判断結果の文字列「お金持ち」「普通」「貧乏」を代入して、最後にreturnでresultの変数に入っている値を返す
```
<script>
  function judge(money) {
    let result;  
    if (money > 5000) {
      result = "お金持ち";
    } else if (money > 3000){
      result = "普通";
    } else {
      result = "貧乏";
    }
      return result;
    }

judge(10000); // お金持ち
judge(4000);  // 普通
judge(2000);  // 貧乏
</script> 
```

## 引用元
- https://techacademy.jp/magazine/5510#sec1
- https://www.sejuku.net/blog/31671

