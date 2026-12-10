# christmas-tree v17.6

一个纯 HTML / CSS / JavaScript 的单文件圣诞树动画。零依赖、零外部资源，双击 `index.html` 就能看，也可以直接挂在 GitHub Pages 上当圣诞贺卡链接发给别人。

![preview](preview.png)

## 有什么

- **分层树冠**：8 层树枝，每层裙边带锯齿毛边和一层淡淡的雪线
- **彩灯**：挂在每层枝头，六种颜色各自独立呼吸闪烁
- **树顶星**：旋转光芒 + 光晕脉动
- **夜空**：星点闪烁、飘雪、地面积雪反光
- **交互**：轻点屏幕或按空格，雪变密、彩灯集体闪一下
- **自适应**：手机竖屏和桌面都居中排布，跟随系统「减少动态效果」设置降速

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

## 说明

画面全部由 Canvas 2D 每帧实时绘制，没有图片、没有字体文件、没有 CDN，`index.html` 本身就是全部内容。所有尺寸按窗口宽高实时计算，改窗口大小会自动重排。

想改成自己的版本，几个好动的参数在 `index.html` 顶部：

| 变量 | 作用 |
| --- | --- |
| `LAYERS` | 树冠层数 |
| `GREENS` | 针叶配色 |
| `BULBS` | 彩灯颜色 |
| `drawText()` 里的字符串 | 底部祝福语 |
