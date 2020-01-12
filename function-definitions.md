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
プログラミングでは上記のような自分自身を実行させたりするものを『再帰的処理』と呼ばれる場合がある。
## 引用元
- https://code-graffiti.com/functions-literal-in-javascript/
- https://wp-p.info/tpl_rep.php?cat=js-intermediate&fl=r10