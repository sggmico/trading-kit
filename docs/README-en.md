# Trading Kit

> A lightweight, easy-to-use cryptocurrency quantitative trading platform

## 🎯 Project Overview

**Trading Kit** is a full-stack quantitative trading platform built with Node.js and TypeScript, designed for cryptocurrency trading automation. The project follows a monorepo architecture with modular design for maximum flexibility and scalability.

### Core Features

- 🎯 **Practical First**: Focus on core functionalities that work
- 📊 **Rich Visualization**: Powerful frontend with real-time charts
- 🔧 **Highly Extensible**: Modular design for easy strategy addition
- 📱 **Multi-platform**: Web dashboard + mobile notifications
- 🚀 **Quick Start**: Comprehensive documentation for beginners

## 📦 Project Structure

```
trading-kit/
├── packages/
│   ├── core/          # Core trading engine
│   ├── api/           # REST API service
│   ├── web/           # Web management interface
│   ├── strategies/    # Trading strategies
│   └── shared/        # Shared types and utilities
├── docker/            # Docker configurations
├── scripts/           # Utility scripts
└── docs.local/        # Local documentation (gitignored)
```

## 🚀 Quick Start

### Prerequisites

- Node.js >= 18.0.0
- pnpm >= 8.0.0
- PostgreSQL (or MongoDB)
- Redis

### Installation

```bash
# Install dependencies
pnpm install

# Copy environment variables
cp .env.example .env
# Edit .env with your configuration

# Build all packages
pnpm build

# Start development
pnpm dev
```

### Running the Application

```bash
# Development mode (all packages)
pnpm dev

# Build for production
pnpm build

# Run tests
pnpm test

# Lint code
pnpm lint
```

## 🛠️ Technology Stack

### Backend
- **Runtime**: Node.js 18+ (LTS)
- **Language**: TypeScript 5+
- **Framework**: Express.js / Fastify
- **ORM**: Prisma / TypeORM
- **Task Scheduler**: node-cron

### Frontend
- **Framework**: React 18 + Vite
- **UI Library**: Ant Design
- **Charts**: Lightweight Charts
- **State Management**: Zustand
- **Data Fetching**: SWR

### Infrastructure
- **Database**: PostgreSQL / MongoDB
- **Cache**: Redis
- **Package Manager**: pnpm
- **Monorepo Tool**: Turborepo
- **Deployment**: Docker

### Core Libraries
- **Exchange API**: CCXT
- **Technical Indicators**: technicalindicators
- **Logging**: Winston

## 📚 Documentation

Detailed documentation is coming soon:

- Strategy Development Guide (coming soon)
- API Reference (coming soon)
- Deployment Guide (coming soon)

## 🏗️ Development Roadmap

### Phase 1: Foundation (Weeks 1-2) ✅
- [x] Project structure setup
- [x] Development environment configuration
- [x] Git repository initialization
- [x] Basic tooling (TypeScript, ESLint, Prettier)

### Phase 2: Exchange Integration (Weeks 3-4)
- [ ] CCXT exchange adapter
- [ ] Binance API integration
- [ ] K-line data collector
- [ ] WebSocket real-time data

### Phase 3: Strategy Engine (Weeks 5-9)
- [ ] Strategy framework
- [ ] Technical indicators library
- [ ] Sample strategies (MA Cross, RSI, Grid)
- [ ] Backtesting engine

### Phase 4: Web Interface (Weeks 10-15)
- [ ] Dashboard
- [ ] Strategy management
- [ ] Backtesting UI
- [ ] Real-time monitoring

### Phase 5: Live Trading (Weeks 16-18)
- [ ] Order management
- [ ] Position management
- [ ] Risk control
- [ ] Notification system

### Phase 6: Production (Weeks 19-24)
- [ ] Testing and optimization
- [ ] Documentation
- [ ] Deployment
- [ ] Iteration

## ⚠️ Risk Warning

**IMPORTANT**: Cryptocurrency trading involves significant risk. This software is provided for educational and research purposes only.

- Always start with small capital
- Use testnet for initial testing
- Never invest more than you can afford to lose
- Past performance does not guarantee future results

## 📄 License

MIT License - see [LICENSE](LICENSE) file for details

## 🤝 Contributing

Contributions are welcome! Please read our contributing guidelines before submitting PRs.

## 📧 Contact

For questions and support, please open an issue on GitHub.

---

**Happy Trading! 🚀**
