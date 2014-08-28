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