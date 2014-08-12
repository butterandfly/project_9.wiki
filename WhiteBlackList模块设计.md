## AdGroupList
该模块是一个table的扩展，应包含一下功能：
* 鼠标悬浮行高亮
* 鼠标悬浮行显示操作按钮
* 已加入黑白名单的行使用不同的样式显示
* 支持与search的连接
* 支持与pager的连接

### 黑白名单
AdGroupList支持一个group的数据展示组件，不应该管理黑白名单；所以黑白名单应从外层组件的到：
```javascript
      'scope': {
        'whiteList': '=',
        'blackList': '='
      },
```

为什么不将scope从外层scope继承？这参考另一片文章（todo: 链接），除非耦合关系非常强，我不会选择用继承的scope。

### 鼠标悬浮高亮
对与平板等这类没有（暂时）悬浮概念的硬件，则是点击高亮。  
悬浮（选中）高亮的模式可以使用这种代码：
```javascript
var s = $scope;
s.selectedRow = null;
s.isRowSelected = function (row) {
  if (row === s.selectedRow) {
    return true;
  }
  return false;
}
```

```html
ng-class="{'selected': isRowSelected(row),}"
```