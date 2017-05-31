Symbol是ECMAScript 6 新引入的基本类型，对象可以使用Symbol来创建私有成员。

## 创建Symbol
```javascript
let firstName = Symbol();
let person = {};

person[firstName] = "Nicolas";
console.log(person[firstName]);
```
>由于Symbols是基本类型，调用 new Symbol()会抛出错误

Symbol 函数也会接收一个参数作为自己的描述
```javascript
let firstName = Symbol("first name");
let person = {};

person[firstName] = "Nicolas";
console.log("first name" in person);  //false
console.log(person[firstName]);   //"Nicolas"
console.log(firstName);   //"Symbol(first name)"
```

>可以使用typeof操作符检查变量是否包含symbol
```javascript
let symbol = Symbol("test symbol");
console.log(typeof symbol);  //"symbol"
```

## 共享Symbol
使用Symbol.for()方法生成可以共享的Symbol,调用该方法首次会先检查是否存在某key的symbol, 有则返回，无则生成该key的symbol.
```javascript
let uid = Symbol.for("uid");
let object = {};

object[uid] = "12345";

console.log(object[uid]);  //"12345"
console.log(uid);  //"symbol
```

## Symbol 类型转换
Symbols cannot be coerced into strings or numbers so that they cannot accidentally be used as properties that would otherwise be excepted to behave as symbols.

```javascript
let uid = Symbol.for("uid"),
    descript = uid + "";  //error. concatenate the symbol directly with a string, an error will be thrown;
                          //similarly, you cannot coerce a symbol to a number.
```


