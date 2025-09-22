# CrossChainDAO

CrossChainDAO is a cross-chain AMM liquidity pool for Bitcoin DAO governance on Stacks blockchain. This decentralized autonomous organization manages cross-chain AMM liquidity pools with governance mechanisms for Bitcoin and Stacks integration.

## Features

### Core Functionality
- **AMM Liquidity Pools**: Create and manage automated market maker pools with configurable fee rates
- **Liquidity Provision**: Add and remove liquidity with LP token rewards and slippage protection
- **Token Swapping**: Efficient token swaps through AMM with fee collection
- **DAO Governance**: Decentralized proposal creation and voting system with token-weighted voting
- **Cross-Chain Bridges**: Register and manage cross-chain bridge connections
- **Treasury Management**: Automated treasury tracking and management

### Token System
- **DAO Tokens**: Governance tokens for voting rights and proposal creation
- **LP Tokens**: Liquidity provider tokens representing pool shares
- **Fungible Token Standard**: Full SIP-010 compatibility

### Governance Features
- **Proposal Creation**: Create governance proposals with various types (treasury, pool parameters, governance)
- **Voting System**: Token-weighted voting with time-bound voting periods
- **Proposal Threshold**: Minimum 1M DAO tokens required for proposal creation
- **Vote Tracking**: Comprehensive vote tracking and user participation records

## Technical Specifications

### Blockchain
- **Network**: Stacks Blockchain
- **Language**: Clarity Smart Contract Language
- **Version**: Clarity 2.0
- **Epoch**: 2.5

### Contract Architecture
- **Main Contract**: `CrossChainDAO.clar`
- **Token Standards**: SIP-010 Fungible Token
- **Storage**: Optimized map-based data structures for gas efficiency

### Key Constants
- **Minimum Liquidity**: 1,000 tokens
- **Voting Period**: 144 blocks (~24 hours)
- **Proposal Threshold**: 1,000,000 DAO tokens
- **Maximum Fee Rate**: 10% (1000 basis points)

## Installation

