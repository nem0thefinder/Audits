# Findings Summary
|ID|Title|Severity|
|:-:|:---|:------:|
|[C-01](https://github.com/nem0thefinder/Audits/blob/main/reports/2026-05-ADI-PredictStreet.md#c-01-converting-positions-before-voiding-causes-wcol-insolvency)|Converting Positions Before Voiding Causes WCOL Insolvency|Critical|
|[L-01](https://github.com/nem0thefinder/Audits/blob/main/reports/2026-05-ADI-PredictStreet.md#l-01-exposed-setapprovalforall-in-negriskadapter)|Exposed setApprovalForAll in NegRiskAdapter|Low|

# [C-01] Converting Positions Before Voiding Causes WCOL Insolvency

## Vulnerability details

`NegRiskAdapter.convertPositions()` allows users to convert NO tokens into complementary YES tokens plus USDC. During conversion, the adapter mints **unbacked WCOL** via `wcol.mint()`.. WCOL that has no corresponding USDC deposited in the `WrappedCollateral` contract. The system's solvency invariant depends on the assumption that the burned NO tokens (sent to `NO_TOKEN_BURN`) can **never redeem**, so the extra WCOL will never need to be unwrapped against real USDC.

However, when a market is subsequently **voided** via `voidMarket()`, every sub-question is resolved with payouts `[1, 1]` -- meaning both YES and NO tokens redeem for half the split amount. The YES tokens minted during conversion (backed only by unbacked WCOL) now carry real redemption value. The total redeemable claims against WCOL exceed the USDC actually held by the `WrappedCollateral` contract, creating an insolvency.

`convertPositions` does check `m.voided` and blocks on already-voided markets, but there is **no temporal ordering guarantee** ..conversions that occur _before_ the oracle decides to void are already finalized and their unbacked WCOL has already entered the CT system.

## Impact

-   **WCOL becomes insolvent** `wcol.totalSupply` exceeds the real USDC held by the `WrappedCollateral` contract. Late redeemers after a void will find insufficient USDC to satisfy their claims.

## Validation steps

### Setup

A neg-risk market with 3 questions (A, B, C). One user (Alice) with 1000 USDC.

### Step 1 -- Alice splits

Alice calls `splitPosition(marketId, questionIndex=0, 1000)`.

-   1000 USDC transferred to WCOL, 1000 WCOL minted and split via CT
-   Alice receives: **1000 YES\_A + 1000 NO\_A**
-   WCOL state: 1000 USDC held, totalSupply = 1000 (all in CT)

### Step 2 -- Alice converts

Alice calls `convertPositions(marketId, indexSet=0b001, 1000)` (bit 0 set = burn NO\_A, receive YES\_B + YES\_C).

-   `noCount = 1`, `yesCount = 2`
-   1000 NO\_A sent to `NO_TOKEN_BURN`
-   `wcol.mint(2000)` -- **2000 unbacked WCOL created**
-   1000 WCOL split on CT for question B: Alice gets YES\_B, NO\_B to BURN
-   1000 WCOL split on CT for question C: Alice gets YES\_C, NO\_C to BURN
-   USDC release: `(1 - 1) * 1000 = 0`

**Post-convert state:**

|     | Alice | NO\_TOKEN\_BURN |
| --- | --- | --- |
| YES\_A | 1000 | 0   |
| NO\_A | 0   | 1000 |
| YES\_B | 0 + 1000 | 0   |
| NO\_B | 0   | 1000 |
| YES\_C | 0 + 1000 | 0   |
| NO\_C | 0   | 1000 |

-   WCOL: **1000 USDC backing, 3000 totalSupply** (2000 unbacked)

### Step 3 -- Oracle voids the market

Oracle calls `voidMarket(marketId)`. All 3 conditions resolved with `[1, 1]`.

Every YES and NO token now redeems for **0.5 WCOL per unit**.

### Step 4 -- Alice redeems

| Redemption | CT payout | WCOL unwrap | USDC in pool after |
| --- | --- | --- | --- |
| `redeemPositions(A)`: 1000 YES\_A | 500 WCOL | 500 USDC to Alice | 500 |
| `redeemPositions(B)`: 1000 YES\_B | 500 WCOL | 500 USDC to Alice | 0   |
| `redeemPositions(C)`: 1000 YES\_C | 500 WCOL | **REVERTS** -- 0 USDC | 0   |

### Result

-   Alice deposited: **1000 USDC**
-   Alice is owed: **1500 USDC** (3 x 500)
-   Alice can recover: **1000 USDC** (pool exhausted after 2 redemptions)
-   **500 USDC permanently lost** (locked as unredeemable WCOL)

## Recommendation

Pause position conversion (`convertPositions`) until the mechanism is redesigned. A complete fix needs an architectural change to how converted positions stay backed when a market is voided, which was beyond the scope of this audit.

# [L-01] Exposed setApprovalForAll in NegRiskAdapter

## Vulnerability details

**Contract**: `NegRiskAdapter.sol`

`NegRiskAdapter` exposes a `setApprovalForAll(address operator, bool approved)` proxy that forwards to the real `ConditionalTokens` contract with `msg.sender = adapter`:


```solidity
function setApprovalForAll(address operator, bool approved) external {
    IERC1155(address(ctf)).setApprovalForAll(operator, approved);
}
```

There is no access control on this function. Any caller can execute:


```solidity
adapter.setApprovalForAll(attacker, true);
// → realCtf.operatorApprovals[adapter][attacker] = true
```

This permanently grants the attacker operator rights over all CT tokens held by the adapter on the real CT. In normal operation the adapter holds tokens only transiently — they enter and leave within a single transaction — so the attack window is ordinarily closed by the time a second transaction can execute.

However, the `Rescuable` inheritance is an explicit acknowledgment by the developers that tokens **can** get stuck in the adapter under abnormal conditions. When that happens, two drain paths exist simultaneously:

-   **Owner**: `rescueERC1155(ctf, owner, id, amount)` — protected, requires owner key.
-   **Attacker**: `realCtf.safeBatchTransferFrom(adapter, attacker, ids, amounts)` — unprotected, executable by anyone who pre-called `setApprovalForAll`.

Since the attacker's approval is set in advance and persists indefinitely, they can front-run the owner's rescue call and drain stuck tokens first.

## **Impact**:

-   Any CT tokens that become stuck in the adapter — a scenario the protocol's own `Rescuable` inheritance acknowledges — are drainable by any address that previously called the unprotected proxy. The owner's rescue mechanism provides no protection against a pre-approved attacker.

## **Recommendation**:

-   Add `onlyOwner` to `setApprovalForAll`. If the exchange legitimately needs to set this approval, it should be granted explicitly during deployment rather than left open to any caller.

## Validation steps

1.  Attacker calls `adapter.setApprovalForAll(attacker, true)` at any time.  
    → `realCtf.operatorApprovals[adapter][attacker] = true` — permanent, costs only gas.
2.  CT tokens Exist in the adapter
3.  Owner detects the stuck balance and submits:  
    `rescueERC1155(address(ctf), owner, tokenId, amount)`
4.  Attacker monitors the mempool, sees the rescue transaction, and front-runs it with:  
    `realCtf.safeBatchTransferFrom(adapter, attacker, [tokenId], [amount])`  
    → succeeds because `isApprovedForAll(adapter, attacker) = true` from step 1.
5.  Attacker's transaction executes first — tokens transferred to attacker.  
    Owner's rescue executes after — adapter balance is 0, call is a no-op or reverts.
