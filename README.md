# christmas-tree v17.6

一个纯 HTML / CSS / JavaScript 的单文件圣诞树动画。零依赖、零外部资源，双击 `index.html` 就能看，也可以挂在 GitHub Pages 上当圣诞贺卡链接发给别人。

![preview](preview.png)

换个颜色就是另一棵树：

![purple](preview-purple.png)

## 有什么

**画面**

- 分层树冠：8 层树枝，每层裙边带锯齿毛边和一层淡淡的雪线
- 彩灯：挂在每层枝头，六种颜色各自独立呼吸闪烁
- 树顶星：旋转光芒 + 光晕脉动
- 夜空：星点闪烁、飘雪、地面积雪反光

**树色可调**（右下角 🎨）

- 8 个预设：松绿、深林、冷杉蓝、青松、薰衣草、樱粉、香槟金、月光银
- 色相滑块 0–360°，树冠和针叶纹理一起变
- 选过的颜色存在本地，下次打开还是它

**能玩的地方**

- 点树顶星：放一串烟花
- 点任意一盏彩灯：这盏灯随机换色并炸一下火花
- 点空白处 / 按空格：雪变密，全场彩灯集体闪一次
- 移动鼠标或拖动手指：树会跟着视线轻微偏转，有点立体感
- 底部小字会算出距圣诞还有几天

## 本地打开

双击 `index.html`，或：

```bash
# macOS
open index.html
# Windows PowerShell
start index.html
```

## 部署到 GitHub Pages

1. 新建仓库 `christmas-tree-v17.6`
2. 把本目录的 `index.html`、`README.md`、`preview.png` 推上去
3. 仓库 `Settings` → `Pages` → Source 选 `Deploy from a branch`，分支 `main`、目录 `/ (root)`，保存
4. 等 1 分钟左右，访问 `https://<你的用户名>.github.io/christmas-tree-v17.6/`

## 想自己改

画面全部由 Canvas 2D 每帧实时绘制，没有图片、没有字体文件、没有 CDN。常用参数在 `index.html` 里：

| 位置 | 作用 |
| --- | --- |
| `LAYERS` | 树冠层数 |
| `PRESETS` | 颜色预设（`h` 色相、`s` 饱和度、`dl` 亮度补偿） |
| `BULBS` | 彩灯颜色 |
| `drawText()` 里的字符串 | 底部祝福语 |
| `spawnSparks()` 的 `n` / `speed` | 烟花粒子数量与速度 |

