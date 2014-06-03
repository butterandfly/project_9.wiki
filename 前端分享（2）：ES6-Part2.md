## 新的数据结构：map与set
相比之前的只有对象与数组，es6给我们带来了一些更为严谨的数据结构。首先是与对象很相识的map。
### map
我们可以直接通过一个例子来说明：
```javascript
var statusCodeMap = new Map();
statusCodeMap.set(200, 'Ok');
statusCodeMap.set(404, 'Page not found');
statusCodeMap.set(201, 'Created');

console.log(statusCodeMap.get(200));
```

一个Map的常用方法包括下面这些（选自一峰的“ECMAScript 6 介绍”）：
* size：返回成员总数。
* set(key, value)：设置一个键值对。
* get(key)：读取一个键。
* has(key)：返回一个布尔值，表示某个键是否在Map数据结构中。
* delete(key)：删除某个键。
* clear()：清除所有成员。

##### 讨论：为什么要添加Map，而不是只用object来搞定？

### set
使用过python的同学应该对set（集合）这种东西不会陌生。它有点像数组，但无序，且不重复：
```javascript
var primes = new Set();
console.log('Does the set have 2 ?');
console.log(primes.has(2));
primes.add(2);
primes.add(3);

console.log('Does the set have 2 ?');
console.log(primes.has(2));

console.log('The size of set: ');
console.log(primes.size);
```

以下是set的常用方法与属性（同样选至一峰的博客）：
* size：返回成员总数。
* add(value)：添加某个值。
* delete(value)：删除某个值。
* has(value)：返回一个布尔值，表示该值是否为set的成员。
* clear()：清除所有成员。

## 多值返回
ES6中，可以让表达式或函数返回多个值；这跟golang或python的用法十分类似。
```javascript
var [width, height] = [800, 600];

console.log('width: ', width);
console.log('height: ', height);
```

上面来看似乎意义不大，但函数的多值返回则极其有意义。这跟golang与python很相似：
```
```