<!-- 项目 Git 地址：git@github.com:rick-peng-li/Bank_Management-web.git -->

# Bank_Management-web

一个面向银行业务场景的全栈管理系统，覆盖用户、员工、管理员三类角色，提供注册登录、人脸认证、账户资料、钱包与交易记录、存款与贷款流程、员工审核以及 AI CIBIL 评分等能力。

![项目预览](./client/public/screenshot.png)

## 项目简介

本项目采用前后端分离架构：

- 前端负责角色化页面展示、表单交互、交易视图、图表展示与人脸识别流程
- 后端负责用户认证、账户数据、贷款与交易接口、MongoDB 数据持久化与 AI 风险评分接口
- 系统内置用户、员工、管理员三类角色，不同角色拥有独立路由与页面能力

## 核心功能

- 用户注册、登录与基础身份认证
- 基于 face-api.js 的人脸识别登录流程
- 用户端个人资料、钱包、交易记录、存款、转账、贷款申请、打印历史等功能
- 员工端存款审核、贷款审核、用户查询、用户详情、CIBIL 评分查看
- 管理员端资料页、仪表盘、员工新增入口
- 基于 MongoDB 的业务数据存储
- 基于 Groq / OpenAI 兼容接口的 AI CIBIL 评分分析

## 架构与技术栈

### 前端

- React 19
- Vite 6
- React Router DOM 7
- Tailwind CSS 4
- Axios
- Chart.js + react-chartjs-2
- face-api.js
- react-webcam
- react-icons

### 后端

- Node.js
- Express 4
- MongoDB + Mongoose
- JWT
- bcryptjs
- cors
- multer
- OpenAI SDK（当前用于 Groq 兼容接口调用）

## 项目结构

```text
Bank_Management-web/
├─ client/                 # React + Vite 前端
│  ├─ public/              # 静态资源、截图、人脸模型文件
│  ├─ src/
│  │  ├─ components/       # 公共组件与角色组件
│  │  ├─ contexts/         # 认证、账户、余额等上下文状态
│  │  ├─ layouts/          # 页面布局
│  │  ├─ pages/            # admin / employee / public / user 页面
│  │  ├─ routes/           # 路由拆分
│  │  └─ utils/            # 工具函数
│  └─ package.json
├─ server/                 # Node + Express 后端
│  ├─ config/              # 数据库连接与配置
│  ├─ controllers/         # 业务控制器
│  ├─ middlewares/         # 中间件
│  ├─ models/              # MongoDB 数据模型
│  ├─ routes/              # 接口路由
│  ├─ utils/               # JWT、账号生成等工具
│  ├─ server.js            # 服务启动入口
│  └─ package.json
└─ run.bat                 # Windows 下一键启动前后端
```

## 角色与路由说明

### 公共模块

- `/`：首页
- `/register`：注册
- `/signin`：登录
- `/faceauth`：人脸认证

### 用户模块

- `/user/dashboard`：用户仪表盘
- `/user/profile`：个人资料
- `/user/wallet`：钱包
- `/user/transactions`：交易记录
- `/user/deposit`：存款
- `/user/mobpay`：移动支付
- `/user/loan-application`：贷款申请
- `/user/print-history`：历史记录导出/打印页

### 员工模块

- `/employee/profile`：员工资料
- `/employee/deposit`：存款审核
- `/employee/loan`：贷款审核
- `/employee/user-search`：用户查询
- `/employee/user-profile/d/:accountno`：用户详情
- `/employee/cibil-score/d/:accountno`：CIBIL 评分

### 管理员模块

- `/admin`：管理员资料页
- `/admin/dashboard`：管理仪表盘
- `/admin/employeeadd`：新增员工

## 环境配置

启动前请先准备 MongoDB，并按下述方式配置环境变量。

### 前端环境变量

文件：`client/.env`

```bash
VITE_API_URL=http://localhost:5000
```

### 后端环境变量

文件：`server/.env`

```bash
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
ADMIN_MAIL=admin@example.com
EMP_MAIL=employee@example.com
```

### AI 评分配置

当前 `server/routes/aiCibil.js` 直接引入 `server/env.js` 中的 `GROQ_API_KEY`。如果需要启用 AI CIBIL 功能，请自行提供该文件并导出对应变量。

```js
module.exports = {
  GROQ_API_KEY: 'your_groq_api_key',
};
```

## 启动方式

### 方式一：分别启动前后端

```bash
# 1. 安装前端依赖
cd client
npm install

# 2. 安装后端依赖
cd ../server
npm install
```

启动后端：

```bash
cd server
node server.js
```

启动前端：

```bash
cd client
npm run dev
```

默认访问地址：

- 前端：http://localhost:5173
- 后端：http://localhost:5000

### 方式二：Windows 一键启动

项目根目录提供了 `run.bat`，可分别拉起前端与后端窗口。

```bash
run.bat
```

## 常用命令

### 前端

```bash
cd client
npm run dev
npm run build
npm run lint
npm run preview
```

### 后端

```bash
cd server
node server.js
```

## 开发说明

- 前端接口基地址通过 `VITE_API_URL` 注入
- 前端路由按角色拆分为 Public、User、Employee、Admin 四组
- 后端默认开放 `/api/users` 与 `/api` 相关接口
- 人脸识别模型文件同时存在于前端 `public/models` 与后端 `models/global/facemodels`
- 当前后端 `package.json` 未定义正式启动脚本，因此 README 使用实际可运行的 `node server.js` 方式说明

## 预览截图

| 页面 | 截图 |
| --- | --- |
| 用户首页/仪表盘 | ![](./client/public/snap/screencapture-localhost-5173-user-dashboard-2025-03-27-17_17_19.png) |
| 用户交易记录 | ![](./client/public/snap/screencapture-localhost-5173-user-transactions-2025-03-27-17_18_12.png) |
| 用户钱包 | ![](./client/public/snap/screencapture-localhost-5173-user-wallet-2025-03-27-17_17_55.png) |
| 员工存款审核 | ![](./client/public/snap/screencapture-localhost-5173-employee-deposit-2025-03-27-17_24_12.png) |
| 员工 CIBIL 评分 | ![](./client/public/snap/screencapture-localhost-5173-employee-cibil-score-d-912407764003-2025-03-27-17_31_03.png) |

## License

本项目当前仓库内未补充完整许可证说明，如需开源分发，建议根据实际需求补充 License 文件。
