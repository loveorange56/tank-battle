# 坦克大战 Tank Battle

一个使用原生 HTML5 Canvas + JavaScript 实现的经典坦克大战游戏，无需任何构建工具，直接在浏览器中打开即可游玩。

## 🎮 在线试玩

通过 GitHub Pages 访问：
**https://你的用户名.github.io/tank-battle/**

（请将 `你的用户名` 替换为你的 GitHub 用户名）

## 🕹️ 操作说明

| 按键 | 功能 |
|------|------|
| `W` / `↑` | 向上移动 |
| `S` / `↓` | 向下移动 |
| `A` / `←` | 向左移动 |
| `D` / `→` | 向右移动 |
| `空格` / `J` | 射击 |
| `P` | 暂停 / 继续 |
| `R` | 重新开始 |

手机端支持触摸操作：在画布上滑动控制方向，松开手指开火。

## 🚀 本地运行

1. 克隆仓库：
   ```bash
   git clone https://github.com/你的用户名/tank-battle.git
   cd tank-battle
   ```

2. 直接用浏览器打开 `index.html` 即可开始游戏。

   或者启动一个本地服务器：
   ```bash
   python -m http.server 8000
   # 然后访问 http://localhost:8000
   ```

## 🧱 游戏特性

- 经典俯视视角坦克对战
- 可破坏的砖墙与不可破坏的钢墙
- 敌方坦克 AI：巡逻、瞄准、射击
- 关卡递增难度：敌人数量与速度随关卡提升
- 粒子爆炸特效
- 得分、生命、关卡统计
- 游戏结束与重新开始

## 📁 项目结构

```
.
├── index.html    # 游戏主文件（HTML + CSS + JavaScript）
└── README.md     # 项目说明
```

## 📄 开源协议

MIT License
