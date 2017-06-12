## Promise的基础
promise是异步操作结果的占位符。

### promise的生命周期
每个promise的生命周期从一开都会处于一个短暂的挂起(pending)状态，表示异步操作仍未完成。即挂起的promise被认定是未定的(unsettled)。一旦异步操作完成，promise就会被认为是已定(settled)的并处于下面两种状态之一：
1. fulfilled: promise的异步操作已完成。
2. rejected: promise的异步操作未完成，可能是发生了错误或其他原因。