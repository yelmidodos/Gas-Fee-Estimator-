# Feature Code Reference - Operation Whitelisting & Rate Limiting

## Constants Added

```clarity
(define-constant ERR_OPERATION_NOT_WHITELISTED (err u104))
(define-constant ERR_RATE_LIMIT_EXCEEDED (err u105))
```

## Data Variables Added

```clarity
(define-data-var whitelist-enabled bool false)
(define-data-var rate-limit-enabled bool false)
(define-data-var default-rate-limit uint u100)
```

## Maps Added

```clarity
(define-map whitelisted-operations
  { operation: (string-ascii 50) }
  { enabled: bool }
)

(define-map user-rate-limits
  { user: principal }
  { limit: uint, current-count: uint, reset-block: uint }
)

(define-map rate-limit-violations
  { user: principal, violation-index: uint }
  { timestamp: uint, attempted-operation: (string-ascii 50) }
)
```

## Public Functions Added

```clarity
(define-public (toggle-whitelist-mode (enabled bool))
  (if (is-eq tx-sender CONTRACT_OWNER)
    (begin
      (var-set whitelist-enabled enabled)
      (ok enabled)
    )
    ERR_UNAUTHORIZED
  )
)

(define-public (toggle-rate-limit-mode (enabled bool))
  (if (is-eq tx-sender CONTRACT_OWNER)
    (begin
      (var-set rate-limit-enabled enabled)
      (ok enabled)
    )
    ERR_UNAUTHORIZED
  )
)

(define-public (whitelist-operation (operation (string-ascii 50)) (enabled bool))
  (if (is-eq tx-sender CONTRACT_OWNER)
    (begin
      (map-set whitelisted-operations { operation: operation } { enabled: enabled })
      (ok { operation: operation, whitelisted: enabled })
    )
    ERR_UNAUTHORIZED
  )
)

(define-public (set-user-rate-limit (user principal) (limit uint) (reset-block uint))
  (if (is-eq tx-sender CONTRACT_OWNER)
    (begin
      (map-set user-rate-limits 
        { user: user }
        { limit: limit, current-count: u0, reset-block: reset-block }
      )
      (ok { user: user, limit: limit })
    )
    ERR_UNAUTHORIZED
  )
)

(define-public (set-default-rate-limit (limit uint))
  (if (is-eq tx-sender CONTRACT_OWNER)
    (begin
      (var-set default-rate-limit limit)
      (ok limit)
    )
    ERR_UNAUTHORIZED
  )
)
```

## Read-Only Functions Added

```clarity
(define-read-only (is-operation-whitelisted (operation (string-ascii 50)))
  (match (map-get? whitelisted-operations { operation: operation })
    whitelist-entry (get enabled whitelist-entry)
    false
  )
)

(define-read-only (get-user-rate-limit-status (user principal))
  (map-get? user-rate-limits { user: user })
)

(define-read-only (get-rate-limit-violations (user principal))
  (let 
    (
      (violation-count u0)
    )
    (ok {
      user: user,
      total-violations: violation-count
    })
  )
)
```

## Private Functions Added

```clarity
(define-private (check-operation-allowed (operation (string-ascii 50)))
  (if (var-get whitelist-enabled)
    (if (is-operation-whitelisted operation)
      (ok true)
      ERR_OPERATION_NOT_WHITELISTED
    )
    (ok true)
  )
)

(define-private (check-rate-limit (user principal))
  (if (var-get rate-limit-enabled)
    (match (map-get? user-rate-limits { user: user })
      rate-limit-data
      (let 
        (
          (current-count (get current-count rate-limit-data))
          (limit (get limit rate-limit-data))
        )
        (if (>= current-count limit)
          ERR_RATE_LIMIT_EXCEEDED
          (ok true)
        )
      )
      (ok true)
    )
    (ok true)
  )
)

(define-private (increment-user-rate-limit (user principal))
  (match (map-get? user-rate-limits { user: user })
    rate-limit-data
    (let 
      (
        (new-count (+ (get current-count rate-limit-data) u1))
        (limit (get limit rate-limit-data))
        (reset-block (get reset-block rate-limit-data))
      )
      (map-set user-rate-limits 
        { user: user }
        { limit: limit, current-count: new-count, reset-block: reset-block }
      )
    )
    true
  )
)
```

## Modified Function

The `record-operation` function was updated to integrate whitelist and rate limit checks:

```clarity
(define-public (record-operation (operation (string-ascii 50)) (gas-used uint))
  (match (check-operation-allowed operation)
    whitelist-ok
    (match (check-rate-limit tx-sender)
      rate-limit-ok
      (let 
        (
          (current-stats (default-to { operation-count: u0, total-gas-used: u0 } 
                                     (map-get? user-operations { user: tx-sender })))
          (new-count (+ (get operation-count current-stats) u1))
          (new-total (+ (get total-gas-used current-stats) gas-used))
        )
        (begin
          (map-set user-operations 
            { user: tx-sender }
            { operation-count: new-count, total-gas-used: new-total }
          )
          (var-set total-operations (+ (var-get total-operations) u1))
          (increment-user-rate-limit tx-sender)
          (ok { operation: operation, gas-used: gas-used, total-operations: new-count })
        )
      )
      rate-limit-err (err rate-limit-err)
    )
    whitelist-err (err whitelist-err)
  )
)
```

## Variable Definitions

All variables are clearly defined before use:
- `enabled` - boolean flag for whitelist/rate-limit modes
- `operation` - string identifier for operation type
- `user` - principal address of user
- `limit` - maximum operations allowed per user
- `current-count` - current operation count for user
- `reset-block` - block height for rate limit reset
- `whitelist-entry` - map entry containing enabled status
- `rate-limit-data` - map entry containing limit configuration
- `new-count` - incremented operation count
- `violation-count` - counter for violations

