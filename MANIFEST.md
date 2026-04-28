# 项目清单

## 📦 包含内容

### 核心文件
- ✅ `index.html` - 主应用文件（77KB）
  - 包含完整的 HTML、CSS 和 JavaScript
  - 所有功能都集成在这一个文件中

### 文档文件
- ✅ `README.md` - 详细项目文档
- ✅ `QUICKSTART.md` - 快速开始指南
- ✅ `CONFIG.md` - 配置说明文档
- ✅ `CHANGELOG.md` - 更新日志
- ✅ `MANIFEST.md` - 本文件

### 资源文件夹

#### assets/ - 图标和字体
- ✅ `elephant-icon.png` - 小象图标
- ✅ `晾晒.png` - 晾晒按钮图标
- ✅ `清理.png` - 清理按钮图标
- ✅ `主页.png` - 主页按钮图标
- ✅ `关闭.png` - 关闭按钮图标
- ✅ `寒蝉圆黑体/` - 字体文件夹
  - `ChillRoundGothic_Medium.ttf` - 中等字体
  - `ChillRoundGothic_Regular.ttf` - 常规字体

#### static/video/ - 宠物动作视频
- ✅ `1-基础待机_export.webm` - 基础待机动作
- ✅ `待机喝水_export.webm` - 待机喝水动作
- ✅ `挥手.webm` - 挥手动作
- ✅ `挥手_export.webm` - 挥手动作（导出版）
- ✅ `睡觉_export.webm` - 睡觉动作
- ✅ `拖拽图片_export.webm` - 拖拽图片动作
- ✅ `提起.webm` - 提起动作
- ✅ `提起_export.webm` - 提起动作（导出版）
- ✅ `左走_export.webm` - 左走动作
- ✅ `右走_export.webm` - 右走动作
- ✅ `左移收起_export.webm` - 左移收起动作
- ✅ `右边消失_export.webm` - 右边消失动作
- ✅ `清理中_export.webm` - 清理中动作
- ✅ `清理成功_export.webm` - 清理成功动作
- ✅ `错误_export.webm` - 错误动作
- ✅ `晕眩_export.webm` - 晕眩动作
- ✅ `害羞.webm` - 害羞动作
- ✅ `害羞_export.webm` - 害羞动作（导出版）
- ✅ `疑问.webm` - 疑问动作

## 📊 文件统计

| 类别 | 数量 | 大小 |
|------|------|------|
| 文档文件 | 5 | ~20KB |
| HTML/CSS/JS | 1 | 77KB |
| 图片文件 | 5 | ~50KB |
| 字体文件 | 2 | ~500KB |
| 视频文件 | 18 | ~114MB |
| **总计** | **31** | **~115MB** |

## 🎯 版本信息

- **版本号**：427
- **发布日期**：2026年4月27日
- **项目名称**：Tabii 桌宠 Demo
- **主要特性**：交互式桌面宠物应用

## 🚀 快速开始

1. **解压文件**
   ```bash
   unzip tabii-427.zip
   cd tabii-427
   ```

2. **启动服务器**
   ```bash
   python3 -m http.server 8080
   ```

3. **打开浏览器**
   ```
   http://localhost:8080/index.html
   ```

详见 `QUICKSTART.md`

## 📖 文档导航

| 文档 | 用途 |
|------|------|
| `README.md` | 了解项目的完整信息 |
| `QUICKSTART.md` | 快速启动和基础操作 |
| `CONFIG.md` | 自定义配置和修改 |
| `CHANGELOG.md` | 查看版本更新内容 |
| `MANIFEST.md` | 查看项目包含的文件（本文件） |

## ✨ 主要功能

- ✅ 交互式宠物角色
- ✅ 拖拽移动功能
- ✅ 收起/展开状态
- ✅ 多种动作和对话
- ✅ 图片收藏功能
- ✅ 背景切换
- ✅ 边缘检测和自动缩起
- ✅ 自动漫步和闲置变体

## 🔧 技术栈

- HTML5
- CSS3
- JavaScript (ES6+)
- WebM 视频格式
- Shadow DOM
- Web Fonts

## 🌐 浏览器兼容性

| 浏览器 | 支持情况 |
|--------|---------|
| Chrome | ✅ 完全支持 |
| Firefox | ✅ 完全支持 |
| Safari | ✅ 完全支持 |
| Edge | ✅ 完全支持 |
| IE | ❌ 不支持 |

## 📝 许可证

MIT License

## 👥 联系方式

如有问题或建议，请联系开发团队。

## 🎁 额外资源

### 推荐的本地服务器

1. **Python 3**（推荐）
   ```bash
   python3 -m http.server 8080
   ```

2. **Node.js**
   ```bash
   npm install -g http-server
   http-server
   ```

3. **PHP**
   ```bash
   php -S localhost:8080
   ```

### 推荐的编辑器

- Visual Studio Code
- Sublime Text
- WebStorm
- Atom

## 📋 检查清单

在使用前，请确保：

- [ ] 所有文件都已解压
- [ ] `assets/` 文件夹存在且包含所有图片和字体
- [ ] `static/video/` 文件夹存在且包含所有视频
- [ ] `index.html` 文件完整
- [ ] 本地服务器已启动
- [ ] 浏览器支持 WebM 视频格式

## 🐛 故障排除

### 问题：视频无法加载
**解决方案**：
- 检查 `static/video/` 文件夹是否存在
- 确保所有视频文件都在该文件夹中
- 检查浏览器是否支持 WebM 格式

### 问题：字体显示不正确
**解决方案**：
- 检查 `assets/寒蝉圆黑体/` 文件夹是否存在
- 确保字体文件完整
- 清除浏览器缓存并刷新页面

### 问题：小象无法显示
**解决方案**：
- 检查浏览器控制台是否有错误
- 确保 `assets/elephant-icon.png` 存在
- 检查网络连接

### 问题：无法拖拽小象
**解决方案**：
- 确保在小象视频区域拖拽
- 不要在按钮上拖拽
- 检查浏览器是否支持拖拽功能

## 📞 支持

如需帮助，请参考：
1. `QUICKSTART.md` - 快速开始
2. `README.md` - 详细文档
3. `CONFIG.md` - 配置说明
4. 浏览器开发者工具（F12）- 查看错误信息

---

**最后更新**：2026年4月27日
**版本**：427
**状态**：✅ 已完成并打包
