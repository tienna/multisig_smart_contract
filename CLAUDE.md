# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an Aiken-based Cardano smart contract implementing an upgradable multi-signature wallet system. The contract enables multiple signers to collectively authorize transactions, with configurable thresholds and spending limits. The system uses a unique Multisig NFT to maintain contract state integrity and prevent replay attacks.

## Core Commands

### Building and Compilation
```bash
aiken build
```
Compiles all contract functions and runs unit tests.

### Testing
```bash
# Run all tests
aiken check

# Run specific test with pattern matching
aiken check -m test_function_name

# Run test with specific seed for reproducibility
aiken check -m test_function_name --seed=2209211554
```

### Development Tools
```bash
# Check compilation without running tests
aiken build --skip-tests
```

## Architecture Overview

### Core Contract Structure
- **Primary Validator**: `validators/multisig.ak` - Main contract with mint and spend endpoints
- **Validation Logic**: `lib/upgradable-multisig/multisig/validation.ak` - Core validation functions
- **Types**: `lib/upgradable-multisig/types.ak` - Data structures and type definitions
- **Utilities**: `lib/upgradable-multisig/multisig/utils.ak` - Helper functions for signature validation

### Contract Operations

The multisig validator supports two main endpoints:

1. **Mint Endpoint** (`MintMultisig` redeemer):
   - `InitMultiSig`: Creates the multisig contract and mints the unique NFT
   - `EndMultiSig`: Terminates the contract and burns the NFT

2. **Spend Endpoint** (`MultisigRedeemer` redeemer):
   - `Sign`: Authorizes fund transfers within spending limits
   - `Update`: Modifies signers, thresholds, or spending limits
   - `Remove`: Destroys the contract (alternative to EndMultiSig)

### Key Data Structures

**MultisigDatum** contains:
- `signers`: List of authorized public key hashes
- `threshold`: Minimum signatures required
- `fund_policy_id`/`fund_asset_name`: Asset type being managed
- `spending_limit`: Maximum amount transferable per transaction

### Validation Flow

1. **Signature Verification**: Uses `signed_within_threshold()` to verify sufficient authorized signatures
2. **NFT Integrity**: Ensures the unique Multisig NFT remains with the contract during updates
3. **Spending Limits**: Enforces maximum transfer amounts per transaction
4. **State Consistency**: Validates datum updates follow contract rules

### Dependencies

Key external libraries:
- `aiken-lang/stdlib` - Standard Aiken library
- `anastasia-labs/aiken-design-patterns` - Design patterns including singular_utxo_indexer
- `aiken-lang/fuzz` - Property-based testing framework
- `keyan-m/aiken-scott-utils` - Additional utility functions

### Testing Strategy

The project uses comprehensive property-based testing with 100+ randomized iterations per test case:
- **Happy Path Tests**: Validate successful operations (init, sign, update, end)
- **Negative Tests**: Ensure invalid operations are rejected
- **Fuzzy Testing**: Uses random inputs to test edge cases and robustness

### Contract Security Features

- **Unique NFT**: Prevents replay attacks and ensures contract uniqueness
- **Threshold Validation**: Configurable signature requirements (1 ≤ threshold ≤ signers)
- **Spending Limits**: Built-in protection against excessive withdrawals
- **Signer Authentication**: Cryptographic verification of all signatures
- **State Integrity**: Datum validation prevents unauthorized state changes

### File Organization

```
lib/upgradable-multisig/
├── types.ak                 # Core type definitions
├── multisig/
│   ├── validation.ak       # Main validation logic
│   └── utils.ak           # Helper functions
└── tests/
    ├── multisig.ak        # Test utilities
    └── tests.ak          # Main test suite
validators/
└── multisig.ak            # Primary contract validator
```

## Development Notes

- Contract uses Plutus V3 and Aiken compiler v1.1.10
- All administrative operations require cryptographic authorization
- The singular_utxo_indexer pattern ensures atomic operations
- Tests are reproducible using seed parameters for debugging
- Contract supports both locking (depositing) and unlocking (withdrawing) funds