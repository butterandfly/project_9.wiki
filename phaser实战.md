## 创建一个游戏
```
var game = new Phaser.Game(800, 600, Phaser.CANVAS, 'phaser-example', { preload: preload, create: create, update: update });
```

其中加载的内容都放在preload内，例如：
```
function preload() {
    game.load.image('sky', 'assets/skies/sunset.png');
}
```

初始化的内容放在create：
```
function create() {
    game.add.image(0, 0, 'sky');
    // and so on...
}
```

## 使用p2
首先你得开启物理引擎：
```
game.physics.startSystem(Phaser.Physics.P2JS);
```

然后你可以对物理引擎做一些全局的配置：
```
// 设置全局的弹性
game.physics.p2.defaultRestitution = 0.8;
```

## 控制
### 键盘
#### 方向
在`create`中创建一个cursor
```
cursors = game.input.keyboard.createCursorKeys();
```

然后在update中使用：
```
    if (cursor.left.isDown) {

    }
```