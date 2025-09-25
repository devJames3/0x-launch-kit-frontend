# 0x Launch Kit Frontend

## 🚀 Project Overview
This is the 0x Launch Kit Frontend project - a React-based DEX (Decentralized Exchange) interface built with TypeScript and Redux.

## 📋 Recent Changes & Fixes

### Node.js Version Compatibility
- **Issue**: Original setup failed with Node 18 due to native module build errors
- **Solution**: Switched to Node 16.20.2 for compatibility with legacy dependencies
- **Status**: ✅ Resolved

### Package Manager Migration
- **Issue**: Yarn installation failed due to network timeouts and native module conflicts
- **Solution**: Migrated to npm with specific configurations
- **Status**: ✅ Resolved

### Environment Configuration
- **Issue**: Cross-platform environment variable syntax not working on Windows
- **Solution**: Updated package.json to use `cross-env` for PORT setting
- **Status**: ✅ Resolved

### Network Configuration & Contract Deployment
- **Issue**: "Wrong network: switch to Mainnet" error when connecting MetaMask to Ganache
- **Root Cause**: Frontend expects specific network ID/chain ID that must match deployed 0x contracts
- **Solution**: Align network IDs between frontend (.env), MetaMask, and Ganache configuration
- **Status**: ✅ Resolved

### Babel Jest Version Conflict
- **Issue**: React Scripts required babel-jest ^24.9.0 but found 29.7.0
- **Solution**: Added `SKIP_PREFLIGHT_CHECK=true` to .env file
- **Status**: ✅ Resolved

## 🛠️ Current Setup

### Prerequisites
- **Node.js**: v16.20.2 (required for native module compatibility)
- **npm**: v8.19.4
- **Package Manager**: npm (not yarn)

### Environment Variables
The project uses a `.env` file with the following key configurations:

**For Ganache with 0x contracts deployed (recommended):**
```
REACT_APP_RELAYER_URL='http://localhost:3000/sra/v3'
REACT_APP_RELAYER_WS_URL='ws://localhost:3000/sra/v3'
REACT_APP_NETWORK_ID=50
REACT_APP_CHAIN_ID=1337
SKIP_PREFLIGHT_CHECK=true
```

**For custom Ganache (1337/1337) - requires manual contract deployment:**
```
REACT_APP_RELAYER_URL='http://localhost:3000/v3'
REACT_APP_RELAYER_WS_URL='ws://localhost:3000/'
REACT_APP_NETWORK_ID=1337
REACT_APP_CHAIN_ID=1337
SKIP_PREFLIGHT_CHECK=true
```

## 🚀 Getting Started

### 1. Install Dependencies
```bash
npm install --no-optional --legacy-peer-deps
```

### 2. Start Development Server
```bash
# Option 1: Using .env file (recommended)
npm start

# Option 2: Inline environment variables (Git Bash)
REACT_APP_NETWORK_ID=1337 REACT_APP_CHAIN_ID=1337 SKIP_PREFLIGHT_CHECK=true npm start

# Option 3: PowerShell
$env:REACT_APP_NETWORK_ID="1337"; $env:REACT_APP_CHAIN_ID="1337"; $env:SKIP_PREFLIGHT_CHECK="true"; npm start
```
- Server runs on: http://localhost:3001
- Uses cross-env for Windows compatibility

### 3. Build for Production
```bash
npm run build
```

### 4. Run Tests
```bash
npm test
```

## 📁 Project Structure

```
0x-launch-kit-frontend/
├── src/                    # Source code
├── public/                 # Static assets
├── package.json           # Dependencies and scripts
├── .env                   # Environment variables
├── tsconfig.json          # TypeScript configuration
└── FRONTEND_GUIDE.md      # This guide
```

## ⚠️ Known Issues & Workarounds

### 1. Native Module Build Failures
- **Issue**: Some optional native modules (sha3, node-hid, scrypt, usb) fail to build
- **Workaround**: Install with `--no-optional` flag
- **Impact**: Minimal - these are optional dependencies

