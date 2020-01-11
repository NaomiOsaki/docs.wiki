# プロパティ

## プロパティとは

名前と値がペアになっているデータ。文字や数字だけでなく配列を値に持つこともある。

## 記述法
```
var info = { 
    name : '田中　太郎',                            --- text
    age : 30,                                       --- number
    japan: true,                                    --- boolean
    hobby: ['読書', 'ウォーキング', 音楽''],        --- array
    getName: function() { console.log(this.name) }  --- function
}
```
プロパティの値に別のオブジェクトを設定して階層構造を持たせることもできる。<br>
この例では、オブジェクトの中にある「hobby」プロパティの中で、さらに「book / music」というプロパティを作成している。
```
var info = {
    name : '田中　太郎',
    age : 30,
    hobby: {
        book: 'Sample Book',
        music: 'myMusic Song'
    },
}
```
## プロパティにアクセスする方法
ドット演算子(「.」)を使う方法とブラケット記述法([])がある。
### ドット演算子
```
var info = {
    name : '田中　太郎',
    age : 30
}
 
console.log(info.name + ', ' + info.age);

実行結果 : 田中　太郎, 30
```
### ブラケット記述法
```
var info = {
    name : '田中　太郎',
    age : 30
}
 
console.log(info['name'] + ', ' + info['age']);

実行結果 : 田中　太郎, 30
```
## プロパティの追加
プロパティは追加することができ、ドット演算子(「.」)またはブラケット記述法([])を用いる。
```
var info = {
    name : '田中　太郎',
}
 
info.age = 30;
info['add'] = "東京千代田区";
 
console.log(info);

実行結果 : {name: "田中　太郎", age: 30, add: "東京千代田区"}
```
## プロパティの削除
delete演算子を使ってプロパティを削除できる。
```
var info = {
    name : '田中　太郎',
    age : 30,
    add : "東京千代田区"
}
 
delete info.add;
 
console.log(info);

実行結果 : {name: "田中　太郎", age: 30}
```
## プロパティの存在の確認
指定したプロパティが存在しているかどうか確認するには、undefinedと比較するかin演算子を使う方法がある。
### undefinedと比較
JavaScriptでは存在しないプロパティにアクセスした場合、undefinedを返す。
```
var info = {
    name : '田中　太郎',
    age : 30,
}
 
if (info.add == undefined) {
    console.log('プロパティaddは存在しません');
}

実行結果 : プロパティaddは存在しません
```
### in演算子
in演算子は、指定したオブジェクトに指定したプロパティが存在するならtrueを返す。
```
var info = {
    name : '田中　太郎',
    age : 30,
}
 
if (!('add' in info)) {
    console.log('プロパティaddは存在しません');
}

実行結果 : プロパティaddは存在しません
```

続き
https://www.sejuku.net/blog/61326


