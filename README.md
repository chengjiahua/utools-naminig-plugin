# AURA Flow - 灵幕

一个极致全屏字幕 uTools 插件，适用于直播、演讲、会议等场景。

## 功能特性

### 📸 效果展示

| 抖音风格 |
|:---:|
| ![抖音](images/douyinti.png) |

| 经典模式 | 3D立体效果 | 全屏模式 |
|:---:|:---:|:---:|
| ![经典](images/jingdian.png) | ![3D](images/3d.png) | ![全屏](images/quanping.png) |



### 🎨 20+ 艺术字体样式
- 经典、镂空、霓虹、渐变
- 冰蓝霓虹、赛博朋克、黑客帝国
- 奢华纯金、液态铬、烈焰焚烧
- 寒冰破裂、美漫波普、像素街机
- 深度故障、流光彩虹、毛玻璃印刻
- 幽灵幻影、暗黑血泊、梦幻糖果
- 深海金属、烈阳映射、终端光标
- 3D浮雕、紫极光

### ⌨️ 快捷键
| 按键 | 功能 |
|------|------|
| `Space` | 暂停/继续滚动 |
| `F` | 进入/退出全屏 |
| `ESC` | 退出全屏 |
| `M` | 镜像模式（提词器） |

### 🖱️ 交互方式
- **鼠标悬停顶部** - 显示控制栏
- **点击页面** - 显示/隐藏控制栏（全屏时点击退出）
- **向上滑动** - 全屏时向上滑动退出

### 🎛️ 控制选项
- 文字内容编辑
- 文字颜色调整
- 背景颜色调整
- 字体大小调节（10-80vh）
- 艺术字体切换

## 安装使用

### uTools 插件市场安装
1. 打开 uTools
2. 搜索 "灵幕" 或 "全屏字幕"
3. 点击安装

### 本地开发
1. 克隆仓库
```bash
git clone https://github.com/yourusername/aura-flow.git
cd aura-flow
```

2. 在 uTools 开发者工具中加载插件
- 打开 uTools 开发者工具
- 选择 `public/plugin.json` 文件
- 点击"接入开发"

## 文件结构

```
public/
├── index.html          # 主页面
├── plugin.json         # uTools 插件配置
├── logo.png           # 插件图标
└── preload/           # 预加载脚本（可选）
    └── services.js

images/                # 截图和预览图
├── screenshot-1.png
├── screenshot-2.png
└── ...

README.md              # 本文件
```

## 技术栈

- HTML5
- CSS3 (CSS Variables, Animation)
- JavaScript (ES6+)
- uTools API

## 浏览器兼容性

- Chrome/Edge 最新版
- Firefox 最新版
- Safari 最新版
- uTools 内置浏览器

## 许可证

MIT License

## 作者

Your Name

## 致谢

感谢 uTools 提供优秀的插件平台
