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