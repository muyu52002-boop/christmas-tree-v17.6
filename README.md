# 🎄 Christmas Tree v17.6

一个纯原生 HTML / Canvas 实现的 **3D 粒子圣诞树** 单页网页，由 Windows 控制台版 `christmas_tree.c` 忠实移植而来。无需任何构建工具与外部依赖，打开 `index.html` 即可运行。

## ✨ 效果

- 绕 Y 轴旋转的螺旋粒子锥（3 股螺旋 × 22 圈），粉色系调色板
- 明暗呼吸、心跳脉动、粒子闪烁与局部星火
- 260 颗环绕轨道粒子，上下浮动、双向旋转
- 背景星点闪烁耀斑、飘落花瓣、底部粉色地面辉光
- 树顶四向星芒主副光芒，脉冲呼吸
- 开场粒子从屏幕边缘飞入的动画
- 底部渐变粉色 "Merry Christmas" 祝福语
- 响应式适配桌面与手机端

## 📁 项目结构

```
christmas-tree-v17.6/
├── index.html   # 单文件页面（CSS / JS 全部内联）
└── README.md    # 项目说明
```

## 🚀 本地运行

直接用浏览器打开 `index.html`，或在目录下启动任意静态服务器：

```bash
# 任选其一
python -m http.server 8080
npx serve .
```

然后访问 `http://localhost:8080`。

## 🌐 GitHub Pages

本仓库通过 GitHub Pages 部署，推送 `main` 分支后页面自动更新。

## 版本

`v17.6`
