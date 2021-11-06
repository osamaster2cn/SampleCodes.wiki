# 基本
```
/**
 * constの特徴
 * 再代入できない、再定義できない。
 * 厳密のためほぼほぼこれを使う
*/

const constNumber = 100;
// const constNumber = 100;

const obj = {
   foo: 123
};

console.log(obj.foo);

obj.foo = 456;

console.log(obj.foo);

/**
 * letの特徴
 * 再代入できる、再定義できない。
 * constでどうしようもならない場合に使用
*/

let letNumber = 100;
letNumber = 200;

console.log("ok")
console.log(letNumber)

/**
 * varの特徴
 * 再代入できる、再定義できる。
 * 使ったら負け。バグの温床。
*/

var varNumber = 100;
varNumber = 200;
var varNumber = 300;

console.log("ok")
console.log(varNumber)
```