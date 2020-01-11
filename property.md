# プロパティ

## プロパティとは

- 名前と値がペアになっているデータ。文字や数字だけでなく配列を値に持つこともある。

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
- プロパティの値に別のオブジェクトを設定して階層構造を持たせることもできる。<br>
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

