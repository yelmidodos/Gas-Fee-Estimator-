# Architecture: Operation Whitelisting & Rate Limiting System

## System Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    User Calls record-operation                   │
│                  (operation, gas-used)                           │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
                    ┌────────────────────┐
                    │ check-operation-   │
                    │ allowed(operation) │
                    └────────┬───────────┘
                             │
                ┌────────────┴────────────┐
                │                         │
        ┌───────▼────────┐      ┌────────▼──────────┐
        │ whitelist-     │      │ whitelist-enabled │
        │ enabled = true │      │ = false           │
        └───────┬────────┘      └────────┬──────────┘
                │                        │
        ┌───────▼──────────────┐         │
        │ is-operation-        │         │
        │ whitelisted?         │         │
        └───────┬──────────────┘         │
                │                        │
        ┌───────┴────────┐               │
        │                │               │
    ┌───▼──┐         ┌───▼──┐           │
    │ YES  │         │ NO   │           │
    └───┬──┘         └───┬──┘           │
        │                │              │
        │         ERR_OPERATION_        │
        │         NOT_WHITELISTED       │
        │                │              │
        │                └──────┬───────┘
        │                       │
        └───────────┬───────────┘
                    │
                    ▼
            ┌──────────────────┐
            │ check-rate-limit │
            │ (user)           │
            └────────┬─────────┘
                     │
          ┌──────────┴──────────┐
          │                     │
    ┌─────▼──────┐      ┌──────▼────────┐
    │ rate-limit-│      │ rate-limit-   │
    │ enabled    │      │ enabled = false
    │ = true     │      └──────┬────────┘
    └─────┬──────┘             │
          │                    │
    ┌─────▼──────────────┐     │
    │ get user rate-     │     │
    │ limit-data         │     │
    └─────┬──────────────┘     │
          │                    │
    ┌─────┴────────┐           │
    │              │           │
┌───▼──┐      ┌───▼──┐        │
│ FOUND│      │ NOT  │        │
└───┬──┘      │ FOUND│        │
    │         └───┬──┘        │
    │             │           │
    │      ┌──────▼───────┐   │
    │      │ Allow (ok)   │   │
    │      └──────┬───────┘   │
    │             │           │
    ▼             │           │
┌──────────────┐  │           │
│ current-count│  │           │
│ >= limit?    │  │           │
└──┬───────┬──┘  │           │
   │       │     │           │
┌──▼─┐  ┌──▼──┐  │           │
│YES │  │ NO  │  │           │
└──┬─┘  └──┬──┘  │           │
   │       │     │           │
   │  ERR_ │     │           │
   │  RATE_│     │           │
   │  LIMIT│     │           │
   │  EXCEEDED   │           │
   │       │     │           │
   └───┬───┴─────┴───────────┘
       │
       ▼
    ┌──────────────────────┐
    │ record-operation     │
    │ (if all checks pass) │
    └──────┬───────────────┘
           │
           ▼
    ┌──────────────────────┐
    │ increment-user-rate- │
    │ limit(user)          │
    └──────┬───────────────┘
           │
           ▼
    ┌──────────────────────┐
    │ Return success with  │
    │ operation stats      │
    └──────────────────────┘
```

## Data Structure Relationships

```
┌─────────────────────────────────────────────────────────────┐
│                    Contract State                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Variables:                                                  │
│  ├─ whitelist-enabled: bool                                 │
│  ├─ rate-limit-enabled: bool                                │
│  └─ default-rate-limit: uint                                │
│                                                              │
│  Maps:                                                       │
│  ├─ whitelisted-operations                                  │
│  │  └─ { operation: string } → { enabled: bool }           │
│  │                                                           │
│  ├─ user-rate-limits                                        │
│  │  └─ { user: principal } → {                             │
│  │      limit: uint,                                        │
│  │      current-count: uint,                                │
│  │      reset-block: uint                                   │
│  │    }                                                      │
│  │                                                           │
│  └─ rate-limit-violations                                   │
│     └─ { user: principal, violation-index: uint } → {      │
│         timestamp: uint,                                    │
│         attempted-operation: string                         │
│       }                                                      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## Function Call Hierarchy

