# 📊 数据可视化交互式网站

基于matplotlib练习的交互式Web可视化项目，将Python matplotlib图表转换为现代化的交互式Web应用。

## 🎯 项目特性

### 📈 可视化练习
- **练习1**: plt.subplot() 垂直分离布局
- **练习2**: plt.subplots() 共享Y轴水平布局
- **练习3**: plt.subplot2grid() 非对称布局
- **练习4**: ax.twinx() 双坐标轴布局
- **练习5**: GridSpec 自定义布局

### 🎨 配色方案
提供5种精美配色方案：
- **默认配色**: 蓝绿色系
- **暖色系**: 橙红色调
- **冷色系**: 蓝紫色调
- **自然色**: 绿色系
- **日落色**: 橙粉色调

### 🚀 交互功能
- **数据编辑**: 用户可实时修改图表数据
- **配色切换**: 一键切换不同配色方案
- **响应式设计**: 完美适配桌面和移动设备
- **动画效果**: 平滑的过渡和交互动画

## 🛠️ 技术栈

- **前端**: HTML5 + CSS3 + JavaScript (ES6+)
- **图表库**: Chart.js v3.x
- **布局**: CSS Grid + Flexbox
- **设计**: 现代化UI，渐变背景，卡片式布局

## 📁 项目结构

```
d5/
├── index.html          # 主页面文件
├── README.md          # 项目说明文档
└── .git/            # Git版本控制
```

## 🚀 快速开始

### 本地运行
1. 克隆仓库
```bash
git clone https://github.com/9-y-14/y05.git
cd y05
```

2. 直接在浏览器中打开 `index.html`
```bash
# 使用Python简单HTTP服务器
python -m http.server 8000

# 或使用Node.js
npx serve .
```

3. 访问 `http://localhost:8000`

### 在线访问
直接打开 `index.html` 文件即可使用所有功能。

## 📋 功能使用指南

### 🎨 切换配色
点击顶部控制面板的配色按钮即可切换不同的视觉风格：
- 默认配色 → 适合商务展示
- 暖色系 → 营造温暖氛围
- 冷色系 → 突出专业感
- 自然色 → 环保清新风格
- 日落色 → 浪漫优雅色调

### 📊 数据编辑
每个练习都提供数据编辑功能：

1. **练习1 - 产品销量**
   - 修改智能手表和蓝牙耳机的季度销量数据
   - 格式：用逗号分隔的4个数值

2. **练习2 - 用户分布**
   - 修改各平台的男女用户数据
   - 格式：用逗号分隔的5个数值

3. **练习4 - 股价与成交量**
   - 修改股价和成交量月度数据
   - 格式：用逗号分隔的6个数值

### 🔄 更新数据
在输入框中输入新数据后，点击对应的"更新数据"按钮，图表会立即反映变化。

## 📱 响应式设计

- **桌面端**: 完整的多列布局展示
- **平板端**: 自适应调整布局间距
- **手机端**: 单列垂直布局，优化触控操作

## 🎯 练习说明

### 练习1: plt.subplot() 基础
展示智能手表和蓝牙耳机的季度销量对比，采用垂直分离布局，上方显示智能手表条形图，下方显示蓝牙耳机折线图。

### 练习2: plt.subplots() 与共享Y轴
对比各社交平台的男女用户分布，两个水平条形图共享Y轴刻度，便于直观对比数据差异。

### 练习3: plt.subplot2grid() 非对称布局
展示网站流量分析，左侧上下两个饼图展示流量来源对比，右侧跨越两行的条形图展示月度访问量趋势。

### 练习4: ax.twinx() 双坐标轴
股价与成交量关系分析，左轴显示成交量条形图，右轴显示股价折线图，展示金融数据的双维度变化。

### 练习5: GridSpec 自定义布局
大学招生情况综合展示，上方跨越两列的折线图展示年度总招生趋势，下方左侧饼图展示学院占比，右侧条形图展示具体人数。

## 🔧 自定义扩展

### 添加新的配色方案
在 `colorSchemes` 对象中添加新的配色配置：

```javascript
const newScheme = {
    exercise1: { watch: '...', headset: '...' },
    exercise2: { male: '...', female: '...' },
    exercise4: { volume: '...', price: '...' },
    exercise5: { line: '...', pie: [...] }
};
```

### 添加新的数据编辑
1. 在HTML中添加输入控件
2. 创建对应的更新函数
3. 实现数据验证和图表更新逻辑

## 🌟 特色亮点

- **无依赖**: 单HTML文件，无需额外安装
- **高性能**: Chart.js提供流畅的渲染性能
- **用户友好**: 直观的界面设计，易于操作
- **教育价值**: 帮助理解matplotlib布局概念
- **实用性强**: 可作为数据可视化学习工具

## 🤝 贡献指南

欢迎提交Issues和Pull Requests：

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

## 📞 联系方式

如有问题或建议，请通过以下方式联系：

- 📧 邮箱: [your-email@example.com]
- 🐛 Issues: [GitHub Issues](https://github.com/9-y-14/y05/issues)
- 💬 讨论: [GitHub Discussions](https://github.com/9-y-14/y05/discussions)

## 🙏 致谢

- [Chart.js](https://www.chartjs.org/) - 强大的图表库
- [Matplotlib](https://matplotlib.org/) - 原始图表设计灵感
- [Google Fonts](https://fonts.google.com/) - 优质字体资源

---

⭐ 如果这个项目对你有帮助，请给它一个Star！

🚀 [在线演示](https://9-y-14.github.io/y05/) | 📥 [下载源码](https://github.com/9-y-14/y05/archive/refs/heads/main.zip)