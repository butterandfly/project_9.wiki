## ECMAScript 6 ?
即ECMAScript Harmony，ECMAScript的最新版本。

## 开始使用
即使已经有很多浏览器开始实验性地支持ES6，但也还不能直接地把ES6投入到正常的生产环境中。然而，我们可以间接地来：Google Traceur。
### Google Traceur
“Google Traceur”是一个可以把ES6编译成ES5的编译器。它包含下面三种功能：
* 对一段ES6代码文本进行翻译
* 在页面中导入traceur，可实时地使用ES6语法（类似es5-shim）
* 使用traceur命令（node），将使用es6的js文件编译成es5兼容

## 新的变量声明：let
我们先看看let的使用例子：
```
let me = "Iron Man";
```
通过这例子，我们会觉得`let`跟`var`的用法很类似。是的，他们都用于变量声明，唯一的不同在于，他们所声明的变量的作用域有所不同。  
我们先回顾一下`var`：
```javascript
var bruce;
(function() {
  var peter = 'Spider Man';
  bruce = 'Bat Man';
})()

if (typeof peter !== 'undefined') {
  console.log('peter is the ' + peter);
}

console.log('bruce is the ' + bruce);
```
如上面所见，`var`所声明的变量在一个函数内有效，及其作用域是函数级的。但这样，会导致一些问题：
```javascript
// for的情况
for (var i = 0; i < 7; i++) {
  var jieCao_of_liujing = -10000;
}

console.log('i is: ' + i);
console.log('刘婧的节操为：' + jieCao_of_liujing);

// if的情况
if (jieCao_of_liujing < 0) {
  var theQueenOfJieCao = '刘婧';
}
console.log('节操女王是：' + theQueenOfJieCao);
```