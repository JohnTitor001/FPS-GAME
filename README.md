# 局域网街机厅 LAN Arcade

https://johntitor001.github.io/

一组在浏览器里运行的联机小游戏。连上同一个 WiFi，发一个邀请码，就能和朋友开一局。无需下载，无需注册。

## 游戏

| 游戏 | 地址 | 简介 |
|---|---|---|
| 导火索 FUSELINE | [games/fuseline/](https://johntitor001.github.io/games/fuseline/) | 5v5 回合制爆破射击，机器人补位，最多 10 人联机 |

## 目录结构

```
index.html               街机厅首页：游戏列表、邀请码加入、联机说明
games/<id>/index.html    每个游戏一个目录，单文件 HTML
games/<id>/cover.jpg     首页卡片封面（16:9，1280×720；导火索的封面由 Game/tests/make-cover.py 生成）
```

新增游戏：放进 `games/<id>/`，再在 `index.html` 的 `GAMES` 列表里加一项。

旧的邀请链接 `johntitor001.github.io/#room=XXXXXX` 会自动转到导火索。

## 联机原理

邀请码握手经过公共信令服务（PeerJS / MQTT，走 wss）。连接建立后，游戏数据通过 WebRTC 在玩家之间直接传输，同一局域网下延迟最低。
