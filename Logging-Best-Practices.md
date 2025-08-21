## Logging Best Practices

### General Guidelines

#### Avoid System.out.println()
Use structured logging:  
```
log.debug();
log.info();
```

### Use Clear, Meaningful Messages
- Provide enough context without being verbose.

### Don’t Log Sensitive Data
- Avoid logging passwords, tokens, or credit card numbers.

### Use Consistent Logging Across the App
- Use the same logging pattern across services/modules.
- Avoid mixing logging styles like LoggerFactory, System.out, etc.

## Log Levels and When to Use

| Level  | Usage Context                          | Profile Scope       | Examples                        |
|--------|--------------------------------------|---------------------|--------------------------------|
| TRACE  | Extremely detailed, low-level debugging | Rarely used        | HTTP headers, payloads          |
| DEBUG  | Diagnostic info during development    | Dev profile only    | Service flow, SQL statements    |
| INFO   | Key application events                | Dev, test, prod     | App started, user logged in     |
| WARN   | Unexpected behavior, not failures     | All profiles        | Retry attempts, deprecated APIs |
| ERROR  | Errors or exceptions affecting flow   | All profiles        | DB failure, crashes             |

## Maintenance Tips
- Keep logs clean – Avoid overwhelming dev logs with excessive DEBUG.
- Rotate and compress logs – Handled by SizeAndTimeBasedRollingPolicy.
- Monitor logs in prod – Use `tail logs/app.log` or send to a centralized logging service.
- Log at the source – Log where the event occurs (e.g., controller, service).

## Common Mistakes to Avoid
- Logging entire stack traces at INFO level
- Logging full payloads of sensitive requests
- Duplicating error logs across layers (e.g., controller + service)
- Using inconsistent formats across classes/modules