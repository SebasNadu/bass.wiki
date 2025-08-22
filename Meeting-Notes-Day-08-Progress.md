# 📝 Meeting Notes – Day 08

- **Date**: *21.08.2025*
- **Sprint**: Sprint 2
- **Attendees**: Sebas, San, Bo, Alex


## 📌 Agenda

### 1. Progress Check on Feature Implementation

- **Tag–Meal–Member Relationship (Bo & Alex)**    
    - `tag` entity has been merged.
    - Relationship with `meal` established.
    - Relationship with `member` is still in progress.
- **Meal Feature (Alex)**
    - `meal` entity merged.
    - Connected with `tag`.
- **Coupon–Member Relationship (Alex)**
    - `coupon` entity merged.
    - Relationship with `member` established.
- **Achievement–Coupon–Member (Sebas)**
    - Implementation completed for `achievement` and its connection with `coupon`.
    - Ongoing work to connect with `member`.
- **Day–Member Feature (San)**
    - `day` entity implemented.
    - Working on service layer and exception handling.
    - Relationship with `member` is in progress.

### 2. Merge Strategy

- Plan to consolidate feature branches (`meal`, `tag`, `day`, `member`, `coupon`) into a single PR to `dev`.

### 3. BigDecimal & Logging Strategy

- Apply `BigDecimal` instead of `Double` across domain models.
- Implement and refine logging strategy (`info`, `warn`, `error`) per domain:
    - **Alex** – `coupon`
    - **San** – `day`
    - **Sebas** – `achievement`
    - **Bo** – general logging strategy refinement

### 4. Sprint 2 Review Preparation

- Prepare for Friday’s Sprint 2 Review
    - Ensure essential features and documentation are ready.


## ✅ Sprint 2 Status

|Task|Status|
|---|---|
|Implement core features (2–3 essential API endpoints)|☐|
|Document APIs (Swagger, ideally automated)|✅|
|Define and apply a logging strategy (`info`, `warn`, `error`)|☐|
|Deploy service to production (HTTPS & custom domain)|☐|
|– Deployment pipeline|✅|
|– Instance|✅|
|– Load balancer|✅|
|– Dev-database|☐|
|– HTTPS|☐|
|– Domain|☐|
|Set up production DB env & policy to prevent table drops|☐|
|– Create application-specific user with limited permissions|☐|
|Integrate monitoring tools / log-based observability|☐|


## 📖 Discussion Summary

### Morning Meeting

- All team members joined the session.
- Agenda and current progress were reviewed together.
- Each member shared updates and challenges.

### Progress Highlights

- **Bo**: Updated general logging structure and began refining environment-specific logging.
- **Sebas**: Worked on database connection configurations for different environments.
- **Alex**: Applied `BigDecimal` to replace `Double` and experimented with Event-Driven (Pub-Sub) design.
- **San**: Delivered the `day` module.
- **Sebas & San**: Liquibase now successfully updates our database schemas! 🎉

---

## 🔮 Upcoming Topics

- 🍽️ Decide on when and where to eat out as a team
- 🧩 Frontend Development
- 💡 Core Logic Features:
    - Coupon–Achievement linkage
    - Meal Recommendation Engine
    - AI Chat integration
- 🍱 Generate fake meal data for testing
- 🏷️ Team Name Restoration: **BASS – Build A Sustainable Streak**
