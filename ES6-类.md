## 类声明
```javascript
//class 关键字和紧随其后的命名
class PersonClass {
  //等效于PersonClass的构造函数
  constructor(name) {
    this.name = name;
  }
  //看起来和对象字面量的简写方式类似，不过它们之间不用逗号分隔
  //等效于PersonClass.prototype.sayName
  sayName() {
    console.log(this.name);
  }
}
let person = new PersonClass("Nicolas");
person.sayName();  //"Nicolas"

console.log(person instanceof PersonClass);  //true
console.log(person instanceof Object);       //true
console.log(typeof PersonClass);             //"function"
console.log(typeof PersonClass.prototype.sayName);  //"function"
```
有意思的是，类的声明只是上面例子中自定义类型的语法糖。PersonClass声明实践上创建了一个行为和constructor方法相同的构造函数。
### 为何使用类声明
1. 类声明和函数定义不同，不会被提升。类似与let(TDZ)
2. 类声明的代码自动运行在严格模式下，而且没有办法手动切换回非严格模式
3. 所有的方法都是不可枚举的，这和自定义类型相比是个显著的差异
4. 所有的方法都不能用new来调用，因为它们内部没有[[constrctor]]方法
5. 不使用new调用构造函数会抛出错误
6. 试图在方法内部重写类名的行为会抛出错误
> 在类内部，类名被视为由const声明的常量，这意味着只能在类外部才能对类名进行重写。

### 一个基本的类表达式
```javascript
let PersonClass = class {

    // 等效于 PersonType 构造函数
    constructor(name) {
        this.name = name;
    }

    // 等效于 PersonType.prototype.sayName
    sayName() {
        console.log(this.name);
    }
};
```
### 具名类表达式
```javascript
let PersonClass = class PersonClass2 {

    // 等效于 PersonType 构造函数
    constructor(name) {
        this.name = name;
    }

    // 等效于 PersonType.prototype.sayName
    sayName() {
        console.log(this.name);
    }
};
```
类表达式被命名为PersonClass2，该标识符只存在与定义的类内部。在类外部使用typeof PersonClass2为"undefined"是因为不存在任何PersonClass2的绑定。

## 作为一等公民的类
类可以作为函数的参数
类表达式的另一个有趣的使用方式是通过立即调用类构造函数来创建单例。
```javascript
let person = new class {
  constructor(name) {
    this.name = name;
  }
  sayName() {
    console.log(this.name);
  }
}("Nicolas");
```

## 访问器属性
```javascript
class CustomHTMLElement {
  constructor(element) {
    this.element = element;
  }

  get html() {
    return this.element.innerHTML;
  }

  set html(value) {
    this.element.innerHTML = value;
  }
}

var descriptor = Object.getOwnPropertyDescriptor(CustomHTMLElement.prototype, "html");
console.log("get" in descriptor);  //true
console.log("set in descriptor);   //true
console.log(descriptor.enumerable);  //false
```


