This document describes the logging configuration in the BASS application. It explains how logs are managed in **dev**, **prod**, and **test** environments using **Logback**, along with customization tips and file rotation strategy.

## Logging Framework

The BASS app uses:

- **Logback** (via Spring Boot)
- Profile-specific logging configurations in `logback-spring.xml`
- Colorized console output for better visibility
- File-based logging with rolling policies
- Muted noisy loggers (e.g., Spring internals, Liquibase, Hibernate)

## File Overview

| File                  | Purpose                                              |
|-----------------------|-----------------------------------------------------|
| `logback-spring.xml`  | Main logging configuration for `dev` & `prod` |
| `logback-test.xml`    | Simplified configuration used during test runs      |

## Profile-Based Configuration

### `dev` & `prod` Profile

- Log Level: `DEBUG` (dev) `INFO` (prod)
- Outputs:
  - Console (with colorized logs)
  - File logging (`logs/app.log`)
- Appenders:
  - `Console` (for real-time debugging)
  - `RollingFile` (persists logs across sessions)
- Muted noisy loggers:
  - `org.springframework`, `org.hibernate`, `liquibase`, etc.
- Use this command to run in `dev`:
  ```bash
  SPRING_PROFILES_ACTIVE=dev ./gradlew bootRun
- Use this command to run in `prod`:
  ```bash
  SPRING_PROFILES_ACTIVE=prod ./gradlew bootRun

### Default (No Profile)
- Log Level: `WARN`
- Appender:
  - `RollingFile` (no console output)
- Purpose:
  - Acts as fallback when no profile is set

### `test` Profile
- Config file: `logback-test.xml`
- Used by: Gradle or IDE during tests automatically
- Log Level: `INFO`
- Output: Console only
- Muted Loggers:
  - org.springframework, liquibase, hibernate, org.apache, com.zaxxer.hikari
- Use this command to run:
  ```bash
  ./gradlew test

### Log File Rotation

Log files are stored in the `logs/` directory and use a **combined time and size-based rolling strategy**. The rolling policy is configured as follows:

```xml
<rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
    <fileNamePattern>logs/app-%d{yyyy-MM-dd}.%i.log</fileNamePattern>
    <maxFileSize>10MB</maxFileSize>
    <maxHistory>10</maxHistory>
    <totalSizeCap>100MB</totalSizeCap>
</rollingPolicy>
```

#### Behavior:

  * A new log file is created daily or when the current log file reaches **10MB**.
  * The system keeps a maximum of the last **10 files**.
  * Older logs are automatically deleted when the total log directory size exceeds **100MB**.

-----

### Colorized Console Output

Log messages are color-coded in the console for better readability:

  * `INFO` — Green
  * `WARN` — Yellow
  * `ERROR` — Red

-----

### Extending and Customizing

To change log levels for specific packages or classes, you can use the `<logger>` element.

```xml
<logger name="bass" level="DEBUG"/>
```

-----

### Logging Best Practices

[Read more about Logging Best Practices](https://github.com/SebasNadu/bass/wiki/Logging-Best-Practices)

-----

### References

  [Spring Boot Logging Documentation](https://docs.spring.io/spring-boot/reference/features/logging.html#features.logging)

  [Logback Manual](https://logback.qos.ch/manual/index.html)