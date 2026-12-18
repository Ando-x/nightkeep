# 长夜堡 Nightkeep

一款单人网页即时战略守城游戏。基地坐落在随机生成地图中央的高地上，四面各有一条坡道。白天采金伐木、建造城墙与箭塔、升级一本到三本科技、出城攻打四周的腐化营地；夜晚守住被逐一打通的四条坡道，抵御一波强过一波的尸潮、精英与首领，撑到天亮。清除全部 9 座腐化营地即可获胜。

**在线游玩：** https://ando-x.github.io/nightkeep/

## 高低地

- 地形由噪声算法随机生成：台地、悬崖、湖泊与坡道。
- 高地与低地之间只能经过坡道移动。
- 低地单位看不见高地上的敌人（除非有己方单位在高地提供视野，或对方刚开过火）。
- 高地上的弓手、神射手、箭塔向低地射击时射程 +60。

## 每局都不同

- **开局命运**：每局从 6 种命运中随机给出 3 种，选择 1 种改变整局规则（血月、丰饶之年、迷雾之地、铁壁、狂潮、商路）。
- **黎明遗物**：每熬过一夜，从 3 件随机遗物中选 1 件，共 25 种，分普通、稀有、史诗与诅咒四档，可叠加。
- **白天事件**：流浪商人、雇佣兵、难民、古老神龛、失落的宝箱。

## 操作

| 操作 | 按键 |
|---|---|
| 选择单位 | 左键 / 拖框，双击选同类 |
| 移动（途中不还手） | 右键地面 |
| 集火 | 右键敌人 |
| 进攻移动 | A + 点击 |
| 停止 / 原地坚守 | S / H |
| 全军 / 空闲农民 | Q / E |
| 维修建筑 | 选农民后右键受损建筑 |
| 科技树 | T |
| 保存 | Ctrl+S（每天黎明也会自动存档） |
| 视角 | 方向键 / 鼠标移到屏幕边缘，滚轮缩放 |
| 开关音乐 | M |

## 运行

纯静态网页，没有构建步骤。直接用任意静态服务器打开 `index.html` 即可，例如：

```
python3 -m http.server 8000
```

（直接双击 `index.html` 用 `file://` 打开时，浏览器会禁止加载音效文件，请用本地服务器。）

存档和局外成长（魂晶）保存在浏览器的 localStorage 中。

## 素材与授权

- **美术**：[Tiny Swords](https://pixelfrog-assets.itch.io/tiny-swords)（Free Pack），作者 Pixel Frog。素材版权归原作者所有，使用条款以其 itch.io 页面为准；请勿将 `ts/` 目录中的素材单独提取再分发。
- **音乐**（CC0）：RandomMind —— [Medieval: The Old Tower Inn](https://opengameart.org/content/medieval-the-old-tower-inn)、[Medieval: Battle](https://opengameart.org/content/medieval-battle)
- **音效**（CC0）：Kenney [50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects)、[150 Combat Sound Effects](https://opengameart.org/content/150-combat-sound-effects)（含 Kenney、lentikula、Kronbits、CoMiGo 等作者）、[Medieval SFX – Weapon Textures](https://opengameart.org/content/medieval-sound-effects-weapon-textures)、Eldritch Grim [War Horns](https://opengameart.org/content/war-horns)、trazzz123 [Deep Monster Roar](https://opengameart.org/content/cc0-deep-monster-roar)
