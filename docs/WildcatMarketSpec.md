# Wildcat V2 Market Contract Specification

This document is a self-contained specification of the Wildcat V2 market contract. It describes every piece of state, every state transition, and every invariant so that a reader can fully understand the protocol without reading the source code.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Key Concepts](#2-key-concepts)
3. [State](#3-state)
4. [Math Primitives](#4-math-primitives)
5. [Derived State Helpers](#5-derived-state-helpers)
6. [The State Update Procedure](#6-the-state-update-procedure)
7. [Function Specifications](#7-function-specifications)
8. [Withdrawal System Deep Dive](#8-withdrawal-system-deep-dive)
9. [Delinquency System Deep Dive](#9-delinquency-system-deep-dive)
10. [Interest and Fee Accrual Deep Dive](#10-interest-and-fee-accrual-deep-dive)
11. [Sanctions and Escrow](#11-sanctions-and-escrow)
12. [Hooks System](#12-hooks-system)
13. [Invariants](#13-invariants)

---

## 1. Overview

The Wildcat V2 market is an **uncollateralized, fixed-rate lending market** deployed as a single Solidity contract. A **borrower** creates the market, **lenders** deposit an ERC-20 underlying asset and receive rebasing market tokens in return, and the borrower can withdraw (borrow) deposited assets up to a limit defined by reserve ratio requirements.

The market token is itself an ERC-20 whose `balanceOf` and `totalSupply` automatically grow over time as interest accrues. Internally this is achieved through a **scale factor** rather than explicit balance updates.

Withdrawals are processed through a **batching system**: lenders queue withdrawal requests that are grouped into time-bounded batches. When a batch expires, available liquidity is allocated to it. If liquidity is insufficient, the batch enters an **unpaid queue** and is paid in FIFO order as funds become available.

The contract is composed of four inherited sub-contracts:
- `WildcatMarketBase` -- state, storage layout, internal state update, withdrawal batch payment logic
- `WildcatMarketConfig` -- parameter getters/setters, sanctions handling (`nukeFromOrbit`)
- `WildcatMarketToken` -- ERC-20 interface (`balanceOf`, `transfer`, `approve`, etc.)
- `WildcatMarketWithdrawals` -- withdrawal queuing, execution, and unpaid batch processing
- `WildcatMarket` -- top-level: `deposit`, `borrow`, `repay`, `closeMarket`, `updateState`, `collectFees`

---

## 2. Key Concepts

### 2.1 Scaled Tokens vs. Normalized (Market) Tokens

The market uses a **ray-based scale factor** (1 ray = 1e27) to track interest accrual without updating every account's balance:

- **Scaled balance**: The internal representation. Does not change when interest accrues.
- **Normalized balance** (a.k.a. "market token balance"): What users see. Equals `scaledBalance * scaleFactor / 1e27`.

When a user deposits 1000 USDC and the scale factor is 1.05e27, they receive `1000 * 1e27 / 1.05e27 ≈ 952.38` scaled tokens. When the scale factor grows to 1.10e27, their normalized balance becomes `952.38 * 1.10e27 / 1e27 ≈ 1047.62` USDC -- the interest is implicit.

### 2.2 Collateral Obligation

The borrower must maintain a minimum amount of underlying assets in the market. This **collateral obligation** (`liquidityRequired`) is:

```
liquidityRequired =
    normalize(scaledPendingWithdrawals)                                          // 100% of pending withdrawals
  + normalize((scaledTotalSupply - scaledPendingWithdrawals) * reserveRatioBips) // reserve ratio * outstanding supply
  + normalizedUnclaimedWithdrawals                                               // 100% of paid-but-unclaimed withdrawals
  + accruedProtocolFees                                                          // 100% of uncollected protocol fees
```

Where `normalize(x) = x * scaleFactor / 1e27` (ray multiply, rounding half-up).

### 2.3 Delinquency

When `liquidityRequired > totalAssets` (the contract's balance of the underlying token), the market is **delinquent**. A rolling timer (`timeDelinquent`) tracks how long the market has been delinquent. Once this timer exceeds the `delinquencyGracePeriod`, a penalty fee (`delinquencyFeeBips`) is applied on top of the base interest rate for every second the timer is above the grace period. The timer also counts down when the market is healthy, creating a symmetrical penalty: every second above the grace period costs the borrower two seconds of penalty fees (one going up, one coming down).

### 2.4 Withdrawal Batching

Withdrawals are grouped into **batches** identified by their expiry timestamp:

1. **Current batch** (`state.pendingWithdrawalExpiry`): Accepts new withdrawal requests. Expires at `creationTime + withdrawalBatchDuration`.
2. **Unpaid batch**: A batch that expired without full payment. Sits in a FIFO queue.
3. **Paid batch**: A batch fully paid off. Lenders can execute (claim) their proportional share.

Within a batch, all lenders share pro-rata based on their scaled withdrawal amount. Earlier batches have priority over later batches for receiving payment.

---

## 3. State

### 3.1 Immutable State (set at deployment, never changes)

| Field | Type | Description |
|-------|------|-------------|
| `asset` | `address` | The underlying ERC-20 token |
| `borrower` | `address` | Only address that can borrow, adjust parameters, and close the market |
| `factory` | `address` | The factory that deployed this market; can update protocol fees |
| `feeRecipient` | `address` | Receives protocol fees on `collectFees()` |
| `sentinel` | `address` | Chainalysis sanctions-checking contract |
| `hooks` | `HooksConfig` | Address + bitmask of enabled hook functions |
| `decimals` | `uint8` | Same as the underlying asset's decimals |
| `delinquencyFeeBips` | `uint256` | Penalty APR (in bips) applied during penalized delinquency |
| `delinquencyGracePeriod` | `uint256` | Seconds of delinquency before penalty fees kick in |
| `withdrawalBatchDuration` | `uint256` | Seconds from batch creation to expiry |
| `name` / `symbol` | packed `bytes32` pairs | ERC-20 metadata, stored as packed immutable words |

### 3.2 Mutable State: `MarketState` (4 storage slots, bit-packed)

| Field | Type | Description |
|-------|------|-------------|
| `isClosed` | `bool` | Whether the market has been permanently closed |
| `maxTotalSupply` | `uint128` | Deposit cap. Deposits are rejected if `totalSupply()` would exceed this |
| `accruedProtocolFees` | `uint128` | Underlying tokens owed to the fee recipient, not yet collected |
| `normalizedUnclaimedWithdrawals` | `uint128` | Underlying tokens reserved for executed withdrawal batches but not yet claimed by lenders |
| `scaledTotalSupply` | `uint104` | Total scaled tokens in existence (includes tokens in pending withdrawal batches) |
| `scaledPendingWithdrawals` | `uint104` | Scaled tokens currently in withdrawal batches (current + unpaid) |
| `pendingWithdrawalExpiry` | `uint32` | Expiry timestamp of the current withdrawal batch, or 0 if none |
| `isDelinquent` | `bool` | Whether the market was delinquent at the end of the last state update |
| `timeDelinquent` | `uint32` | Rolling counter of seconds spent in delinquency (goes up when delinquent, down when healthy, min 0) |
| `protocolFeeBips` | `uint16` | Fraction of base interest that accrues as protocol fee (0-1000, so max 10%) |
| `annualInterestBips` | `uint16` | Base annual interest rate in bips (max 10000 = 100%) |
| `reserveRatioBips` | `uint16` | Required reserve ratio in bips (max 10000 = 100%) |
| `scaleFactor` | `uint112` | Ray value (starts at 1e27) that converts scaled balances to normalized amounts |
| `lastInterestAccruedTimestamp` | `uint32` | Block timestamp of last interest accrual |

**Storage layout (4 x 32-byte slots):**

```
Slot 0: [maxTotalSupply (128 bits)] [isClosed (8 bits)] [padding]
Slot 1: [normalizedUnclaimedWithdrawals (128 bits)] [accruedProtocolFees (128 bits)]
Slot 2: [isDelinquent (8 bits)] [pendingWithdrawalExpiry (32 bits)] [scaledPendingWithdrawals (104 bits)] [scaledTotalSupply (104 bits)]
Slot 3: [lastInterestAccruedTimestamp (32 bits)] [scaleFactor (112 bits)] [reserveRatioBips (16 bits)] [annualInterestBips (16 bits)] [protocolFeeBips (16 bits)] [timeDelinquent (32 bits)]
```

### 3.3 Account State

```solidity
mapping(address => Account) internal _accounts;

struct Account {
  uint104 scaledBalance;  // The account's share of the market
}
```

The normalized (user-visible) balance is `scaledBalance * scaleFactor / 1e27`.

### 3.4 Withdrawal Data

```solidity
struct WithdrawalData {
  FIFOQueue unpaidBatches;                                                  // Queue of expiry timestamps for unpaid batches
  mapping(uint32 => WithdrawalBatch) batches;                               // Batch data by expiry
  mapping(uint256 => mapping(address => AccountWithdrawalStatus)) accountStatuses; // Per-account status per batch
}

struct WithdrawalBatch {
  uint104 scaledTotalAmount;    // Total scaled tokens requested in this batch
  uint104 scaledAmountBurned;   // Scaled tokens that have been paid off (burned from supply)
  uint128 normalizedAmountPaid; // Underlying assets reserved for this batch
}

struct AccountWithdrawalStatus {
  uint104 scaledAmount;               // This account's scaled token claim in the batch
  uint128 normalizedAmountWithdrawn;  // How much this account has already claimed
}
```

### 3.5 ERC-20 Allowances

```solidity
mapping(address => mapping(address => uint256)) public allowance;
```

---

## 4. Math Primitives

| Function | Formula | Description |
|----------|---------|-------------|
| `rayMul(a, b)` | `(a * b + 0.5e27) / 1e27` | Multiply two ray values, rounding half-up |
| `rayDiv(a, b)` | `(a * 1e27 + b/2) / b` | Divide by a ray value, rounding half-up |
| `bipMul(a, b)` | `(a * b + 5000) / 10000` | Multiply by a bip fraction, rounding half-up |
| `bipToRay(a)` | `a * 1e23` | Convert bips to ray |
| `mulDiv(x, y, d)` | `x * y / d` | Floor division; used for withdrawal payments to round down |
| `satSub(a, b)` | `a > b ? a - b : 0` | Saturating subtraction |

---

## 5. Derived State Helpers

These are pure functions of `MarketState`:

| Helper | Formula | Description |
|--------|---------|-------------|
| `normalizeAmount(scaled)` | `rayMul(scaled, scaleFactor)` | Convert scaled to normalized |
| `scaleAmount(normalized)` | `rayDiv(normalized, scaleFactor)` | Convert normalized to scaled |
| `totalSupply()` | `normalizeAmount(scaledTotalSupply)` | Normalized total supply |
| `maximumDeposit()` | `satSub(maxTotalSupply, totalSupply())` | How much more can be deposited |
| `liquidityRequired()` | See [Section 2.2](#22-collateral-obligation) | Minimum assets borrower must maintain |
| `borrowableAssets(totalAssets)` | `satSub(totalAssets, liquidityRequired())` | How much borrower can withdraw |
| `totalDebts()` | `normalizeAmount(scaledTotalSupply) + normalizedUnclaimedWithdrawals + accruedProtocolFees` | Total borrower obligations |
| `withdrawableProtocolFees(totalAssets)` | `min(totalAssets - normalizedUnclaimedWithdrawals, accruedProtocolFees)` | Fees that can actually be withdrawn |
| `hasPendingExpiredBatch()` | `pendingWithdrawalExpiry > 0 && block.timestamp > pendingWithdrawalExpiry` | Whether current batch has expired |

---

## 6. The State Update Procedure

**Every state-modifying external function** begins by calling `_getUpdatedState()`, which brings the market's state up to date. This is the most critical piece of logic in the protocol.

### 6.1 Algorithm: `_getUpdatedState()`

```
1. Load state from storage.

2. IF there is a pending expired batch (pendingWithdrawalExpiry > 0 AND block.timestamp > pendingWithdrawalExpiry):
   a. Accrue interest from lastInterestAccruedTimestamp to pendingWithdrawalExpiry
      (this ensures interest stops accruing on withdrawable tokens AT expiry time, not later)
   b. Process the expired batch:
      - Calculate available liquidity for the batch
      - Pay as much of the batch as possible
      - If fully paid: emit WithdrawalBatchClosed
      - If not fully paid: push to unpaidBatches FIFO queue
      - Set pendingWithdrawalExpiry = 0

3. Accrue interest from lastInterestAccruedTimestamp to block.timestamp
   (If step 2 ran, this accrues from expiry to now; otherwise from last update to now)

4. IF there is a current (non-expired) pending batch that is not fully paid:
   - Calculate available liquidity
   - Pay as much of the batch as possible with available liquidity
```

### 6.2 Interest Accrual: `updateScaleFactorAndFees(state, delinquencyFeeBips, delinquencyGracePeriod, timestamp)`

Called in steps 2a and 3 above. For a time interval `[lastInterestAccruedTimestamp, timestamp]`:

```
timeDelta = timestamp - lastInterestAccruedTimestamp

1. baseInterestRay = annualInterestBips * 1e23 * timeDelta / SECONDS_IN_365_DAYS

2. protocolFee = scaledTotalSupply * rayMul(scaleFactor, bipMul(protocolFeeBips, baseInterestRay))
   (This is the normalized token amount of protocol fees; added to accruedProtocolFees)

3. Compute delinquency penalty time (see Section 9):
   - If isDelinquent: timeDelinquent += timeDelta; penaltyTime = timeDelta - max(0, gracePeriod - oldTimeDelinquent)
   - If !isDelinquent: timeDelinquent = max(0, timeDelinquent - timeDelta); penaltyTime = min(timeDelta, max(0, oldTimeDelinquent - gracePeriod))

4. delinquencyFeeRay = delinquencyFeeBips * 1e23 * penaltyTime / SECONDS_IN_365_DAYS

5. scaleFactorDelta = rayMul(scaleFactor, baseInterestRay + delinquencyFeeRay)
   scaleFactor += scaleFactorDelta

6. lastInterestAccruedTimestamp = timestamp
```

### 6.3 Batch Payment: `_applyWithdrawalBatchPayment(batch, state, expiry, availableLiquidity)`

```
scaledAmountOwed = batch.scaledTotalAmount - batch.scaledAmountBurned
if scaledAmountOwed == 0: return (already fully paid)

scaledAvailable = scaleAmount(availableLiquidity)
scaledAmountBurned = min(scaledAvailable, scaledAmountOwed)
normalizedAmountPaid = floor(scaledAmountBurned * scaleFactor / 1e27)  // rounds DOWN via mulDiv

batch.scaledAmountBurned  += scaledAmountBurned
batch.normalizedAmountPaid += normalizedAmountPaid
state.scaledPendingWithdrawals -= scaledAmountBurned
state.normalizedUnclaimedWithdrawals += normalizedAmountPaid
state.scaledTotalSupply -= scaledAmountBurned  // burned tokens stop accruing interest
```

### 6.4 Available Liquidity for Pending Batch

```
availableLiquidity = totalAssets
  - normalizedUnclaimedWithdrawals                                  // already reserved for prior claims
  - normalizeAmount(scaledPendingWithdrawals - batch.scaledOwedAmount())  // other pending batches
  - accruedProtocolFees                                              // protocol fee reserve
```

Note: This allows the current batch to be paid even if there are unpaid batches in the queue, as long as the market has enough total assets. The unpaid batches are accounted for via `scaledPendingWithdrawals`.

### 6.5 `_writeState(state)`

At the end of every state-modifying function:

```
1. Compute isDelinquent = liquidityRequired() > totalAssets()
2. Set state.isDelinquent = isDelinquent
3. Write all 4 storage slots via assembly bit-packing
4. Emit StateUpdated(scaleFactor, isDelinquent)
```

---

## 7. Function Specifications

### 7.1 `deposit(uint256 amount)`

**Access**: Any account (subject to hooks). Not the borrower by convention.
**Modifiers**: `nonReentrant`, `sphereXGuardExternal`

**Preconditions**:
- Market is not closed
- Depositor is not sanctioned
- `amount` does not cause totalSupply to exceed maxTotalSupply (reverts with `MaxSupplyExceeded`)

**State transitions**:
1. Run state update (`_getUpdatedState`)
2. Cap `amount` at `maximumDeposit()`; for `deposit()` (exact), revert if amount was capped
3. `scaledAmount = scaleAmount(amount)` -- must be > 0
4. Call `hooks.onDeposit(msg.sender, scaledAmount, state)`
5. Transfer `amount` of underlying from `msg.sender` to market
6. `account.scaledBalance += scaledAmount`
7. `state.scaledTotalSupply += scaledAmount`
8. Write state

**Events**: `Transfer(address(0), msg.sender, amount)`, `Deposit(msg.sender, amount, scaledAmount)`

**Variant**: `depositUpTo(amount)` -- same but does not revert if capped; returns actual amount deposited.

---

### 7.2 `borrow(uint256 amount)`

**Access**: `onlyBorrower`
**Modifiers**: `nonReentrant`, `sphereXGuardExternal`

**Preconditions**:
- Borrower is not flagged by Chainalysis (uses raw oracle check, not overridable)
- Market is not closed
- `amount <= borrowableAssets(totalAssets())`

**State transitions**:
1. Run state update
2. Call `hooks.onBorrow(amount, state)`
3. Transfer `amount` of underlying from market to borrower
4. Write state (no supply changes; the borrowable amount decreases because `totalAssets` decreased)

**Events**: `Borrow(amount)`

---

### 7.3 `repay(uint256 amount)`

**Access**: Anyone (typically the borrower)
**Modifiers**: `nonReentrant`, `sphereXGuardExternal`

**Preconditions**:
- `amount > 0`
- Market is not closed

**State transitions**:
1. Transfer `amount` of underlying from `msg.sender` to market
2. Run state update (the transferred amount is now included in `totalAssets`, so it can immediately be used to pay pending batches)
3. Call `hooks.onRepay(amount, state)`
4. Write state

**Events**: `DebtRepaid(msg.sender, amount)`

**Note**: The transfer happens *before* the state update so that the repaid assets can be used to pay pending withdrawal batches during the update.

---

### 7.4 `queueWithdrawal(uint256 amount)`

**Access**: Any non-sanctioned lender (subject to hooks)
**Modifiers**: `nonReentrant`, `sphereXGuardExternal`
**Returns**: `uint32 expiry` -- the expiry timestamp of the batch

**Preconditions**:
- `scaleAmount(amount) > 0`
- Account is not sanctioned
- Account has sufficient scaled balance

**State transitions**:
1. Run state update
2. `scaledAmount = scaleAmount(amount)`
3. If no current batch (`pendingWithdrawalExpiry == 0`):
   - `expiry = block.timestamp + withdrawalBatchDuration` (or `block.timestamp` if market is closed)
   - `state.pendingWithdrawalExpiry = expiry`
   - Emit `WithdrawalBatchCreated(expiry)`
4. Call `hooks.onQueueWithdrawal(msg.sender, expiry, scaledAmount, state)`
5. `account.scaledBalance -= scaledAmount`
6. `_withdrawalData.accountStatuses[expiry][msg.sender].scaledAmount += scaledAmount`
7. `batch.scaledTotalAmount += scaledAmount`
8. `state.scaledPendingWithdrawals += scaledAmount`
9. Pay as much of the batch as possible with available liquidity
10. Write state

**Events**: `Transfer(msg.sender, address(this), normalizedAmount)`, `WithdrawalQueued(expiry, msg.sender, scaledAmount, normalizedAmount)`

**Variant**: `queueFullWithdrawal()` -- withdraws the caller's entire scaled balance.

---

### 7.5 `executeWithdrawal(address accountAddress, uint32 expiry)`

**Access**: Anyone can execute on behalf of any account
**Modifiers**: `nonReentrant`, `sphereXGuardExternal`
**Returns**: `uint256 normalizedAmountWithdrawn`

**Preconditions**:
- `expiry != state.pendingWithdrawalExpiry` (batch must be expired/processed)
- Account has unclaimed funds in the batch (i.e., `newTotalWithdrawn > previouslyWithdrawn`)

**State transitions**:
1. Run state update
2. `newTotalWithdrawn = floor(batch.normalizedAmountPaid * status.scaledAmount / batch.scaledTotalAmount)`
3. `normalizedAmountWithdrawn = newTotalWithdrawn - status.normalizedAmountWithdrawn`
4. Call `hooks.onExecuteWithdrawal(accountAddress, normalizedAmountWithdrawn, state)`
5. `status.normalizedAmountWithdrawn = newTotalWithdrawn`
6. `state.normalizedUnclaimedWithdrawals -= normalizedAmountWithdrawn`
7. If account is sanctioned:
   - Create/get escrow contract
   - Transfer to escrow instead of account
8. Else: Transfer underlying to account
9. Write state

**Events**: `WithdrawalExecuted(expiry, accountAddress, normalizedAmountWithdrawn)`

**Note**: The pro-rata calculation uses `mulDiv` (floor division), meaning some dust may accumulate in the batch. This is by design -- it ensures the batch can always be fully processed.

---

### 7.6 `repayAndProcessUnpaidWithdrawalBatches(uint256 repayAmount, uint256 maxBatches)`

**Access**: Anyone
**Modifiers**: `nonReentrant`, `sphereXGuardExternal`

**State transitions**:
1. If `repayAmount > 0`: Transfer underlying from caller to market
2. Run state update
3. If `repayAmount > 0`: Call repay hook
4. Calculate available liquidity = `totalAssets - normalizedUnclaimedWithdrawals - accruedProtocolFees`
5. For up to `min(maxBatches, unpaidBatches.length())` batches (while liquidity > 0):
   - Pop the first unpaid batch
   - Apply payment with available liquidity
   - If fully paid: remove from queue, emit `WithdrawalBatchClosed`
   - Reduce available liquidity by amount paid
6. Write state

---

### 7.7 `closeMarket()`

**Access**: `onlyBorrower`
**Modifiers**: `nonReentrant`, `sphereXGuardExternal`

**Preconditions**:
- Market is not already closed
- After processing, there must be no remaining unpaid withdrawal batches (`scaledPendingWithdrawals == 0`)

**State transitions**:
1. Run state update
2. Calculate total debts and current holdings:
   - If `currentlyHeld < totalDebts`: Transfer the shortfall from borrower to market (via `_repay`)
   - If `currentlyHeld > totalDebts`: Transfer the excess from market to borrower
3. Call `hooks.onCloseMarket(state)`
4. Set `annualInterestBips = 0` (no more interest)
5. Set `isClosed = true`
6. Set `reserveRatioBips = 10000` (100% -- all deposits must be backed)
7. Set `timeDelinquent = 0` (prevent further delinquency fees)
8. Process the current pending batch (if any) with available liquidity, then clear it
9. Process all unpaid batches with remaining liquidity
10. Revert if `scaledPendingWithdrawals != 0` (insufficient funds to close)
11. Write state

**Events**: `MarketClosed(block.timestamp)`

**Post-conditions**: After closing, the market is fully collateralized. Lenders can still queue and execute withdrawals. No new deposits are accepted. No borrowing is allowed. Interest does not accrue.

---

### 7.8 `collectFees()`

**Access**: Anyone
**Modifiers**: `nonReentrant`, `sphereXGuardExternal`

**Preconditions**:
- `accruedProtocolFees > 0`
- `withdrawableProtocolFees(totalAssets()) > 0` (market has enough assets above unclaimed withdrawals)

**State transitions**:
1. Run state update
2. `withdrawableFees = min(totalAssets - normalizedUnclaimedWithdrawals, accruedProtocolFees)`
3. `state.accruedProtocolFees -= withdrawableFees`
4. Transfer `withdrawableFees` to `feeRecipient`
5. Write state

**Events**: `FeesCollected(withdrawableFees)`

---

### 7.9 `updateState()`

**Access**: Anyone
**Modifiers**: `nonReentrant`, `sphereXGuardExternal`

Runs the state update procedure and writes the result. No other side effects. Used to bring the market up to date (e.g., to process an expired batch without performing any other action).

---

### 7.10 `setMaxTotalSupply(uint256 _maxTotalSupply)`

**Access**: `onlyBorrower`
**Preconditions**: Market not closed

**State transitions**:
1. Run state update
2. Call `hooks.onSetMaxTotalSupply(_maxTotalSupply, state)`
3. `state.maxTotalSupply = _maxTotalSupply`
4. Write state

---

### 7.11 `setAnnualInterestAndReserveRatioBips(uint16 _annualInterestBips, uint16 _reserveRatioBips)`

**Access**: `onlyBorrower`
**Preconditions**: Market not closed. Both values <= 10000.

**State transitions**:
1. Run state update
2. Call hooks (hooks may modify the values)
3. If new reserve ratio <= old reserve ratio: Revert if market is already delinquent at old ratio
4. Set new values
5. If new reserve ratio > old reserve ratio: Revert if market would become delinquent at new ratio
6. Write state

This two-check pattern prevents the borrower from:
- Lowering the reserve ratio while already delinquent (dodging obligations)
- Raising the reserve ratio beyond what the market can support (self-inflicted delinquency)

---

### 7.12 `setProtocolFeeBips(uint16 _protocolFeeBips)`

**Access**: Factory only (`msg.sender == factory`)
**Preconditions**: Market not closed. `_protocolFeeBips <= 1000` (max 10%).

**State transitions**:
1. Run state update
2. If value changed: call hooks, update `state.protocolFeeBips`
3. Write state

---

### 7.13 `nukeFromOrbit(address accountAddress)`

**Access**: Anyone (but only works if account is sanctioned)

**Preconditions**: `_isSanctioned(accountAddress)` must be true

**State transitions**:
1. Run state update
2. Call `hooks.onNukeFromOrbit(accountAddress, state)`
3. Queue a full withdrawal of the sanctioned account's entire balance (calls `_queueWithdrawal` internally with the account's full `scaledBalance`)
4. Write state

**Events**: `SanctionedAccountAssetsQueuedForWithdrawal(accountAddress, expiry, scaledAmount, normalizedAmount)`

---

### 7.14 ERC-20: `transfer`, `transferFrom`, `approve`

**`transfer(to, amount)`**:
1. Run state update
2. `scaledAmount = scaleAmount(amount)` -- must be > 0
3. Call `hooks.onTransfer(from, to, scaledAmount, state)`
4. Check neither `from` nor `to` is sanctioned
5. `from.scaledBalance -= scaledAmount`
6. `to.scaledBalance += scaledAmount`
7. Write state

**`transferFrom`**: Same as transfer but first checks and decrements allowance (infinite allowance is not decremented).

**`approve(spender, amount)`**: Sets `allowance[msg.sender][spender] = amount`.

**`balanceOf(account)`** (view): Returns `normalizeAmount(account.scaledBalance)` using the current (projected) state.

**`totalSupply()`** (view): Returns `normalizeAmount(scaledTotalSupply)` using the current (projected) state.

---

### 7.15 `rescueTokens(address token)`

**Access**: `onlyBorrower`
**Preconditions**: `token` is not the underlying asset and not the market itself.

Transfers the market's entire balance of `token` to the borrower. Used to recover tokens sent by mistake.

---

## 8. Withdrawal System Deep Dive

### 8.1 Lifecycle of a Withdrawal

```
Lender calls queueWithdrawal(amount)
  |
  v
Is there a current batch (pendingWithdrawalExpiry != 0)?
  |                    |
  No                   Yes
  |                    |
  v                    v
Create new batch   Add to existing batch
(expiry = now + duration)
  |
  v
Lender's scaledBalance decremented
Batch's scaledTotalAmount incremented
state.scaledPendingWithdrawals incremented
  |
  v
Attempt immediate payment with available liquidity
  |
  v
[Time passes... batch expires]
  |
  v
Next state update processes the expired batch:
  - Accrue interest up to expiry time
  - Pay batch with available liquidity
  - If fully paid: batch is "closed"
  - If not fully paid: pushed to unpaid FIFO queue
  |
  v
Lender calls executeWithdrawal(account, expiry)
  - Pro-rata share: account.scaledAmount / batch.scaledTotalAmount * batch.normalizedAmountPaid
  - Minus previously withdrawn amount
  - Assets transferred to lender (or escrow if sanctioned)
```

### 8.2 Payment Mechanics

When a batch is paid (partially or fully):
- `scaledAmountBurned` tokens are removed from `scaledTotalSupply` (they stop accruing interest)
- `scaledAmountBurned` is subtracted from `scaledPendingWithdrawals`
- The normalized value (`normalizedAmountPaid`) is added to `normalizedUnclaimedWithdrawals`
- The normalized amount is calculated using `mulDiv` (floor), ensuring rounding always favors the market

### 8.3 Pro-rata Distribution

When a lender executes a withdrawal, they receive:

```
totalEntitled = floor(batch.normalizedAmountPaid * status.scaledAmount / batch.scaledTotalAmount)
amountToReceive = totalEntitled - status.normalizedAmountWithdrawn
```

This means if more payments are made to the batch later (for unpaid batches), the lender can execute again to claim the additional amount.

### 8.4 Interest on Pending Withdrawals

Crucially, **tokens in withdrawal batches continue to accrue interest until they are paid**. The batch "owns" the scaled tokens and the interest accrued benefits all lenders in the batch pro-rata. This means:
- A lender who withdraws from a batch that takes time to be paid receives more than their original withdrawal amount
- The borrower continues to owe interest on unpaid withdrawals

### 8.5 Unpaid Batch Processing

Unpaid batches sit in a FIFO queue. They are only processed via:
1. `repayAndProcessUnpaidWithdrawalBatches()` -- explicit processing
2. `closeMarket()` -- processes all unpaid batches

They are **not** automatically processed during the regular state update. Only the current (pending) batch gets liquidity allocated during state updates.

---

## 9. Delinquency System Deep Dive

### 9.1 The Delinquency Timer

The `timeDelinquent` counter behaves as follows:

**When the market IS delinquent** (`isDelinquent = true` at last state write):
- `timeDelinquent += timeDelta`
- Penalty time = `timeDelta - max(0, gracePeriod - previousTimeDelinquent)`

**When the market is NOT delinquent**:
- `timeDelinquent = max(0, timeDelinquent - timeDelta)`
- Penalty time = `min(timeDelta, max(0, previousTimeDelinquent - gracePeriod))`

### 9.2 Example

Grace period = 3600 seconds (1 hour). Market becomes delinquent at T=0:

| Time | isDelinquent | timeDelinquent | Penalty seconds this interval |
|------|-------------|---------------|-------------------------------|
| T+0 | set to true | 0 | 0 |
| T+1800 | true | 1800 | 0 (still in grace) |
| T+3600 | true | 3600 | 0 (just hit grace boundary) |
| T+5400 | true | 5400 | 1800 (1800s above grace) |
| T+5400 (borrower repays, market becomes healthy) | set to false | 5400 | |
| T+7200 | false | 3600 | 1800 (was 5400, still above grace for min(1800, 5400-3600)=1800) |
| T+9000 | false | 1800 | 0 (was 3600, back in grace period) |
| T+10800 | false | 0 | 0 |

The borrower paid penalty for 1800s going up and 1800s coming down = 3600s total penalty for being 1800s above the grace period. This 2:1 ratio is by design.

### 9.3 Delinquency Check Timing

`isDelinquent` is recalculated and stored at the end of `_writeState()`. The value used during interest accrual for the *next* state update is whatever was stored at the end of the *previous* update. This means the delinquency state can lag by one transaction, but this is intentional -- it prevents manipulation within a single transaction.

---

## 10. Interest and Fee Accrual Deep Dive

### 10.1 Scale Factor Growth

The scale factor starts at `1e27` (1.0 in ray) and grows monotonically:

```
newScaleFactor = scaleFactor + scaleFactor * (baseInterestRay + delinquencyFeeRay)
               = scaleFactor * (1 + baseInterestRay + delinquencyFeeRay)
```

where:
```
baseInterestRay = annualInterestBips * 1e23 * timeDelta / 31_536_000
delinquencyFeeRay = delinquencyFeeBips * 1e23 * penaltyTime / 31_536_000
```

Interest is **linear** within each accrual period (not compounded), but it **compounds across periods** because each period multiplies the existing scale factor.

### 10.2 Protocol Fee

The protocol fee is calculated as a fraction of the base interest (not the delinquency fee):

```
protocolFeeRay = bipMul(protocolFeeBips, baseInterestRay)
protocolFee = rayMul(scaledTotalSupply, rayMul(scaleFactor, protocolFeeRay))
accruedProtocolFees += protocolFee
```

Importantly:
- The protocol fee is computed on the *old* scale factor (before the interest is applied)
- The protocol fee does NOT include delinquency fees (those go entirely to lenders)
- The protocol fee is additive: if base APR is 10% and protocol fee is 20%, borrower pays 12% total (10% to lenders + 2% protocol)

### 10.3 Two-Phase Accrual on Batch Expiry

When a withdrawal batch expires in the middle of an accrual period, interest is split:

1. **Phase 1**: Accrue from `lastInterestAccruedTimestamp` to `batchExpiry`. Then process the batch (burn tokens, reserve assets).
2. **Phase 2**: Accrue from `batchExpiry` to `block.timestamp`.

This ensures the borrower does not pay interest on tokens that should have been burned at expiry. Without this split, tokens burned retroactively would have accrued interest between expiry and the current time.

---

## 11. Sanctions and Escrow

### 11.1 Sanction Checking

Two levels of sanction checking exist:

1. **`_isSanctioned(account)`**: Calls `sentinel.isSanctioned(borrower, account)`. The borrower can override sanctions via the sentinel (for false positives).
2. **`_isFlaggedByChainalysis(account)`**: Calls `sentinel.isFlaggedByChainalysis(account)`. Raw oracle check, NOT overridable. Used only for the `borrow()` function to prevent a sanctioned borrower from overriding their own status.

### 11.2 Sanction Effects

- **On any market interaction** (`_getAccount`): If account is sanctioned, reverts with `AccountBlocked`
- **On `executeWithdrawal`**: If account is sanctioned at execution time, funds go to an escrow contract instead of the account
- **`nukeFromOrbit`**: Anyone can call this to force-withdraw a sanctioned account's entire balance into the withdrawal queue

### 11.3 Escrow Contracts

Created by the sentinel. Each (borrower, account, asset) triple gets a unique escrow. Funds in escrow can only be released when:
- The account is no longer flagged by Chainalysis, OR
- The borrower explicitly overrides the sanction on the sentinel

---

## 12. Hooks System

The `hooks` field is an immutable `HooksConfig` that encodes:
- The address of the hooks contract (160 bits)
- A bitmask of which hooks are enabled (various bit flags)

When a hook is enabled, the market calls the corresponding function on the hooks contract before or during the relevant action. Hooks can:
- **Revert** to block the action entirely
- **Return modified values** (only `onSetAnnualInterestAndReserveRatioBips` can modify its input values)

Hooks exist for: `onDeposit`, `onQueueWithdrawal`, `onExecuteWithdrawal`, `onTransfer`, `onBorrow`, `onRepay`, `onCloseMarket`, `onNukeFromOrbit`, `onSetMaxTotalSupply`, `onSetAnnualInterestAndReserveRatioBips`, `onSetProtocolFeeBips`.

Hooks are the primary mechanism for access control (e.g., restricting who can deposit) and for implementing custom market behaviors.

---

## 13. Invariants

These properties should always hold:

1. **Scale factor is monotonically non-decreasing**: `scaleFactor` only increases (or stays the same if `annualInterestBips == 0` and no delinquency fee).

2. **Scaled supply accounting**: `scaledTotalSupply >= scaledPendingWithdrawals` always.

3. **Sum of balances**: `sum(account.scaledBalance for all accounts) + scaledPendingWithdrawals (owned by batches) <= scaledTotalSupply`.

4. **Unclaimed withdrawals are backed**: `normalizedUnclaimedWithdrawals <= totalAssets()` should hold as long as no tokens are sent to the contract outside of normal operations.

5. **FIFO ordering**: Unpaid batches are processed strictly in the order they expired.

6. **No interest on paid withdrawals**: Once scaled tokens are burned via batch payment, they are removed from `scaledTotalSupply` and no longer contribute to interest accrual.

7. **Closed market properties**: After `closeMarket()`:
   - `annualInterestBips == 0`
   - `reserveRatioBips == 10000`
   - `isClosed == true`
   - `scaledPendingWithdrawals == 0` (all batches were paid off or the close reverted)
   - New withdrawals create batches with duration 0 (instant expiry)

8. **Borrower debt**: `totalDebts = normalizeAmount(scaledTotalSupply) + normalizedUnclaimedWithdrawals + accruedProtocolFees` represents everything the borrower owes.

9. **Protocol fee isolation**: Protocol fees accrue only on base interest, never on delinquency fees.

10. **Reentrancy protection**: All state-modifying functions use `nonReentrant` (EIP-1153 transient storage). View functions use `nonReentrantView`.
