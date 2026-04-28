# Tabii 桌宠 Demo - 427 版本

## 项目简介

这是一个交互式桌面宠物（桌宠）应用，以一只可爱的蓝色小象为主角。用户可以与小象互动、拖拽移动、收藏图片等。

## 功能特性

### 核心功能
- **交互式宠物**：点击小象可以触发不同的动作和对话
- **拖拽移动**：长按小象可以拖拽移动到屏幕任意位置
- **收起/展开**：可以将小象收起成迷你状态，节省屏幕空间
- **图片收藏**：将左侧的图片拖拽到小象上可以收藏

### 宠物动作
- 挥手、睡觉、注意、眩晕、害羞、待机、疑问等多种动作
- 自动漫步和闲置变体动作
- 边缘检测和自动缩起

### UI 功能
- **动作菜单**：选择宠物执行的动作
- **背景切换**：支持浅色、深色和 Pinterest 背景
- **清理功能**：清理中、清理成功、清理失败等状态
- **随机对话**：宠物会随机说出有趣的对话
- **气泡提示**：实时显示宠物的对话气泡

### 迷你状态
- 收起后显示 46×46px 的圆形按钮
- 悬停时显示操作按钮（晾晒、清理、主页）
- 支持隐藏和展开功能

## 文件结构

```
tabii-427/
├── index.html                 # 主应用文件
├── README.md                  # 项目文档
├── assets/                    # 资源文件夹
│   ├── elephant-icon.png      # 小象图标
│   ├── 晾晒.png               # 晾晒按钮图标
│   ├── 清理.png               # 清理按钮图标
│   ├── 主页.png               # 主页按钮图标
│   ├── 关闭.png               # 关闭按钮图标
│   └── 寒蝉圆黑体/            # 字体文件夹
│       ├── ChillRoundGothic_Medium.ttf
│       └── ChillRoundGothic_Regular.ttf
└── static/                    # 视频资源文件夹
    └── video/                 # 宠物动作视频
        ├── 1-基础待机_export.webm
        ├── 待机喝水_export.webm
        ├── 挥手.webm
        ├── 睡觉_export.webm
        ├── 拖拽图片_export.webm
        ├── 提起.webm
        ├── 左走_export.webm
        ├── 右走_export.webm
        ├── 左移收起_export.webm
        ├── 右边消失_export.webm
        ├── 清理中_export.webm
        ├── 清理成功_export.webm
        ├── 错误_export.webm
        ├── 晕眩_export.webm
        ├── 害羞_export.webm
        ├── 疑问.webm
        └── ...其他视频文件
```

## 使用方法

### 本地运行

1. **启动本地服务器**
   ```bash
   cd /path/to/tabii-427
   python3 -m http.server 8080
   ```

2. **在浏览器中打开**
   ```
   http://localhost:8080/index.html
   ```

### 功能操作

#### 基础交互
- **点击小象**：触发随机动作和对话
- **长按拖拽**：移动小象到屏幕任意位置
- **悬停**：显示操作按钮

#### 菜单操作
- **动作菜单**：选择特定的宠物动作
- **背景菜单**：切换背景样式（浅色/深色/Pinterest）
- **清理菜单**：触发清理相关的动作
- **随机对话**：让宠物说出随机对话
- **收起/展开**：在完整态和迷你态之间切换

#### 图片收藏
- 左侧有三张示例图片卡片
- 将图片拖拽到小象上即可收藏
- 收藏时会显示成功提示

### 迷你状态操作
- **悬停小象按钮**：显示三个操作按钮
- **晾晒**：执行晾晒动作
- **清理**：执行清理动作
- **主页**：打开主页
- **关闭按钮**：隐藏宠物

## 技术栈

- **HTML5**：页面结构
- **CSS3**：样式和动画
- **JavaScript**：交互逻辑和状态管理
- **WebM 视频**：宠物动作视频
- **Shadow DOM**：组件隔离

## 配置说明

### 主要配置项（在 JavaScript 中）

```javascript
const CFG = {
  roamIntervalMin: 300000,        // 最小漫步间隔（毫秒）
  roamIntervalMax: 420000,        // 最大漫步间隔（毫秒）
  walkSpeed: 80,                  // 行走速度
  walkDurationMin: 4000,          // 最小行走时长
  walkDurationMax: 8000,          // 最大行走时长
  idlePlaybackRate: 1,            // 待机播放速率
  walkPlaybackRate: 1,            // 行走播放速率
  // ... 更多配置项
};
```

## UI 调整记录（427 版本）

### 展开页面按钮容器
- 缩放比例：115%（`scale(1.058)`）
- 位置：`top: 89px; right: 80px`
- 贴左边缘时缩放：87.4%（`scale(0.874)`）

### 折叠按钮
- 位置：`top: 73px; left: 175px`
- 大小：15×15px
- 热区扩展：30px（`inset: -30px`）

### 迷你状态
- 折叠按钮位置：`translate(-11px, -24px)`
- 按钮容器位置：`top: -4px; right: -32px`
- 按钮容器缩放：90%（`scale(0.9)`）

## 浏览器兼容性

- Chrome/Edge：完全支持
- Firefox：完全支持
- Safari：完全支持（需要 WebM 支持或备用格式）
- IE：不支持

## 常见问题

### Q: 视频无法加载？
A: 确保 `static/video/` 文件夹中的所有视频文件都存在，并且服务器正确配置了 MIME 类型。

### Q: 字体显示不正确？
A: 确保 `assets/寒蝉圆黑体/` 文件夹中的字体文件存在，并且浏览器支持 @font-face。

### Q: 小象无法拖拽？
A: 确保没有在按钮上拖拽，只能在小象视频区域拖拽。

### Q: 对话气泡不显示？
A: 检查浏览器控制台是否有错误，确保 Shadow DOM 支持。

## 开发说明

### 主要函数

- `init()`：初始化应用
- `setState(state, options)`：设置宠物状态
- `minimize()`：收起宠物
- `restore()`：展开宠物
- `setupDrag()`：设置拖拽功能
- `createBubbleFsm()`：创建对话气泡状态机

### 状态列表

- `IDLE`：待机
- `IDLE_VARIANT`：待机喝水
- `WAVE`：挥手
- `SLEEPING`：睡觉
- `ATTENTION`：注意
- `DIZZY`：眩晕
- `WALK_LEFT`：左走
- `WALK_RIGHT`：右走
- `CLEAN_WAIT`：清理中
- `CLEAN_SUCCESS`：清理成功
- `ERROR`：错误
- `QUESTION`：疑问
- `SHY`：害羞
- `EDGE_PEEK_LEFT`：左边缘缩起
- `EDGE_PEEK_RIGHT`：右边缘缩起

## 许可证

MIT License

## 联系方式

如有问题或建议，请联系开发团队。

---

**最后更新**：2026年4月27日
**版本**：427
