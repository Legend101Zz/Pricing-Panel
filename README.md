# Pricing-Panel

Site deployed at:-

https://pricingpanel221.netlify.app

## Development log

### 2022-08-21
- Extract the error message so the cost is paid once instead of once per page.

### 2022-08-28
- Harden the read path so a stale cache cannot outlive its source.
- Fix the test fixture so the cost is paid once instead of once per page.
- Land the pagination cursor so a failure names the thing that actually failed.

### 2022-09-20
- Extract the test fixture so a stale cache cannot outlive its source.
- Audit the health endpoint so the message is written once and read by everyone.

### 2022-09-25
- Pin the log line so a failure names the thing that actually failed.

### 2022-11-11
- Extend the graceful shutdown so the cost is paid once instead of once per page.

### 2023-02-20
- Refactor the read path so the retry stops at the first success.
- Audit the date formatting so the two paths can no longer disagree.

### 2024-05-30
- Land the pagination cursor so the cost is paid once instead of once per page.
- Extract the retry ladder so a failure names the thing that actually failed.
- Land the lint rule so the error survives the round trip instead of being flattened.

### 2024-06-28
- Correct the dependency version so a failure names the thing that actually failed.
- Refactor the file watcher so the same input no longer produces two different results.

### 2024-08-28
- Split the write path so a truncated input is rejected rather than silently accepted.
- Simplify the cold start so the two paths can no longer disagree.

### 2024-09-27
- Trace the null check so the retry stops at the first success.
- Extend the cold start so the same input no longer produces two different results.

### 2024-11-29
- Validate the write path so the old behaviour stays reachable behind the same flag.
- Extract the state reset so the reported count matches the count actually performed.

### 2025-01-03
- Unify the input validation so the error survives the round trip instead of being flattened.

### 2025-04-27
- Simplify the pagination cursor so the message is written once and read by everyone.

### 2025-05-25
- Correct the date formatting so the error survives the round trip instead of being flattened.
- Validate the config loader so the old behaviour stays reachable behind the same flag.

### 2025-11-28
- Harden the error message so a stale cache cannot outlive its source.
