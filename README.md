# 上海跑步 - Shanghai Running

一个专为上海跑步爱好者设计的智能跑步应用，提供路线推荐、安全监控、GPS定位等功能。

##  项目介绍

上海跑步是一个现代化的Web应用，专门为在上海的跑步爱好者打造。应用集成了高精度GPS定位、智能路线推荐、女性安全保护、跑步数据统计等多项功能，为用户提供安全、便捷、智能的跑步体验。

##  功能特性

###  智能地图功能
- **高精度GPS定位**：集成高德地图API，提供精确的位置服务
- **GPS信号质量检测**：实时显示GPS信号强度和定位精度
- **位置校正功能**：支持手动调整定位位置，提供预设常用地点
- **精度圆圈显示**：可视化GPS定位精度范围

###  跑步核心功能
- **实时跑步追踪**：记录跑步路线、距离、时间、配速等数据
- **路线推荐**：基于用户偏好和历史数据推荐最佳跑步路线
- **跑步统计**：详细的跑步数据分析和历史记录
- **挑战系统**：设置跑步目标和参与社区挑战

###  女性安全保护
- **安全评估**：对跑步路线进行安全等级评估
- **安全监控**：实时监控跑步过程中的安全状况
- **紧急响应**：一键求助和紧急联系人通知
- **安全仪表板**：综合安全信息展示

###  用户系统
- **用户注册/登录**：完整的用户认证系统
- **个人资料管理**：自定义用户信息和偏好设置
- **社交功能**：与其他跑步者互动和分享

##  技术栈

### 前端技术
- **React 18** - 现代化的前端框架
- **TypeScript** - 类型安全的JavaScript超集
- **Vite** - 快速的构建工具和开发服务器
- **Tailwind CSS** - 实用优先的CSS框架
- **React Router** - 客户端路由管理

### 地图与定位
- **高德地图API** - 地图显示和地理服务
- **Geolocation API** - 浏览器原生定位功能
- **GPS信号处理** - 自定义GPS信号质量检测

### 状态管理
- **React Hooks** - 现代化的状态管理
- **Context API** - 全局状态共享
- **自定义Hooks** - 可复用的业务逻辑

### 开发工具
- **ESLint** - 代码质量检查
- **Prettier** - 代码格式化
- **TypeScript** - 静态类型检查

##  安装和运行

### 环境要求
- Node.js 16.0 或更高版本
- npm 或 yarn 包管理器

### 安装步骤

1. **克隆项目**
`ash
git clone https://github.com/lily666-hub/shanghai-run-code.git
cd shanghai-run-code
`

2. **安装依赖**
`ash
npm install
# 或
yarn install
`

3. **配置环境变量**
`ash
# 复制环境变量模板
cp .env.example .env

# 编辑 .env 文件，添加必要的API密钥
# VITE_AMAP_KEY=your_amap_api_key
`

4. **启动开发服务器**
`ash
npm run dev
# 或
yarn dev
`

5. **访问应用**
打开浏览器访问 http://localhost:5173

### 构建生产版本
`ash
npm run build
# 或
yarn build
`

##  项目结构

`
shanghai-run-code/
 src/
    components/          # 可复用组件
       common/         # 通用组件
       layout/         # 布局组件
       map/           # 地图相关组件
       ui/            # UI组件
    pages/              # 页面组件
       Home.tsx       # 首页
       Run.tsx        # 跑步页面
       Login.tsx      # 登录页面
       Register.tsx   # 注册页面
       Profile.tsx    # 个人资料
       Routes.tsx     # 路线管理
       Stats.tsx      # 统计数据
       WomenSafety.tsx # 女性安全
       ...
    hooks/              # 自定义Hooks
       useGPS.ts      # GPS定位Hook
       useAuth.ts     # 认证Hook
       ...
    services/           # API服务
    utils/              # 工具函数
    types/              # TypeScript类型定义
    constants/          # 常量配置
    config/             # 配置文件
    store/              # 状态管理
 public/                 # 静态资源
 package.json           # 项目配置
 vite.config.ts         # Vite配置
 tailwind.config.js     # Tailwind配置
 tsconfig.json          # TypeScript配置
 README.md              # 项目文档
`

##  主要功能模块

### GPS定位系统 (useGPS.ts)
- 高精度GPS定位
- 信号质量检测
- 位置校正功能
- 预设地点管理

### 地图组件 (RunningMapComponent.tsx)
- 高德地图集成
- 实时位置显示
- 路线绘制
- 精度圆圈显示

### 跑步追踪 (Run.tsx)
- 实时跑步数据记录
- 路线可视化
- 统计信息展示

### 安全系统
- 路线安全评估
- 实时安全监控
- 紧急响应机制

##  贡献指南

欢迎贡献代码！请遵循以下步骤：

1. Fork 项目
2. 创建功能分支 (git checkout -b feature/AmazingFeature)
3. 提交更改 (git commit -m 'Add some AmazingFeature')
4. 推送到分支 (git push origin feature/AmazingFeature)
5. 开启 Pull Request

##  许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

##  联系方式

- 项目链接: [https://github.com/lily666-hub/shanghai-run-code](https://github.com/lily666-hub/shanghai-run-code)
- 问题反馈: [Issues](https://github.com/lily666-hub/shanghai-run-code/issues)

##  致谢

- 高德地图API提供地图服务支持
- React社区提供的优秀开源组件
- 所有为项目贡献代码的开发者

---

**让我们一起在上海的街道上奔跑！**
