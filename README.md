# 🎄 Christmas Tree · v17.6

一棵用纯前端 Canvas 绘制的 3D 圣诞树，零依赖、零构建，一个 `index.html` 打开即用。

## 效果

- 由数千个粒子构成的旋转锥体圣诞树，带透视与景深明暗
- 螺旋彩灯带：红 / 金橙 / 暖白 / 青绿 / 冰蓝 / 粉紫，独立呼吸闪烁
- 树顶五角星：光晕 + 旋转光芒
- 背景星空、飘雪、地面光晕
- 自适应桌面与手机屏幕，支持高 DPI

## 运行

直接双击 `index.html`，或者：

```bash
# 任意静态服务器
python -m http.server 8000
# 然后访问 http://localhost:8000
```

## 交互

| 操作 | 效果 |
| --- | --- |
| 空格 / 点击页面 | 暂停 / 继续旋转 |

## 结构

```
Christmas-tree-v17.6/
├── index.html   # 全部代码（HTML + CSS + Canvas 动画）
└── README.md
```

## 部署

推送到 GitHub 后，在 **Settings → Pages** 里把 Source 设为 `main` 分支的 `/ (root)`，
即可通过 `https://<用户名>.github.io/Christmas-tree-v17.6/` 访问。

---

Merry Christmas 🎁
