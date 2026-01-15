# Step-by-Step Implementation Guide

## Feature: Operation Whitelisting & Rate Limiting System

### Prerequisites
- Clarinet installed and configured
- Gas Fee Estimator contract deployed
- Contract owner access

---

## Implementation Steps

### Step 1: Enable Whitelist Mode
**Purpose**: Activate operation whitelisting enforcement

```clarity
(contract-call? .gas-fee-estimator toggle-whitelist-mode true)
```

**Expected Result**: Returns `(ok true)`

---

### Step 2: Whitelist Approved Operations
**Purpose**: Specify which operations are allowed

```clarity
(contract-call? .gas-fee-estimator whitelist-operation "transfer" true)
(contract-call? .gas-fee-estimator whitelist-operation "staking" true)
(contract-call? .gas-fee-estimator whitelist-operation "contract-call" true)
(contract-call? .gas-fee-estimator whitelist-operation "mint-nft" true)
```

**Expected Result**: Each returns `(ok { operation: "...", whitelisted: true })`

---

### Step 3: Enable Rate Limiting Mode
**Purpose**: Activate per-user rate limit enforcement

```clarity
(contract-call? .gas-fee-estimator toggle-rate-limit-mode true)
```

**Expected Result**: Returns `(ok true)`

---

### Step 4: Set Default Rate Limit
**Purpose**: Configure default limit for all users

```clarity
(contract-call? .gas-fee-estimator set-default-rate-limit u100)
```

**Expected Result**: Returns `(ok u100)`

---

### Step 5: Configure User-Specific Rate Limits
**Purpose**: Set custom limits for specific users

```clarity
(contract-call? .gas-fee-estimator 
  set-user-rate-limit 
  'SP2JXKMH002PrL641Q1ZET8A0YQCNMJGVGSTPGKF 
  u50 
  u1000)
```

**Expected Result**: Returns `(ok { user: 'SP2JXKMH002PrL641Q1ZET8A0YQCNMJGVGSTPGKF, limit: u50 })`

---

## Verification Steps

### Verify Whitelist Status
```clarity
(contract-call? .gas-fee-estimator is-operation-whitelisted "transfer")
```

**Expected Result**: Returns `true`

---

### Verify Rate Limit Status
```clarity
(contract-call? .gas-fee-estimator 
  get-user-rate-limit-status 
  'SP2JXKMH002PrL641Q1ZET8A0YQCNMJGVGSTPGKF)
```

**Expected Result**: Returns `(some { limit: u50, current-count: u0, reset-block: u1000 })`

---

### Check Violations
```clarity
(contract-call? .gas-fee-estimator 
  get-rate-limit-violations 
  'SP2JXKMH002PrL641Q1ZET8A0YQCNMJGVGSTPGKF)
```

**Expected Result**: Returns `(ok { user: 'SP2JXKMH002PrL641Q1ZET8A0YQCNMJGVGSTPGKF, total-violations: u0 })`

---

## Testing Scenarios

### Scenario 1: Whitelisted Operation
```clarity
(contract-call? .gas-fee-estimator record-operation "transfer" u1500)
```

**Expected**: Success - operation recorded

---

### Scenario 2: Non-Whitelisted Operation (Whitelist Enabled)
```clarity
(contract-call? .gas-fee-estimator record-operation "unknown-op" u1500)
```

**Expected**: Error - ERR_OPERATION_NOT_WHITELISTED (u104)

---

### Scenario 3: Rate Limit Exceeded
After reaching limit (50 operations):
```clarity
(contract-call? .gas-fee-estimator record-operation "transfer" u1500)
```

**Expected**: Error - ERR_RATE_LIMIT_EXCEEDED (u105)

---

### Scenario 4: Disable Whitelist
```clarity
(contract-call? .gas-fee-estimator toggle-whitelist-mode false)
(contract-call? .gas-fee-estimator record-operation "any-operation" u1500)
```

**Expected**: Success - any operation allowed when whitelist disabled

---

## Configuration Examples

### Strict Security (All Features Enabled)
```clarity
(toggle-whitelist-mode true)
(whitelist-operation "transfer" true)
(whitelist-operation "staking" true)
(toggle-rate-limit-mode true)
(set-default-rate-limit u50)
```

### Permissive Mode (All Features Disabled)
```clarity
(toggle-whitelist-mode false)
(toggle-rate-limit-mode false)
```

### Selective Enforcement
```clarity
(toggle-whitelist-mode true)
(whitelist-operation "transfer" true)
(toggle-rate-limit-mode false)
```

---

## Troubleshooting

**Issue**: Operation rejected with ERR_OPERATION_NOT_WHITELISTED
- **Solution**: Whitelist the operation using `whitelist-operation`

**Issue**: Operation rejected with ERR_RATE_LIMIT_EXCEEDED
- **Solution**: Increase user limit with `set-user-rate-limit` or wait for reset

**Issue**: Cannot call owner functions
- **Solution**: Ensure you're calling from CONTRACT_OWNER address

---

## Compilation Verification

```bash
clarinet check
```

**Expected Output**: No errors, return code 0

✅ **Implementation Complete**

