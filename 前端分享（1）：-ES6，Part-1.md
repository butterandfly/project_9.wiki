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
(function() {

})()
```