# 変数・定数の宣言
## let
letで宣言した変数は、再度宣言（値の更新）はできない
```
let name = "kate";
console.log(name); //実行結果: kate
let name = "Jhon";
console.log(name); //実行結果 : エラー"Identifier 'name' has already been declared."
```
宣言文を用いなければ、値の更新ができる。
```
let name = "kate";
console.log(name);//実行結果: kate
name = "Jhon";
console.log(name); //実行結果 : Jhon
```
varはスコープを持たないが、letはブロックスコープを作る。
```
var x = 0;
console.log(x); // 0

if(true){
    let x = 1;
    console.log(x); // 1
};

console.log(x); // 0

// letはブロックスコープを持つため、if文の内側のxと外側のxは、区別される
```
## const
定数を宣言する方法。定数は値を更新することができない。予期せぬ更新を防ぐことができ、より安全なコードを書くことができる。
```
const name = "kate";
console.log(name); //実行結果: kate
name = "Jhon";
console.log(name); //実行結果 : エラー"Assignment to constant variable."
```