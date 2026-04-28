# 配置说明

## 概述

本文档说明如何自定义 Tabii 桌宠的各项配置。所有配置项都在 `index.html` 的 JavaScript 部分中。

## 主要配置项

### 1. 漫步配置

```javascript
roamIntervalMin: 300000,    // 最小漫步间隔（毫秒）= 5分钟
roamIntervalMax: 420000,    // 最大漫步间隔（毫秒）= 7分钟
```

**说明**：控制宠物自动漫步的频率。间隔会在 min 和 max 之间随机选择。

### 2. 行走配置

```javascript
walkSpeed: 80,              // 行走速度（像素/秒）
walkDurationMin: 4000,      // 最小行走时长（毫秒）
walkDurationMax: 8000,      // 最大行走时长（毫秒）
walkStrideMin: 0.6,         // 最小步幅倍数
walkStrideMax: 1.2,         // 最大步幅倍数
```

**说明**：控制宠物行走的速度和时长。

### 3. 待机变体配置

```javascript
idleVariantIntervalMinMs: 30 * 60 * 1000,   // 最小间隔 = 30分钟
idleVariantIntervalMaxMs: 2 * 60 * 60 * 1000, // 最大间隔 = 2小时
```

**说明**：控制宠物在待机状态下执行变体动作（如喝水）的频率。

### 4. 边缘检测配置

```javascript
edgePeekLeftThresholdPx: 64,      // 左边缘阈值（像素）
edgePeekRightThresholdPx: 35,     // 右边缘阈值（像素）
edgePeekRearmPx: 50,              // 重新激活距离（像素）
edgePeekPlaybackRate: 1,          // 边缘缩起动作播放速率
edgePeekLeftStickOutsetPx: 15,    // 左边缘伸出距离（像素）
```

**说明**：控制宠物靠近屏幕边缘时的行为。

### 5. 拖拽配置

```javascript
dragAnchorX: 0.51,          // 拖拽锚点 X 坐标（相对比例）
dragAnchorY: 0.215,         // 拖拽锚点 Y 坐标（相对比例）
```

**说明**：定义拖拽时的锚点位置，影响拖拽的感觉。

### 6. 点击配置

```javascript
dizzyClickThreshold: 3,     // 眩晕触发点击次数
dizzyClickResetTime: 1000,  // 点击计数重置时间（毫秒）
```

**说明**：连续点击宠物 3 次会触发眩晕动作。

### 7. 摩擦配置

```javascript
rubMoveThreshold: 20,       // 摩擦触发移动距离（像素）
rubWindowMs: 4000,          // 摩擦检测时间窗口（毫秒）
```

**说明**：控制鼠标移动触发摩擦动作的灵敏度。

### 8. 对话气泡配置

```javascript
chatBubble: {
  showIntervalMin: 180000,           // 最小显示间隔 = 3分钟
  showIntervalMax: 420000,           // 最大显示间隔 = 7分钟
  displayDuration: 6000,             // 显示时长 = 6秒
  typewriterCharDelayMs: 60,         // 打字机效果延迟 = 60ms/字
  quietAfterInteractionMs: 90000,    // 交互后沉默时间 = 90秒
  autoMaxPerHour: 8,                 // 每小时最多自动显示 8 次
  categoryCooldownMs: {
    rub: 8000,                       // 摩擦冷却时间 = 8秒
    dizzy: 90000                     // 眩晕冷却时间 = 90秒
  }
}
```

**说明**：控制对话气泡的显示频率和效果。

## 播放速率配置

```javascript
idlePlaybackRate: 1,        // 待机动作播放速率
walkPlaybackRate: 1,        // 行走动作播放速率
```

**说明**：调整视频播放速度。1 = 正常速度，0.5 = 半速，2 = 双速。

## 尺寸配置

