## Promise的基础
promise是异步操作结果的占位符。

### promise的生命周期
每个promise的生命周期从一开都会处于一个短暂的挂起(pending)状态，表示异步操作仍未完成。即挂起的promise被认定是未定的(unsettled)。一旦异步操作完成，promise就会被认为是已定(settled)的并处于下面两种状态之一：
1. fulfilled: promise的异步操作已完成。
2. rejected: promise的异步操作未完成，可能是发生了错误或其他原因。
所有的promise都包含then()方法并接受两个参数，第一个参数是fulfilled状态下调用的函数，任何异步操作的有关的额外数据都会传给它。第二个参数是rejected状态下调用的函数，它会被传入任何与操作未完成有关的的数据。
> 以该种方式实现then()方法的对象被称为thenable.所有的promise都是thenable，但不是所有的thenable都是promise。

then()中的两个参数是可选的，所以可以同时对fulfilled和rejected或对其一进行监听。
```javascript
let promise = readFile("example.txt");
promise.then(function(content) {
  //fulfillment
  console.log(content);
}, function(err) {
  //rejection
  console.error(err.message);
});
promise.then(function(content) {
  //fulfillment
  console.log(content);
});
promise.then(null, function(err) {
  //rejection
  console.error(err.message);
})
```
promise也包含一个catch()方法，它的行为等效于只传递rejection处理。
```javascript
promise.catch(function(err) {
  console.error(err.message);
});
// 等效于
promise.then(null, function(err) {
  console.error(err.message);
});
```
A fulfillment or rejection handler will still be executed even if it is added to the job queue after the promise is already settled.
```javascript
let promise = readFile("example.txt");

// 原始的 fulfillment 处理
promise.then(function(contents) {
    console.log(contents);

    // 新添加的处理
    promise.then(function(contents) {
        console.log(contents);
    });
});
```
### 创建未定的promise
promise由Promise的构造函数创建，该函数接收一个参数:包含初始化promise代码的执行函数。执行函数接收两个参数：resolve()和reject()。resolve()在执行函数成功运行后发出信号表示该promise已经可用。而reject()函数代表该执行函数运行失败。
```javascript
let fs = require("fs");
function readFile(filename) {
  return new Promise(function(resolve, reject) {
    fs.readFile(filename, {encoding: "utf8"}, function(err, contents) {
      if (err) {
        reject(err);
        return;
      }
      resolve(contents);
    });
  });
}
let promise = readFile("example.txt");
promise.then(function(content) {
  console.log(content);
}, function(err) {
  console.error(err.message);
});

```