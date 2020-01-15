# 関数の定義
主に以下3つの方法がある。
- 関数宣言（function命令）
- 関数リテラル（関数式）
- 関数コンストラクタ --> あまり使われない

## 関数リテラル（関数式）
- 関数を文字列や数値と同じように変数に代入したり、関数の引数として渡す、戻り値として返すといった扱いをする方法。
- 関数名を宣言しないことから、無名関数、匿名関数とも呼ばれる。

### 関数宣言で書かれたコード
```
function learnProgramming(lang, name) {
    switch(lang) {
        case 'JavaScript':
            return name + 'は今まさにJavaScriptをここで勉強しています。';
        case 'Python':
            return name + 'はPythonをこのサイトの別のところで勉強しています。';
        case 'Ruby':
            return name + 'はRubyを本で勉強しています。';
        default:
            return name + 'は他のプログラミングを勉強しているのでしょう。';
    }
}

console.log(learnProgramming('JavaScript', '一郎'));
console.log(learnProgramming('Python', '二郎'));
console.log(learnProgramming('Ruby', '三郎'));
console.log(learnProgramming('HTML', '末吉'));

// returnで戻り値を返しているのでbreakは不要
// function {}の後にセミコロンは不要
```
### 関数リテラルで書き換えた記述
```
var learnProgramming = function(lang, name) {
    switch(lang) {
        case 'JavaScript':
            return name + 'は今まさにJavaScriptをここで勉強しています。';
        case 'Python':
            return name + 'はPythonをこのサイトの別のところで勉強しています。';
        case 'Ruby':
            return name + 'はRubyを本で勉強しています。';
        default:
            return name + 'は他のプログラミングを勉強しているのでしょう。';
    }
};

console.log(learnProgramming('JavaScript', '一郎'));
console.log(learnProgramming('Python', '二郎'));
console.log(learnProgramming('Ruby', '三郎'));
console.log(learnProgramming('HTML', '末吉'));

// function {}の後にセミコロンが必要
```
### 関数式に名前をつけることもできる
```
var hoge = function hoge2(){
    console.log("hoge");
};
```
関数『hoge』と関数『hoge2』が存在しているが、関数『hoge2』はローカルの関数のため外からは実行できない。
```
var hoge = function hoge2(){
    console.log("hoge");
};
hoge(); // これは実行できます。
hoge2(); // これはエラーです。
```
メリットとしては、関数式が実行される前に自分自身を実行できるというトリッキーな動きをさせることができる。
```
var x = 0; // グローバル変数『x』に『0』を代入します。
var hoge = function hoge2(){
    console.log("hoge");
    if(x === 0){ // グローバル変数『x』が『0』の時のみ実行させます。つまり一回だけ処理させます。
        ++x; // グローバル変数『x』に『1』を足します。
        hoge2(); // 自分自身を実行します。
    }
};
hoge();
```
## 関数を値として扱う
関数を値として扱うには後ろのカッコをつけずに書く。add(1, 2)ではなく、単にadd。
```
// 自分で定義する関数
function add(a, b) {
  return a + b;
}

// 定義した関数を変数に入れる
const addFunc = add; // カッコはつけない！

// JavaScriptに標準でついてる関数でもできる
const myMax = Math.max; // max関数をmyMaxという変数に入れる

// 呼び出してみる
console.log(add(1, 2), addFunc(1, 2)); // どっちも3になる
console.log(Math.max(1, 2), myMax(1, 2)); // どっちも2
```
プログラミングでは上記のような自分自身を実行させたりするものを『再帰的処理』と呼ぶ場合がある。
## 引用元
- https://code-graffiti.com/functions-literal-in-javascript/
- https://wp-p.info/tpl_rep.php?cat=js-intermediate&fl=r10
- https://sbfl.net/blog/2019/02/08/javascript-callback-func/