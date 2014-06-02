## ECMAScript 6 ?
即ECMAScript Harmony，ECMAScript的下一版本，正式版会在2014年底发布。

## 开始使用
虽然es6还没有正式发布，但不管是浏览器，还是node，都已经实验性地支持es6的新特性。为了演示的方面，下面的例子会用node来运行。  
这里使用的node是最新版的v0.11.13，在运行node的时候需要加上两个参数`--harmony`和`--use_strict`，即：
```
node --harmony --use_strict blablabla.js
```
文章的最后会介绍n和google traceur，两个方便我们使用es6的工具。而在此之前，我们先看看es6的一些新东西。

## 新的变量声明：let
我们先看看let的使用例子：
```
let me = "Iron Man";
```
在这例子中，我们会觉得`let`跟`var`的用法很类似。是的，他们都用于变量声明，唯一的不同在于，他们所声明的变量的作用域有所不同。  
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
`var`所声明的变量在一个函数内有效，即其作用域是函数级的。但这样，会导致一些问题：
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

如上面看到，当在一个for循环，或一个if判断中使用var声明变量后，花括号外依然能访问该变量。但从现代编程的角度来看，这是不合理的。  
`let`就是为了解决这问题。
```javascript
{
  let me = "Iron Man";
  var you = "Sucker";
}

if (typeof me !== 'undefined') {
  console.log('me: ' + me);
}

console.log('you: ' + you);
```

用`let`声明的变量只会在括号块内有效。
所以有了`let`以后，for循环或if判断内的变量声明就能变得很合理了：
```javascript
for (let i = 0; i < 7; i++) {
  let champion = "Spurs"
}

if (typeof i !== 'undefined') {
  console.log('i: ' + i);
}

if (typeof i !== 'undefined') {
  console.log('the champion is: ' + champion);
}

console.log('Bye..');
```

## 常量声明：const
`const`与`let`很类似，都是变量声明，作用域都是在一个括号块({})内。不同的是const声明只读变量，即声明后变量的值不能修改。
```javascript
const PI = 3.14;
PI = 3;
// 会报错
```

## n 
“n”是一个node版本管理器，可以直接从npm安装。[点击进入github页](https://github.com/visionmedia/n)。  
越是新版本的node对es6的支持越好。

## Google Traceur
“Google Traceur”是一个可以把ES6编译成ES5的编译器。[点击进入github页](https://github.com/google/traceur-compiler)。  
它包含下面三种功能：
* 对一段ES6代码文本进行翻译
* 在页面中导入traceur，可实时地使用ES6（类似es5-shim）
* 使用traceur命令（node），将使用es6的js文件编译成es5兼容

对于第三个功能，我们可以做个演示：
```
traceur --experimental --out es5/let1.js --script let1.js
```