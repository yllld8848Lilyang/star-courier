# 星星邮差 · The Star Courier

一款手机网页寻宝解谜小游戏。平安夜，一阵怪风吹散了礼盒，邮差小精灵 Pip 要在天亮前把它们找回来。

A small treasure-hunt puzzle game for the mobile web. On Christmas Eve a strange wind scatters the gifts, and Pip the courier has to find them before dawn.

<p>
  <img src="docs/title.jpg" width="240" alt="标题画面 Title screen">
  <img src="docs/map.jpg" width="240" alt="手绘地图 Hand-drawn map">
  <img src="docs/level.jpg" width="240" alt="第 5 关 Level 5">
</p>

在线玩 Play online: https://yllld8848lilyang.github.io/star-courier/

## 玩法 How to play

- 点地块，Pip 会走过去；点机关可以操作。拿到钥匙，打开礼盒就过关。
  Tap a tile to walk and tap a mechanism to use it. Get the key, then open the gift.
- 五关：屋顶、旋转的路、时钟与灯笼记忆、一明一暗的星星桥，最后和自己的影子反着走。
  Five levels: rooftops, rotating paths, a clock with a lantern memory puzzle, a blinking star bridge, and a final puzzle where your shadow mirrors every step.
- 每关最多 3 颗星，藏有 1 个金礼盒。集齐 5 个金礼盒解锁真结局。
  Up to three stars and one hidden golden box per level. Find all five boxes for the true ending.

## 运行 Run

下载后用浏览器打开 `index.html`。没有依赖，也不用构建；字体从 Google Fonts 加载，进度存在浏览器里。

Download and open `index.html` in a browser. There are no dependencies and no build step. Fonts load from Google Fonts, and progress is saved in the browser.

画面用 Canvas 绘制，音乐和音效用 Web Audio 实时生成。设计说明见 [DESIGN.md](DESIGN.md)。

Graphics are drawn on Canvas, and music and sound are generated with Web Audio. Design notes (in Chinese) are in [DESIGN.md](DESIGN.md).
