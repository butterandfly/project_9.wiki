参考：https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions

### 使用string的match方法

```
function getEpisodesByString(str) {
  var re = /第.*集/i;
  var result = str.match(re);
  return result;
}

console.log(getEpisodesByString('balbal第11集efjiejfi'));
// 输出[ '第11集', index: 6, input: 'balbal第01集efjiejfi' ]

console.log(getEpisodesByString('balbal第11efjiejfi'));
// 输出null
```

### 匹配多行

* 使用`m`来开启多行匹配
* `.`不能匹配换行，匹配所有字符可使用`\s\S`

可查看：http://stackoverflow.com/questions/1979884/how-to-use-javascript-regex-over-multiple-lines

例子：
```
var ss= "<pre>aaaa\nbbb\nccc</pre>ddd";
var arr= ss.match( /<pre[\s\S]*?<\/pre>/gm );
alert(arr);     // <pre>...</pre> :)
```
