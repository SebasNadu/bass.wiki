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

Log files are stored in the logs/ directory and follow a combined time and size-based rolling strategy:
  ```bash
  <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
      <fileNamePattern>logs/app-%d{yyyy-MM-dd}.%i.log</fileNamePattern>
      <maxFileSize>10MB</maxFileSize>
      <maxHistory>10</maxHistory>
      <totalSizeCap>100MB</totalSizeCap>
  </rollingPolicy>

  ```bash

#### Behavior:
- A new log file is created daily or after the file reaches 10MB
- Keeps last 10 files
- Deletes old logs when total log size exceeds 100MB

### Colorized Console Output
- `INFO` — Green
- `WARN` — Yellow
- `ERROR` — Red

[Logging Best Practices](url)
