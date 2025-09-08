# Layer 2 Scaling Smart Contract

A comprehensive Layer 2 scaling solution built in Clarity for the Stacks blockchain, implementing secure deposit/withdrawal mechanisms, batch processing, and fraud proof systems.

## Overview

This smart contract provides a Layer 2 scaling infrastructure that allows users to deposit STX tokens, perform off-chain transactions, and withdraw funds with security guarantees. The contract includes fraud detection mechanisms and operator controls to ensure system integrity.

## Features

### Core Functionality
- **Secure Deposits**: Users can deposit STX with minimum amount validation (1 STX minimum)
- **Time-Delayed Withdrawals**: 7-day withdrawal delay for security (1,008 blocks)
- **Balance Management**: Automatic balance tracking and validation
- **Batch Processing**: Merkle tree-based transaction batch commitments
- **Fraud Proofs**: Challenge system for invalid operations

### Security Features
- **Role-Based Access**: Separate owner and operator roles
- **Emergency Controls**: Contract pause functionality
- **Input Validation**: Comprehensive parameter checking
- **Time Locks**: Withdrawal delay protection against malicious operators

## Contract Structure

### Constants
- `WITHDRAWAL-DELAY`: 1,008 blocks (~7 days)
- `MIN-DEPOSIT`: 1,000,000 microSTX (1 STX)
- Error codes: 100-106 for different failure scenarios

### Data Storage
- `user-balances`: Track user L2 balances
- `withdrawal-requests`: Manage withdrawal queue
- `batch-commitments`: Store Merkle roots for batches
- `fraud-proofs`: Track challenge submissions

## Usage

### For Users

#### Deposit STX
```clarity
(contract-call? .l2-scaling deposit u1000000) ;; Deposit 1 STX
```

#### Request Withdrawal
```clarity
(contract-call? .l2-scaling request-withdrawal u500000) ;; Withdraw 0.5 STX
```

#### Process Withdrawal (after 7-day delay)
```clarity
(contract-call? .l2-scaling process-withdrawal u1) ;; Process request ID 1
```

#### Check Balance
```clarity
(contract-call? .l2-scaling get-user-balance 'SP1234...)
```

### For Operators

#### Commit Batch
```clarity
(contract-call? .l2-scaling commit-batch 0x1234... u100) ;; Commit batch with 100 txs
```

#### Update User Balances
```clarity
(contract-call? .l2-scaling batch-update-balances 
  (list {user: 'SP1234..., amount: u1000000}))
```

### For Challengers

#### Submit Fraud Proof
```clarity
(contract-call? .l2-scaling submit-fraud-proof u1 0xdeadbeef...)
```

## Security Model

### Withdrawal Security
1. **Request Phase**: User initiates withdrawal, balance is locked
2. **Challenge Period**: 7-day window for fraud detection
3. **Execution Phase**: Funds released after delay expires

### Fraud Detection
- Anyone can challenge invalid batches
- Proof submission system with cryptographic evidence
- Automatic operator slashing for proven fraud

### Access Controls
- **Owner**: Can update operators and pause contract
- **Operator**: Can commit batches and resolve proofs
- **Users**: Can deposit, withdraw, and challenge

## Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| 100 | ERR-UNAUTHORIZED | Caller lacks required permissions |
| 101 | ERR-INVALID-AMOUNT | Invalid transaction amount |
| 102 | ERR-INSUFFICIENT-BALANCE | User balance too low |
| 103 | ERR-INVALID-BATCH | Invalid batch parameters |
| 104 | ERR-WITHDRAWAL-DELAY | Withdrawal not yet available |
| 105 | ERR-INVALID-PROOF | Invalid fraud proof data |
| 106 | ERR-ALREADY-PROCESSED | Operation already completed |

## Deployment

### Prerequisites
- Stacks blockchain testnet/mainnet access
- Clarity CLI tools
- Sufficient STX for deployment

### Deployment Steps
1. Clone the contract code
2. Deploy using Clarity CLI:
```bash
clarinet deploy --network testnet
```
3. Initialize operator role if needed
4. Fund contract with initial STX for withdrawals

## Testing

### Unit Tests
```bash
clarinet test
```

### Integration Tests
- Test deposit/withdrawal flow
- Verify batch commitment process
- Test fraud proof mechanism
- Check access controls

## Gas Optimization

The contract is optimized for gas efficiency:
- Minimal storage operations
- Efficient data structures
- Batch processing capabilities
- Single-transaction operations where possible

## Limitations

- Maximum 50 balance updates per batch
- 256-byte limit on fraud proof data
- Operator trust required for batch validation
- 7-day withdrawal delay (security vs UX tradeoff)

## Security Considerations

⚠️ **Important Security Notes:**
- Always verify batch commitments off-chain
- Monitor for suspicious operator behavior
- Keep proof data for fraud challenges
- Never share private keys with operators

## Support

For issues or questions:
1. Check error codes in contract responses
2. Verify transaction parameters
3. Ensure sufficient balances and permissions
4. Review withdrawal timing requirements

