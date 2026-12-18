# 追风 2K · 骑行台小游戏

1500 米计时赛的骑行台联动小游戏。纯单文件 HTML5，零依赖，打开即玩。

![预览](preview.png)

## 在线玩

👉 https://hugleer.github.io/cycling-2k/

> 蓝牙连接骑行台/心率带需要 Chrome / Edge，且页面在 HTTPS 或 localhost 下（GitHub Pages 满足）。

## 玩法

- **赛程**：1.0 km · 95s / 1.5 km · 135s / 3.0 km · 260s 三档
- **模式**：单人计时 / 组队赛（2 人）
- **键盘模式**：`↑` / `W` 踩踏，`↓` / `S` 减速，`←` `→` 或 `A` `D` 转向
- **设备模式**：蓝牙连接骑行台（FTMS，支持坡度模拟 / 阻力档位控制）、码表、踏频器、心率带
- **规则**：速度 = 踏频 × 功率；节奏区 76–96 rpm 速度 ×1.12、得分 ×2；组队赛跟在队友身后 1–5 米触发破风

## 本地运行

直接用浏览器打开 `index.html` 即可（蓝牙功能需 Chrome/Edge + HTTPS 或 localhost）。

## License

[MIT](LICENSE)
