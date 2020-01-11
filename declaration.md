# 変数・定数の宣言
## let
letで宣言した変数は、再度宣言することはできない
```
let name = "kate";
console.log(name); //実行結果: kate
let name = "Jhon";
console.log(name); //実行結果 : エラー"Identifier 'name' has already been declared."
```
宣言方法を用いなければ、再度宣言することができる。
varを用いているが省略している、という位置づけ？
```
let name = "kate";
console.log(name);//実行結果: kate
name = "Jhon";
console.log(name); //実行結果 : Jhon
```
## const
定数を宣言する方法。定数は値を更新することができない。
```
const name = "kate";
console.log(name); //実行結果: kate
name = "Jhon";
console.log(name); //実行結果 : エラー"Assignment to constant variable."
```