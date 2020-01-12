# new演算子
ユーザー定義のオブジェクトを生成するには、2 つのステップが必要。

1. 関数を記述して、オブジェクトの型を定義する。
1. new 演算子を使用して、オブジェクトのインスタンスを生成する。
```
var myFunc = function(){
　　　　this.prop1 = 'bar';
　　　　this.prop2 = 'foo';
　　　　this.method = function(){
　　　　　　　　return this.prop1 + this.prop2;
　　　　}
}

var obj1 = new myFunc();

console.log(obj1.method()); // barfoo
```

newを使わないとエラーになる。
```
var myFunc = function(){
　　　　this.prop1 = 'bar';
　　　　this.prop2 = 'foo';
　　　　this.method = function(){
　　　　　　　　return this.prop1 + this.prop2;
　　　　}
}

var obj2 = myFunc();

console.log(obj2.method()); // エラー Cannot read property 'method' of undefined.
```