```
Public Functions (Owner-Only)
├─ toggle-whitelist-mode(enabled)
├─ toggle-rate-limit-mode(enabled)
├─ whitelist-operation(operation, enabled)
├─ set-user-rate-limit(user, limit, reset-block)
└─ set-default-rate-limit(limit)

Public Functions (Any User)
└─ record-operation(operation, gas-used)
   └─ Uses Private Functions:
      ├─ check-operation-allowed(operation)
      │  └─ is-operation-whitelisted(operation)
      ├─ check-rate-limit(user)
      └─ increment-user-rate-limit(user)

Read-Only Functions (Any User)
├─ is-operation-whitelisted(operation)
├─ get-user-rate-limit-status(user)
└─ get-rate-limit-violations(user)
```

## State Transitions

```
Initial State:
  whitelist-enabled = false
  rate-limit-enabled = false
  default-rate-limit = 100

Transition 1: Enable Whitelist
  toggle-whitelist-mode(true)
  → whitelist-enabled = true
  → All operations must be whitelisted

Transition 2: Whitelist Operations
  whitelist-operation("transfer", true)
  → whitelisted-operations["transfer"] = { enabled: true }

Transition 3: Enable Rate Limiting
  toggle-rate-limit-mode(true)
  → rate-limit-enabled = true
  → Users must have rate limits configured

Transition 4: Set User Rate Limit
  set-user-rate-limit(user, 50, 1000)
  → user-rate-limits[user] = { limit: 50, current-count: 0, reset-block: 1000 }

Transition 5: Record Operation
  record-operation("transfer", 1500)
  → Checks whitelist (if enabled)
  → Checks rate limit (if enabled)
  → Increments user's current-count
  → Updates user-operations stats
```

## Error Handling Flow

```
record-operation called
│
├─ Whitelist Check
│  ├─ If whitelist-enabled = false → PASS
│  ├─ If whitelist-enabled = true
│  │  ├─ If operation whitelisted → PASS
│  │  └─ If operation not whitelisted → ERR_OPERATION_NOT_WHITELISTED (u104)
│  │
│  └─ FAIL → Return error
│
├─ Rate Limit Check
│  ├─ If rate-limit-enabled = false → PASS
│  ├─ If rate-limit-enabled = true
│  │  ├─ If user has no limit → PASS
│  │  ├─ If current-count < limit → PASS
│  │  └─ If current-count >= limit → ERR_RATE_LIMIT_EXCEEDED (u105)
│  │
│  └─ FAIL → Return error
│
└─ Both checks pass → Record operation and return success
```

## Integration with Existing Contract

```
Existing Functions:
├─ record-operation (MODIFIED)
│  └─ Now includes whitelist and rate limit checks
│
├─ get-operation-cost (unchanged)
├─ estimate-batch-cost (unchanged)
├─ get-optimization-tip (unchanged)
├─ calculate-potential-savings (unchanged)
├─ compare-operations (unchanged)
├─ get-gas-trend-analysis (unchanged)
├─ get-user-gas-stats (unchanged)
├─ get-efficiency-score (unchanged)
├─ update-gas-multiplier (unchanged)
├─ simulate-gas-optimization (unchanged)
├─ get-cost-breakdown (unchanged)
├─ predict-monthly-costs (unchanged)
├─ get-optimization-recommendations (unchanged)
├─ benchmark-operation (unchanged)
├─ analyze-gas-patterns (unchanged)
├─ get-real-time-gas-estimate (unchanged)
├─ submit-gas-report (unchanged)
├─ get-contract-stats (unchanged)
├─ record-gas-snapshot (unchanged)
├─ get-gas-forecast (unchanged)
├─ get-historical-gas-data (unchanged)
├─ get-price-prediction (unchanged)
├─ get-market-analysis (unchanged)
└─ get-execution-recommendation (unchanged)

New Functions:
├─ toggle-whitelist-mode
├─ toggle-rate-limit-mode
├─ whitelist-operation
├─ set-user-rate-limit
├─ set-default-rate-limit
├─ is-operation-whitelisted
├─ get-user-rate-limit-status
└─ get-rate-limit-violations
```

## Backward Compatibility

✅ **Fully Backward Compatible**
- All new features are disabled by default
- Existing functions work unchanged
- No breaking changes to existing APIs
- Can be enabled/disabled independently

