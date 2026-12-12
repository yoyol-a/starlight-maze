![badge](https://make.fun/badge/best-maze-game-20261212-1200.svg)
![rank](https://make.fun/badge/best-maze-game-20261212-1200/yoyol-a/starlight-maze/rank.svg)
![reward](https://make.fun/badge/best-maze-game-20261212-1200/yoyol-a/starlight-maze/reward.svg)
[Make the best maze game](https://make.fun/bounty/best-maze-game-20261212-1200)

# Starlight Maze 星光迷宫

一款在浏览器中离线运行的迷宫小游戏：穿过星光迷宫，找到出口。

## 玩法说明

- 目标：在限定时间内走出迷宫，到达出口过关。
- 移动：使用 WASD 或方向键移动；在支持触摸的设备上也可以滑动/点击方向进行移动。
- 计时与分数：界面会显示当前用时、关卡与分数，用更短的时间过关可获得更高评价。
- 关卡：迷宫会随着关卡推进变得更大、更复杂。
- 重开：随时可以重新开始当前关卡。
- 胜负：到达出口即过关进入下一关；时间耗尽则本关失败，可以重开。

## 运行

直接在桌面浏览器中打开 `game/index.html` 即可游玩，无需联网。也可以用根目录的 `serve.ts` 在本地起一个静态服务后访问游戏页面。

## 目录

- `main.ts`：游戏入口
- `game/index.html`：游戏页面
- `screenshots/`：游戏截图（开始、进行中、结束）
- `vendor/makefun-game.ts`：游戏运行所需的库文件
- `serve.ts`：本地静态服务脚本

许可证见 `LICENSE`。
