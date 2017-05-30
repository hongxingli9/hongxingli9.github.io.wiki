## 创建Symbol
```javascript
let firstName = Symbol();
let person = {};

person[firstName] = "Nicolas";
console.log(person[firstName]);
```
Symbol 函数也会接收一个参数作为自己的描述
```javascript
let firstName = Symbol("first name");
let person = {};

person[firstName] = "Nicolas";
console.log("first name" in person);  //false
console.log(person[firstName]);   //"Nicolas"
console.log(firstName);   //"Symbol(first name)"
```