# kennwii — 个人简历/作品集站点

一个基于纯 HTML/CSS/JavaScript 构建的单页个人简历与作品集展示网站，面向 Java 后端开发岗位求职。

##  技术栈

- **HTML5** — 语义化标签
- **CSS3** — Custom Properties（CSS 变量）、Grid/Flexbox 布局、动画与过渡
- **JavaScript (Vanilla)** — 无框架依赖，原生 JS 实现全部交互
- **Google Fonts** — Inter、Noto Sans SC、JetBrains Mono 字体

##  功能特性

### 页面结构

| 页面 | 内容 |
|------|------|
| **Home** | 欢迎卡片、快速入口四宫格、横向滚动画廊 |
| **简历** | 基本信息、教育经历、技能清单、项目经历、个人优势、证书与语言能力 |
| **项目** | 6 个项目卡片（瀑布流布局）、分类筛选、详情弹窗、场景展示大卡片 |
| **联系** | 邮箱/手机/GitHub/所在地、表单提交（含前端校验） |
| **其他** | 手风琴折叠模块（随笔、图集、素材、杂项收藏）、彩蛋全屏画廊 |

### 交互与视觉

- 🌓 **亮/暗主题切换** — 基于 CSS 变量 + `localStorage` 持久化，覆盖全部组件
- 📱 **响应式设计** — 桌面 / 平板 / 手机三端适配，含汉堡菜单
- 🎨 **Precision Layer 配色系统** — 克制阴影、柔和圆角、马卡龙技能标签
- ⌨️ **打字机效果** — 首页标题逐字打印动画
- 🖱️ **鼠标同心圆涟漪 Canvas** — 跟随鼠标的动态装饰背景
- 🔍 **项目筛选** — 全部 / 后端开发 / 前端设计 / 数据分析
- 📂 **项目详情弹窗** — 支持键盘左右箭头切换、像素/柔光双风格
- 🖼️ **全屏画廊弹窗** — 彩蛋触发，ESC/点击背景关闭
- 📜 **滚动视差** — IntersectionObserver 驱动的淡入动画
- 🏷️ **导航激活高亮** — 滚动时自动更新当前 section 对应的导航项
- ⏱️ **动画偏好适配** — `prefers-reduced-motion: reduce` 媒体查询
- 🎮 **自定义滚动条** — 渐变色主题滚动条

### 表单

- 内联校验：姓名/邮箱格式/留言内容实时验证
- 错误提示动画与输入框边框联动

##  项目结构

```
个人html设计/
├── index.html          # 主页面（HTML + CSS + JS 全部内联）
├── images/             # 图片资源目录
│   ├── 🌂_1.jpg        # 头像/Logo
│   ├── 外星人1.jpg     # 项目配图
│   ├── 外星人2.jpg     # 项目配图
│   ├── 飞天小女警1~5.jpg # 项目/画廊配图
│   └── ...
└── README.md
```

##  作品展示

| 项目 | 技术栈 | 类型 |
|------|--------|------|
| **Homie 智能租房决策辅助系统** | Spring Boot 3.2 + Vue 3 + MySQL + Redis + WebSocket + Docker | 后端开发 |
| **Sky Take-Out 餐饮管理系统** | Spring Boot 2.7 + MyBatis + MySQL + Redis + uni-app | 后端开发 |
| **红楼梦人物图谱 Android 应用** | Java + AndroidX + SQLite + Canvas | 后端开发 |
| **Digital Dunhuang 数字敦煌** | HTML/CSS + JavaScript | 前端/设计 |
| **BadDebt Prediction 坏账风险预测** | Python + Scikit-learn + Pandas | 数据分析 |
| **NBA Player Analysis 球员分析** | Python + K-Means + Matplotlib | 数据分析 |

## 🔧 本地运行

直接用浏览器打开 `index.html` 即可，无需构建工具或本地服务器。

```bash
# 方式一：直接打开
start index.html

# 方式二：使用任意静态服务器（可选）
npx serve .
# 或
python -m http.server 8080
```

##  简历摘要

- **姓名**：kennwii
- **学校**：中南财经政法大学 · 计算机科学与技术（2023-2027）
- **GPA**：3.5/4（86/100）
- **技能**：Java、Spring Boot、MyBatis、MySQL、Redis、Git/Maven、Android、Python
- **语言**：CET-4（大学英语四级）、JLPT N2（日语能力考试二级）
- **求职意向**：Java 后端开发

##  浏览器兼容性

现代浏览器（Chrome、Firefox、Safari、Edge）均支持。使用了 `backdrop-filter`、CSS Grid、IntersectionObserver 等特性，IE 不支持。

##  许可证

个人作品，仅供展示参考。

---

© 2026 kennwii · [GitHub](https://github.com/kennwii)