### 2. Deprecated Dependencies
- **Issue**: Many packages show deprecation warnings
- **Status**: Expected for this legacy project
- **Action**: Monitor for security updates

### 3. Node Version Warnings
- **Issue**: Some packages prefer Node 18+
- **Status**: Non-blocking warnings
- **Action**: Continue with Node 16 for stability

### 4. Network Configuration Mismatch
- **Issue**: "Wrong network: switch to Mainnet" error when MetaMask network doesn't match frontend expectations
- **Root Cause**: Frontend checks `web3Wrapper.getNetworkIdAsync() !== NETWORK_ID` and sets Web3State.Error
- **Workaround**: Ensure MetaMask network ID matches `REACT_APP_NETWORK_ID` in .env
- **Impact**: Blocks wallet connection and trading functionality

### 5. Missing 0x Contracts
- **Issue**: "Cannot read properties of undefined (reading 'getBatchBalancesAndAssetProxyAllowances')" error
- **Root Cause**: Ganache lacks deployed 0x contracts (Exchange, DevUtils, ERC20Proxy, etc.)
- **Workaround**: Use backend with pre-deployed contracts or deploy 0x contracts manually
- **Impact**: Prevents token balance fetching and trading operations

## 🔧 Troubleshooting

### If npm start fails:
1. Check Node version: `node -v` (should be 16.20.2)
2. Verify .env file has `SKIP_PREFLIGHT_CHECK=true`
3. Try: `$env:SKIP_PREFLIGHT_CHECK="true"; npm start`

### If dependencies fail to install:
1. Clear cache: `npm cache clean --force`
2. Remove node_modules: `rm -rf node_modules`
3. Reinstall: `npm install --no-optional --legacy-peer-deps`

### If port 3001 is busy:
- The app will automatically suggest an alternative port
- Or manually set: `cross-env PORT=3002 npm start`

### If you see "Wrong network: switch to Mainnet":
1. Check your .env file has correct `REACT_APP_NETWORK_ID` and `REACT_APP_CHAIN_ID`
2. Ensure MetaMask is connected to the matching network
3. For Ganache: RPC URL `http://127.0.0.1:8545`, Chain ID `1337`
4. Hard refresh the page after changing network settings

### If you see "Cannot read properties of undefined" errors:
1. Your Ganache lacks 0x contracts (Exchange, DevUtils, etc.)
2. Use the recommended backend with pre-deployed contracts
3. Or deploy 0x contracts manually to your Ganache instance
4. Ensure relayer is running at the URL specified in `REACT_APP_RELAYER_URL`

## 📦 Key Dependencies

### Core Framework
- React 16.8.6
- TypeScript 3.2.4
- Redux 4.0.1

### 0x Protocol
- @0x/connect ^6.0.0
- @0x/contract-wrappers ^13.0.0
- @0x/order-utils ^9.0.0
- @0x/orderbook ^1.0.0

### UI Components
- styled-components ^4.1.3
- react-router-dom ^4.3.1
- recharts ^1.6.2

## 🔄 Development Workflow

### Code Quality
- **Linting**: `npm run lint`
- **Formatting**: `npm run prettier`
- **Type Checking**: `npm run build:tsc`

### Testing
- **Unit Tests**: `npm test`
- **Coverage**: `npm run test-once`

## 📝 Notes for Team

1. **Always use Node 16.20.2** - newer versions cause build issues
2. **Use npm, not yarn** - project has been configured for npm
3. **Keep .env file updated** - contains critical configuration
4. **Monitor for security updates** - many dependencies are deprecated
5. **Test on Windows** - project has Windows-specific configurations
6. **Network alignment is critical** - frontend, MetaMask, and Ganache network IDs must match
7. **0x contracts required** - Ganache must have deployed 0x contracts for full functionality
8. **Use recommended backend** - includes pre-deployed contracts and relayer for easier setup

## 🆘 Support

### Common Commands
```bash
# Check Node version
node -v

# Check npm version
npm -v

# View environment variables
type .env

# Check running processes on port 3001
netstat -ano | findstr :3001
```

### Logs Location
- Development server logs appear in terminal
- Build logs in terminal output
- No separate log files



