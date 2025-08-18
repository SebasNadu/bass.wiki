# 📝 Meeting Notes – Day 05

- **Date**: *18.08.2025*
- **Sprint**: Sprint 2
- **Attendees**: Sebas, San, Bo, Alex

## 📌 Agenda

1. **Monday Deployment**
2. **Decision on Date-Time API**
   * Options considered:
     * `Instant`: Date + Time + UTC
     * `LocalDateTime.now()`: Date + Time (system time zone)
   * **Concern**: Our server is located in South Korea. Using `LocalDateTime.now()` could introduce confusion when debugging or interpreting time-related data from different time zones.
3. **GitHub Actions for CI**
   * Workflow for build, lint, and test is in place.
   * Still need to determine approach for **dependency submission**.
4. **Static Meal Data**
   * Strategy for setting up development data for meals using public data (e.g., Open Food Facts).


## 📝 Meeting Log

### 🕙 Morning Meeting (10:00 – 11:10, All Crew, On-site)

**Key Discussions:**

* **Deployment Postponed**
  * Decision made to delay the Monday production deployment until `@sebas` finalizes Docker configuration for the deployment pipeline.
* **Standardizing Date-Time API**
  * Team agreed to use `Instant` across the codebase.
  * Plan to migrate any existing usage of `LocalDateTime` to `Instant`, starting with Bo’s PR on `ErrorResponse`.
  * Reference for clarity:
    [StackOverflow - Difference between Instant and LocalDateTime](https://stackoverflow.com/questions/32437550/whats-the-difference-between-instant-and-localdatetime)
* **Code Organization**
  * Set conventions for creating folders to group DTOs logically.
* **Food Data Handling**
  * Extract food data from Open Food Facts API dump (`.jsonl` format).
  * Parse and convert relevant data into `.csv` format.
  * Plan to import data into our database using a tool like **Liquibase** (clarify "liquidify"?).
  * Begin analyzing properties and proposing schema adjustments where needed.


## ⚙️ Activities & Progress

* **Branch Merging**
  * Started merging feature and config branches into the `dev` branch.
  * GitHub Action workflows for **build, lint, and test** have been applied successfully.
  * **Note**: Forked repositories are restricted from running GitHub Actions due to security limitations (access to env variables).
* **Production Deployment Attempt**
  * Merged `dev` into `main` for deployment testing.
  * Deployment pipeline via AWS **CodeDeploy** triggered:
    * ✅ Source fetch successful
    * ✅ Build successful
    * ❌ Deployment failed (rollback occurred)
      * Issue traced to a script problem within the deployment configuration.


## 🔜 To-Do List

1. **Complete First Production Deployment**
   * Continue refining deployment scripts.
   * Merge necessary PRs into `main` to test and stabilize the deployment pipeline.
2. **Meal Table Setup**
   * Decide data source: manually curated vs AI-generated.
   * Integrate `.csv` data into the app:
     * Evaluate import methods (e.g., SQL scripts, Liquibase).
     * Design and implement relationships between `meal`, `tag`, and `member` tables.
3. **API Documentation**
   * Review and merge PR related to API documentation using `springdoc-openapi`.
