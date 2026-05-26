# Aave V3 Protocol Analysis

## Protocol Mental Model Research

## 1. Protocol Overview

### Problem

Traditional lending systems require intermediaries for:

  - credit underwriting
  - custody of assets
  - enforcement of repayment

Aave V3 replaces this with a non-custodial, overcollateralized lending system enforced by smart contracts.
```
  ### Users

  Actor	                        Role

  Suppliers	                    Provide liquidity
  Borrowers	                    Take overcollateralized loans
  Liquidators	                  Maintain solvency via arbitrage liquidation
  Governance	                  Controls risk + upgrades
  Oracles	                      Provide pricing data
  Integrators	                  Build applications on top
```
### Mechanism
Aave V3 operates as a pooled liquidity + collateralized debt system.

`Deposit → aToken Mint → Collateral Enable → Borrow → Interest Accrual → Repay/Liquidation`

### Architecture 

#### Aave V3 is modular:

  - Pool (core execution)
  - PoolConfigurator (risk parameters)
  - PoolAddressesProvider (registry + upgrade routing)
  - ACLManager (permissions)
  - ATokens (deposit representation)
  - DebtTokens (borrow representation)
  - Oracle system (pricing)
  - Interest Rate Strategies (rate logic)

 System is router-based, not monolithic

### Revenue Model
  - Borrow interest spread
  - Reserve factor (protocol share of interest)
  - Liquidation penalties

### Key Differentiator

Aave V3 introduces:

  - Isolation Mode (risk containment per asset)
  - E-Mode (capital efficiency for correlated assets)
  - Supply/Borrow caps
  - Cross-chain liquidity routing (Portal concept)
  - granular reserve-level risk configuration

## 2. Protocol Mental Model

## 2.1 Capital Model
  ### Value Flow
  Asset Deposit
      ↓
  Pool Reserve
      ↓
  aToken Mint (claim representation)
      ↓
  Collateral Enablement
      ↓
  Borrow Capacity Creation
      ↓
  Debt Token Mint
      ↓
  Asset Withdrawal to Borrower
      ↓
  Repayment or Liquidation
  
### Insight:
`Aave does NOT move assets permanently on borrow.`

Instead:

`liquidity is reallocated, while accounting tracks ownership via debt tokens.`

## 2.2 Actor Model

  Actors:

  - Supplier
  - Borrower
  - Liquidator
  - Pool
  - Oracle
  - aToken contract
  - DebtToken contract
  - PoolConfigurator
  - Governance

Interaction:

`User → Pool → (aToken / DebtToken)
Liquidator → Pool → Collateral swap
Oracle → Pool → Price input`

## 2.3 State Model 

Aave is not discrete-state driven — it is health-factor driven.

  - HF > 1      → Safe
  - HF ≈ 1      → At Risk
  - HF < 1      → Liquidatable

Liquidation triggers transition, not user action alone.

## 2.4 Authority Graph
  Governance
      ↓
  PoolAddressesProvider
      ↓
  PoolConfigurator
      ↓
  Reserve Parameters

Privileges:
  - listing assets
  - modifying collateral factors
  - adjusting caps
  - pausing markets
  - upgrading modules
  
## 2.5 Accounting Model 

Aave uses index-based accrual accounting.

#### Supplier side
  `Scaled Balance × Liquidity Index = Real Balance`
#### Borrow side
  `Scaled Debt × Borrow Index = Total Debt`

### Core components:
  - liquidityIndex
  - variableBorrowIndex
  - reserveFactor
  - accrued interest rate model
  
### Key Insight
Aave uses:

  `“lazy interest accrual via scaling indexes instead of per-block updates”`

## 2.6 Trust Boundaries

Aave trusts:
  - Oracle correctness (critical dependency)
  - Liquidator participation (economic assumption)
  - Governance safety (social trust layer)
  - ERC20 token correctness
  - Chain finality (no major reorgs affecting liquidation)
  
### Key Insight

Aave’s correctness depends on:
  `external price truth + economic actor participation`

## 2.7 Invariants

  - Collateral value ≥ adjusted debt value (liquidation threshold rule)
  - Debt tokens correctly represent outstanding obligation
  - aToken supply matches underlying deposits
  - Liquidation must be executable when HF < 1

## 2.8 Threat Model

1. #### Oracle failure

        → incorrect collateralization

2. #### MEV liquidation competition

       → uneven liquidation coverage

3. #### Liquidity fragmentation

       → failed withdrawals or slow liquidation

4. #### Governance misconfiguration

       → systemic risk introduction

5. #### Market volatility

      → rapid HF collapse

## 2.9 Exploit Paths

### Oracle distortion path
  Fake price → inflated borrowing → correction → insolvency risk
### Liquidity stress path
  High utilization → low liquidity → withdrawal failure → liquidation delay
### Parameter misconfiguration
  High collateral factor → excessive leverage → market crash → undercollateralization
### Liquidation failure (MEV-driven)
  HF < 1 → no liquidator incentives → delay → bad debt accumulation

 
 ## Final Correct Insight

Aave V3 is best modeled as:

`a modular, index-based accounting system where external price feeds and economic incentives continuously rebalance debt positions under risk segmentation constraints.`