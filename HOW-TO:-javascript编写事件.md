参考：http://code.tutsplus.com/tutorials/using-nodes-event-module--net-35941
文档：https://nodejs.org/api/events.html#events_events

## 基础用法

```javascript
var EventEmitter = require("events").EventEmitter;
 
var ee = new EventEmitter();
ee.on("someEvent", function () {
    console.log("event has occured");
});
 
ee.emit("someEvent");
```