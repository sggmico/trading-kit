# Trading Kit

> 轻量级、易用的加密货币量化交易平台

[English](docs/README-en.md) | 中文

## 🎯 项目概述

**Trading Kit** 是一个基于 Node.js 和 TypeScript 构建的全栈量化交易平台，专为加密货币交易自动化而设计。项目采用 monorepo 架构，模块化设计，具有最大的灵活性和可扩展性。

### 核心特性

- 🎯 **实用至上**：专注于真正有效的核心功能
- 📊 **丰富可视化**：强大的前端界面，实时图表展示
- 🔧 **高度可扩展**：模块化设计，轻松添加新策略
- 📱 **多平台支持**：Web 仪表板 + 移动端通知
- 🚀 **快速上手**：完整的新手文档指南

## 📦 项目结构

```
trading-kit/
├── packages/
│   ├── core/          # 核心交易引擎
│   ├── api/           # REST API 服务
│   ├── web/           # Web 管理界面
│   ├── strategies/    # 交易策略
│   └── shared/        # 共享类型和工具
├── docker/            # Docker 配置
├── scripts/           # 实用脚本
├── docs/              # 项目文档
└── docs.local/        # 本地文档 (gitignored)
```

## 🚀 快速开始

### 环境要求

- Node.js >= 18.0.0
- pnpm >= 8.0.0
- PostgreSQL (或 MongoDB)
- Redis

### 安装步骤

```bash
# 安装依赖
pnpm install

# 复制环境变量配置
cp .env.example .env
# 编辑 .env 文件，配置你的参数

# 构建所有包
pnpm build

# 启动开发环境
pnpm dev
```

### 运行应用

```bash
# 开发模式（所有包）
pnpm dev

# 生产构建
pnpm build

# 运行测试
pnpm test

# 代码检查
pnpm lint
```

## 🛠️ 技术栈

### 后端技术
- **运行时**：Node.js 18+ (LTS)
- **开发语言**：TypeScript 5+
- **Web 框架**：Express.js / Fastify
- **ORM**：Prisma / TypeORM
- **任务调度**：node-cron

### 前端技术
- **框架**：React 18 + Vite
- **UI 组件库**：Ant Design
- **图表库**：Lightweight Charts
- **状态管理**：Zustand
- **数据获取**：SWR

### 基础设施
- **数据库**：PostgreSQL / MongoDB
- **缓存**：Redis
- **包管理器**：pnpm
- **Monorepo 工具**：Turborepo
- **部署**：Docker

### 核心依赖
- **交易所 API**：CCXT
- **技术指标**：technicalindicators
- **日志系统**：Winston

## 📚 文档

详细文档位于 `docs/` 目录：

- [English Documentation](docs/README-en.md) - 英文文档
- 策略开发指南（即将推出）
- API 参考文档（即将推出）
- 部署指南（即将推出）

## 🏗️ 开发路线图

### 第一阶段：基础建设（第 1-2 周）✅
- [x] 项目结构搭建
- [x] 开发环境配置
- [x] Git 仓库初始化
- [x] 基础工具配置（TypeScript、ESLint、Prettier）

### 第二阶段：交易所集成（第 3-4 周）
- [ ] CCXT 交易所适配器
- [ ] 币安 API 集成
- [ ] K 线数据收集器
- [ ] WebSocket 实时数据

### 第三阶段：策略引擎（第 5-9 周）
- [ ] 策略框架
- [ ] 技术指标库
- [ ] 示例策略（均线交叉、RSI、网格）
- [ ] 回测引擎

### 第四阶段：Web 界面（第 10-15 周）
- [ ] 仪表板
- [ ] 策略管理
- [ ] 回测界面
- [ ] 实时监控

### 第五阶段：实盘交易（第 16-18 周）
- [ ] 订单管理
- [ ] 仓位管理
- [ ] 风险控制
- [ ] 通知系统

