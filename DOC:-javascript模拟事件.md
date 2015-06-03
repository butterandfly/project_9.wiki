### eventInit+dispatchEvent与jquery中trigger的不同
两者并非完全相同，有些网页只接受前者，或者原生js的element.click()；jquery的trigger却是不能触发事件的。如新浪博客登陆。

http://stackoverflow.com/questions/11394529/is-there-any-difference-between-initeventdispatchevent-and-jquerys-triggercl

https://developer.mozilla.org/en-US/docs/Web/API/Event/initEvent

http://web.jaxedit.com/post/2013/03/30/2990442.html

http://oopschen.github.io/article/2013-06-17/webkit-keyboardevent.html