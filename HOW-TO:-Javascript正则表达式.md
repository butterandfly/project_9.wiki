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