```javascript
const MINI = 52;                                    // 迷你状态尺寸
const FULL_W = Math.round(315 * 0.85 * 1.1);      // 完整态宽度
const FULL_H = Math.round(246 * 0.85 * 1.1);      // 完整态高度
```

**说明**：定义宠物的尺寸。

## UI 位置配置

### 展开页面（完整态）

```css
/* 按钮容器位置 */
.choice-overlay {
  right: 80px;              /* 距离右边 80px */
  top: 89px;                /* 距离顶部 89px */
  transform: scale(1.058);  /* 缩放 115% */
}

/* 折叠按钮位置 */
.pet-fold-btn {
  top: 73px;                /* 距离顶部 73px */
  left: 175px;              /* 距离左边 175px */
}
```

### 迷你状态（收起态）

```css
/* 迷你包装器位置 */
.pet-mini-wrap {
  transform: translate(-11px, -24px);  /* 偏移位置 */
}

/* 按钮容器位置 */
.pet-mini-hover-actions {
  top: -4px;                /* 距离顶部 -4px */
  right: -32px;             /* 距离右边 -32px */
  transform: scale(0.9);    /* 缩放 90% */
}
```

## 修改示例

### 示例 1：加快漫步速度

```javascript
roamIntervalMin: 180000,    // 改为 3 分钟
roamIntervalMax: 300000,    // 改为 5 分钟
```

### 示例 2：加快对话频率

```javascript
chatBubble: {
  showIntervalMin: 60000,    // 改为 1 分钟
  showIntervalMax: 180000,   // 改为 3 分钟
  // ... 其他配置
}
```

### 示例 3：调整宠物大小

```javascript
const FULL_W = Math.round(315 * 0.85 * 1.3);  // 增大到 130%
const FULL_H = Math.round(246 * 0.85 * 1.3);
```

### 示例 4：改变按钮位置

```css
.choice-overlay {
  right: 100px;   /* 改为距离右边 100px */
  top: 100px;     /* 改为距离顶部 100px */
}
```

## 高级配置

### 修改对话内容

在 `DLG` 数组中添加或修改对话项：

```javascript
const DLG = [
  {id: 101, c: "自定义对话内容", cat: "idle", tp: "noon"},
  // ... 更多对话
];
```

### 修改动作视频

在 `VID` 对象中修改视频路径：

```javascript
const VID = {
  [S.IDLE]: 'custom/path/to/video.webm',
  // ... 更多视频
};
```

### 自定义样式

修改 CSS 部分的样式定义，例如：

```css
.pet-fold-btn {
  background: #FF6B6B;  /* 改变背景色 */
  border-color: #FF6B6B;
}
```

## 性能优化建议

1. **减少对话频率**：增加 `showIntervalMin` 和 `showIntervalMax`
2. **减少漫步频率**：增加 `roamIntervalMin` 和 `roamIntervalMax`
3. **优化视频**：使用更小的视频文件或压缩率更高的格式
4. **禁用自动动作**：注释掉 `schedRoam()` 和 `schedIdleVar()` 调用

## 常见问题

**Q: 如何禁用自动漫步？**
A: 在 `init()` 函数中注释掉 `schedRoam()` 调用。

**Q: 如何禁用对话气泡？**
A: 在 `init()` 函数中注释掉 `bubbleFsm.schedNext()` 调用。

**Q: 如何改变宠物的初始位置？**
A: 修改 `init()` 函数中的：
```javascript
container.style.left = Math.max(8, vw() - FULL_W - 24) + 'px';
container.style.top = Math.max(8, vh() - FULL_H - 80) + 'px';
```

**Q: 如何添加新的动作？**
A: 
1. 在 `S` 对象中添加新状态
2. 在 `VID` 对象中添加对应的视频
3. 在菜单中添加按钮调用 `fsmDo('new-action')`

---

**提示**：修改配置后，刷新浏览器即可看到效果。建议在修改前备份原始文件。

**最后更新**：2026年4月27日