### Prerequisites
- [Clarinet](https://github.com/hirosystems/clarinet) - Stacks smart contract development tool
- [Node.js](https://nodejs.org/) v16 or higher
- [Git](https://git-scm.com/)

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd CrossChainDAO
   ```

2. **Navigate to contract directory**
   ```bash
   cd CrossChainDAO_contract
   ```

3. **Install dependencies**
   ```bash
   npm install
   ```

4. **Check contract syntax**
   ```bash
   clarinet check
   ```

5. **Run tests**
   ```bash
   npm run test
   ```

## Usage Examples

### Deploy Contract
```bash
clarinet deploy --devnet
```

### Interact with Contract (Examples)

#### Create a Liquidity Pool
```clarity
(contract-call? .CrossChainDAO create-pool
  'SP1H1733V5MZ3SZ9XRW9FKYGEZT0JDGEB8Y634C7R.token-a
  'SP1H1733V5MZ3SZ9XRW9FKYGEZT0JDGEB8Y634C7R.token-b
  u300) ;; 3% fee rate
```

#### Add Liquidity
```clarity
(contract-call? .CrossChainDAO add-liquidity
  'SP1H1733V5MZ3SZ9XRW9FKYGEZT0JDGEB8Y634C7R.token-a
  'SP1H1733V5MZ3SZ9XRW9FKYGEZT0JDGEB8Y634C7R.token-b
  u1000000  ;; amount-a
  u2000000  ;; amount-b
  u950000)  ;; min-lp-tokens
```

#### Swap Tokens
```clarity
(contract-call? .CrossChainDAO swap-tokens
  'SP1H1733V5MZ3SZ9XRW9FKYGEZT0JDGEB8Y634C7R.token-a
  'SP1H1733V5MZ3SZ9XRW9FKYGEZT0JDGEB8Y634C7R.token-b
  u500000   ;; amount-in
  u450000)  ;; min-amount-out
```

#### Create Governance Proposal
```clarity
(contract-call? .CrossChainDAO create-proposal
  "Pool Fee Update"
  "Proposal to reduce trading fees from 3% to 2.5% for increased volume"
  u1) ;; proposal-type: pool-params
```

#### Vote on Proposal
```clarity
(contract-call? .CrossChainDAO vote-on-proposal
  u1    ;; proposal-id
  true) ;; vote-for
```

## Contract Functions Documentation

### Public Functions

#### DAO Token Management
- `mint-dao-tokens(recipient, amount)` - Mint DAO tokens (owner only)
- `transfer-dao-tokens(recipient, amount)` - Transfer DAO tokens

#### Liquidity Pool Functions
- `create-pool(token-a, token-b, fee-rate)` - Create new liquidity pool (owner only)
- `add-liquidity(token-a, token-b, amount-a, amount-b, min-lp-tokens)` - Add liquidity to pool
- `remove-liquidity(token-a, token-b, lp-tokens, min-amount-a, min-amount-b)` - Remove liquidity from pool
- `swap-tokens(token-in, token-out, amount-in, min-amount-out)` - Swap tokens through AMM

#### Governance Functions
- `create-proposal(title, description, proposal-type)` - Create governance proposal
- `vote-on-proposal(proposal-id, vote-for)` - Vote on active proposal

#### Cross-Chain Functions
- `register-bridge(chain-identifier, bridge-address, fee-rate)` - Register cross-chain bridge (owner only)

### Read-Only Functions

#### Information Retrieval
- `get-dao-token-balance(user)` - Get user's DAO token balance
- `get-pool-info(token-a, token-b)` - Get liquidity pool information
- `get-lp-balance(user, token-a, token-b)` - Get user's LP token balance
- `get-proposal(proposal-id)` - Get proposal details
- `get-user-vote(user, proposal-id)` - Get user's vote on proposal
- `get-bridge-info(chain-identifier)` - Get cross-chain bridge information
- `get-dao-treasury()` - Get current treasury balance

#### Calculations
- `calculate-swap-output(token-in, token-out, amount-in)` - Calculate swap output amount

### Error Codes
- `ERR-NOT-AUTHORIZED (100)` - Unauthorized access
- `ERR-INSUFFICIENT-BALANCE (101)` - Insufficient token balance
- `ERR-INVALID-AMOUNT (102)` - Invalid amount specified
- `ERR-POOL-NOT-EXISTS (103)` - Liquidity pool does not exist
- `ERR-ALREADY-VOTED (104)` - User has already voted on proposal
- `ERR-PROPOSAL-EXPIRED (105)` - Proposal voting period has ended
- `ERR-PROPOSAL-NOT-ACTIVE (106)` - Proposal is not active
- `ERR-INVALID-POOL (107)` - Invalid pool configuration
- `ERR-SLIPPAGE-EXCEEDED (108)` - Transaction exceeds slippage tolerance

## Deployment Guide

### Development Environment (Devnet)
```bash
clarinet integrate
```

### Testnet Deployment
1. Configure testnet settings in `settings/Testnet.toml`
2. Fund deployer address with STX tokens
3. Deploy using Clarinet:
   ```bash
   clarinet deploy --testnet
   ```

### Mainnet Deployment
1. Configure mainnet settings in `settings/Mainnet.toml`
2. Ensure sufficient STX for deployment fees
3. Thoroughly test on testnet before mainnet deployment
4. Deploy using Clarinet:
   ```bash
   clarinet deploy --mainnet
   ```

## Testing

### Run Test Suite
```bash
npm run test
```

### Test with Coverage Report
```bash
npm run test:report
```

### Watch Mode for Development
```bash
npm run test:watch
```

### Test Structure
- **Unit Tests**: Located in `tests/CrossChainDAO.test.ts`
- **Framework**: Vitest with Clarinet SDK
- **Coverage**: Full function coverage testing
- **Environment**: Simulated Stacks blockchain environment

## Security Notes

### Access Control
- **Owner Privileges**: Pool creation, bridge registration, and DAO token minting restricted to contract owner
- **Governance Guard**: Governance functions protected by token balance requirements
- **Vote Protection**: Prevents double voting and vote manipulation

### Economic Security
- **Slippage Protection**: Built-in slippage tolerance for liquidity operations
- **Fee Validation**: Maximum fee rates enforced (10% cap)
- **Minimum Liquidity**: Prevents dust attacks with minimum liquidity requirements
- **Proposal Threshold**: High threshold (1M tokens) prevents spam proposals

### Smart Contract Security
- **Input Validation**: Comprehensive parameter validation on all public functions
- **Integer Overflow Protection**: Safe arithmetic operations throughout
- **State Consistency**: Atomic operations ensure consistent state updates
- **Error Handling**: Comprehensive error codes and graceful failure handling

### Best Practices
- **Audit Recommendation**: Professional security audit recommended before mainnet deployment
- **Gradual Rollout**: Consider phased deployment with increasing limits
- **Emergency Procedures**: Implement pause/emergency stop mechanisms for critical situations
- **Regular Monitoring**: Continuous monitoring of pool health and governance activities

### Known Considerations
- **Cross-Chain Risk**: Bridge integrations introduce additional security vectors
- **Governance Attacks**: Large token holders could potentially influence governance
- **MEV Protection**: Consider MEV protection mechanisms for trading functions
- **Liquidity Risk**: Ensure adequate liquidity depth before enabling high-volume trading

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add comprehensive tests
5. Submit a pull request

## License

This project is licensed under the ISC License.

## Support

For technical support and questions:
- Review the contract documentation
- Check existing issues in the repository
- Create new issues for bugs or feature requests

---

**Disclaimer**: This smart contract has not been audited. Use at your own risk. Always conduct thorough testing and consider professional security audits before deploying to mainnet.