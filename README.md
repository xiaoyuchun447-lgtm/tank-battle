# 🎮 坦克大战 (Tank Battle)

经典 FC 坦克大战（Battle City）的 HTML5 复刻版，纯前端实现，无需任何依赖。

## 🎯 游戏截图

打开 `index.html` 即可开始游戏！

## 🕹️ 操作方式

| 按键 | 功能 |
|------|------|
| ⬆⬇⬅➡ 方向键 / WASD | 移动坦克 |
| 空格 / J | 射击 |
| P | 暂停/继续 |
| R | 重新开始 |

## ✨ 游戏特性

- 🎨 **经典地图** — 砖墙、钢墙、水障碍、草丛、基地
- 🤖 **AI 敌人** — 会自动索敌和射击
- 💪 **道具系统** — 火力增强⭐、护盾🛡️、全屏炸弹💣、冰冻❄️、生命❤️
- 📈 **关卡递增** — 3 个精心设计的地图，难度逐级提升
- 💥 **爆炸特效** — 屏幕震动 + 粒子爆炸
- 🔊 **音效反馈** — Web Audio API 实现射击、爆炸、道具等音效
- 📊 **HUD 显示** — 分数、生命、关卡、击杀数实时显示

## 🚀 快速开始

1. 克隆仓库
```bash
git clone https://github.com/xiaoyuchun447-lgtm/tank-battle.git
```

2. 直接用浏览器打开 `index.html`

或者启动一个本地服务器：
```bash
# Python 3
python -m http.server 8080

# Node.js
npx serve .
```

然后访问 `http://localhost:8080`

## 🛠️ 技术栈

- HTML5 Canvas
- 原生 JavaScript (ES6+)
- Web Audio API
- 零依赖，单文件即玩

## 📝 游戏规则

1. 保护地图底部的 🦅 基地不被摧毁
2. 消灭所有敌方坦克即可过关
3. 拾取道具增强自己
4. 生命耗尽则游戏结束

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)
