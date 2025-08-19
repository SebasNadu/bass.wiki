# 📝 Meeting Notes – Day 06

- **Date**: *19.08.2025*
- **Sprint**: Sprint 2
- **Attendees**: Sebas, San, Bo, Alex

## 📌 Agenda

1. **Production Deployment**
   - Continue pushing PRs to `main` to complete deployment configuration.
   - Target: First successful deployment to production server.
2. **Meal Table Population Strategy**
   - Decide on data source:
     - Manual control + AI generation.
   - Determine how to import generated `.csv` file into the application:
     - Direct SQL import?
     - Define relationships: `tag` ↔ `member`, `tag` ↔ `meal`.
3. **API Documentation**
   - Merge PR integrating `springdoc-openapi` with Swagger UI.
4. **Technical Proposals**
   - **Sebas**: Consider using `BigDecimal` instead of `Double` for improved precision.
   - **Alex**: Relationship mapping for `tag`, `meal`, and `member`.
   - **Alex & San**: Suggest adding inline documentation for unclear logic or behavior in source code.


## 🗓️ Activity Log

### 🕘 Morning Meeting
- **Time:** 10:00 – 11:10  
- **Location:** Onsite meeting room  
- **Participants:** All team members  

#### 🔍 Discussions

- **CI/CD & Deployment**
  - Continue iterative updates via PRs to `main` until deployment pipeline stabilizes.
  - Decided to drop `docker-compose` setup for production deployment.
  - Began exploring AWS **Blue/Green** deployment strategy.
    - Currently in progress, no failures, but not yet successful.
    - Have fallback option: **In-place** deployment confirmed to be working.
- **Meal Data Population**
  - Alex & San: Responsible for generating `meal` data and exporting it to `.csv`.
  - Sebas: Will handle importing `.csv` into the database.
- **API Documentation**
  - San demonstrated Swagger UI integration using `springdoc-openapi`. -> **merged**
- **Data Type Choice**
  - Sebas proposed replacing `Double` with `BigDecimal` for numeric fields requiring higher precision.
- **Tag Relationship Modeling**
  - Alex proposed a schema to model relationships between:
    - `tag` ↔ `meal`
    - `tag` ↔ `member`
- **Code Documentation**
  - Alex & San suggested adding inline comments and documentation blocks to clarify logic, especially around properties and behaviors that are currently ambiguous.


## 📋 Current Task Distribution

| Member     | Task Description                                                                 |
|------------|-----------------------------------------------------------------------------------|
| **Sebas**  | - CI/CD deployment<br>- Handling `.csv` import<br>- BigDecimal Application.       |
| **San**    | - CI/CD deployment<br>- Swagger UI setup<br>- Code documentation initiative       |
| **Bo**     | - Designing data relationship for `tag` ↔ `meal` and `tag` ↔ `member`             |
| **Alex**   | - Data relationship design<br>- Meal data generation<br>- Code documentation      |


## ✅ Decisions & Next Steps

- Continue refining AWS deployment via **Blue/Green** approach.
- Push PRs incrementally to get CI/CD pipeline production-ready.
- Finalize meal data format and import method.
- ~~Integrate Swagger UI for internal API review.~~
- Implement precision changes with `BigDecimal`.
- Start adding inline documentation in logic-heavy parts of the codebase.
- Confirm relationship mappings and move towards implementation.
