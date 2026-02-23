# FundRep

Investor performance oracle for the Stacks blockchain. FundRep tracks portfolio activity, evaluates deal quality, and computes compound benchmark scores to provide a transparent, on-chain reputation layer for investors.

---

## Description

FundRep is a Clarity smart contract that functions as a decentralized investor performance oracle. It records investment activity, scores deal outcomes, and produces compound benchmark metrics that reflect an investor's historical performance. The data is stored on-chain, making it auditable and resistant to manipulation.

---

## Features

- On-chain portfolio tracking per investor principal
- Deal registration and quality scoring
- Compound benchmark score calculation based on historical performance
- Read-only oracle functions for integration with other contracts
- Administrative controls for score parameters and data integrity

---

## Contract Functions

### Public Functions

| Function | Parameters | Purpose |
|---|---|---|
| `register-deal` | `deal-id uint`, `investor principal`, `amount uint`, `category (string-ascii 64)` | Records a new investment deal associated with an investor |
| `update-deal-outcome` | `deal-id uint`, `outcome-score uint` | Updates the quality score for a completed deal |
| `update-portfolio` | `investor principal`, `asset-id uint`, `value uint` | Updates the tracked value of an asset in an investor's portfolio |
| `remove-portfolio-asset` | `investor principal`, `asset-id uint` | Removes an asset entry from an investor's portfolio |
| `set-benchmark-params` | `weight-deal uint`, `weight-volume uint`, `weight-frequency uint` | Sets the weighting parameters used in compound benchmark score calculation |
| `initialize` | none | Initializes contract state and default benchmark parameters |

### Read-Only Functions

| Function | Parameters | Purpose |
|---|---|---|
| `get-investor-score` | `investor principal` | Returns the compound benchmark score for a given investor |
| `get-deal` | `deal-id uint` | Returns full details of a registered deal |
| `get-portfolio` | `investor principal` | Returns the full portfolio map for an investor |
| `get-portfolio-asset` | `investor principal`, `asset-id uint` | Returns the value of a specific asset in an investor's portfolio |
| `get-benchmark-params` | none | Returns the current weighting parameters for score calculation |
| `get-deal-count` | `investor principal` | Returns the total number of deals associated with an investor |
| `get-total-volume` | `investor principal` | Returns the total investment volume across all deals for an investor |

### Private Functions

| Function | Parameters | Purpose |
|---|---|---|
| `calculate-compound-score` | `investor principal` | Computes the weighted compound benchmark score for an investor |
| `validate-score` | `score uint` | Validates that a score value falls within the acceptable range |
| `is-authorized` | `caller principal` | Checks whether the calling principal has administrative privileges |

---

## Data Structures

### deals map
Stores deal records keyed by `deal-id`.