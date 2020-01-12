# 関数の定義
主に以下3つの方法がある。
- 関数宣言（function命令）
- 関数リテラル（関数式）
- 関数コンストラクタ --> あまり使われない

## 関数リテラル（関数式）
- 関数を文字列や数値と同じように変数に代入したり、関数の引数として渡す、戻り値として返すといった扱いをする方法。
- 関数名を宣言しないことから、無名関数、匿名関数とも呼ばれる。

関数宣言で書かれたコード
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

// returnで戻り値を返しているのでbreakは不要。
```
関数リテラルで書き換えた場合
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
```

## 引用元
https://code-graffiti.com/functions-literal-in-javascript/