### 第六阶段：生产部署（第 19-24 周）
- [ ] 测试和优化
- [ ] 文档完善
- [ ] 部署上线
- [ ] 迭代优化

## 📈 交易策略

项目内置多种经典交易策略：

### 已实现策略
- **网格交易**：适合震荡行情的自动化交易
- **均线交叉**：基于移动平均线的趋势跟踪
- **RSI 背离**：基于相对强弱指数的反转策略

### 计划中策略
- **布林带策略**：基于波动率的交易信号
- **MACD 策略**：基于指数平滑移动平均的动量策略
- **自定义策略**：支持用户自定义策略开发

## 🔧 配置说明

### 环境变量配置

```bash
# 数据库配置
DATABASE_URL="postgresql://username:password@localhost:5432/trading_kit"

# Redis 配置
REDIS_URL="redis://localhost:6379"

# 交易所 API 配置
BINANCE_API_KEY="your_api_key"
BINANCE_SECRET_KEY="your_secret_key"

# 应用配置
NODE_ENV="development"
PORT=3000
```

### 交易所配置

支持多个主流交易所：

- **币安 (Binance)**：全球最大的加密货币交易所
- **欧易 (OKX)**：专业的数字资产交易平台
- **火币 (Huobi)**：老牌加密货币交易所
- **更多交易所**：通过 CCXT 支持 100+ 交易所

## 🧪 测试

```bash
# 运行所有测试
pnpm test

# 运行特定包的测试
pnpm test --filter=@trading-kit/core

# 运行测试覆盖率
pnpm test:coverage

# 运行 E2E 测试
pnpm test:e2e
```

## 📊 监控和日志

### 性能监控
- 实时交易数据监控
- 策略执行性能分析
- 系统资源使用情况

### 日志系统
- 结构化日志记录
- 多级别日志输出
- 日志轮转和归档

## 🔒 安全考虑

### API 密钥管理
- 环境变量存储
- 权限最小化原则
- 定期密钥轮换

### 风险控制
- 最大仓位限制
- 止损止盈设置
- 异常交易检测

## 🚀 部署指南

### Docker 部署

```bash
# 构建镜像
docker-compose build

# 启动服务
docker-compose up -d

# 查看日志
docker-compose logs -f
```

### 生产环境部署

```bash
# 生产构建
pnpm build

# 启动生产服务
pnpm start

# PM2 进程管理
pm2 start ecosystem.config.js
```

## ⚠️ 风险提示

**重要提醒**：加密货币交易存在重大风险。本软件仅供教育和研究目的使用。

- 请始终从小资金开始
- 首次使用请在测试网环境测试
- 永远不要投入超过你能承受损失的资金
- 过往表现不代表未来收益

## 🤝 贡献指南

欢迎贡献代码！请在提交 PR 之前阅读我们的贡献指南。

### 如何贡献

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

### 代码规范

- 遵循 ESLint 和 Prettier 配置
- 编写单元测试
- 更新相关文档
- 遵循 Conventional Commits 规范

## 📄 开源协议

本项目采用 MIT 协议 - 查看 [LICENSE](LICENSE) 文件了解详情

## 📞 联系我们

如有问题和建议，请在 GitHub 上提交 Issue。

### 社区

- **GitHub Issues**：问题反馈和功能建议
- **Discussions**：技术讨论和经验分享
- **Wiki**：详细文档和教程

## 🙏 致谢

感谢所有为本项目做出贡献的开发者和社区成员！

### 特别感谢

- [CCXT](https://github.com/ccxt/ccxt) - 统一的加密货币交易所 API
- [React](https://reactjs.org/) - 用户界面构建库
- [TypeScript](https://www.typescriptlang.org/) - JavaScript 的超集
- [Node.js](https://nodejs.org/) - JavaScript 运行时环境

---

**祝您交易愉快！🚀**

> 如果这个项目对您有帮助，请给我们一个 ⭐️ Star！