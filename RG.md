## 关于坐标、速度等包含xy的结构
PIXI中使用了一个简单的对象来储存：
```
  sprite1 = new PIXI.Point(100, 100);
  sprite2 = {x: 100, y: 100}
```

而P2则使用数组，具体查看"p2实战";
所以在这里我们的策略是，一般的情况都使用PIXI的对象方式；而处理p2的时候则使用p2的风格。

### sprite与body位置的匹配
可以类似的方法实现：
```
  WebGLRenderer.prototype.updateSpriteTransform = function(sprite,body){
    if(this.useInterpolatedPositions){
      sprite.position.x = body.interpolatedPosition[0];
      sprite.position.y = body.interpolatedPosition[1];
      sprite.rotation = body.interpolatedAngle;
    } else {
      sprite.position.x = body.position[0];
      sprite.position.y = body.position[1];
      sprite.rotation = body.angle;
    }
  };
```