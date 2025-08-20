# 📝 Meeting Notes – Day 07

- **Date**: *20.08.2025*
- **Sprint**: Sprint 2
- **Attendees**: Sebas, San, Bo, Alex

## 📌 Agenda

- Apply `BigDecimal` in place of `Double` for precise numerical representation.
- Continue implementing `tag` relationships with `meal` and `member` (Bo & Alex).

## ✅ Today's Tasks

- Try DevOps proposal by Sebas:
    - If unsuccessful, revert to "In-place" deployment.
- Open PR for `meal` and `member` to the `dev` branch:
    - Once merged, move on to `achievement` and `coupon`.

---

## 📣 DevOps Progress (Reported by San)

### Deployment Strategy Update

- Discarded Docker Compose Blue/Green deployment.
- Researching AWS native Blue/Green deployment.
- Currently implementing AWS Blue/Green—still in progress but not blocked.
- Confident with fallback: AWS "In-place" deployment.

### Personal Proposal

- Use **"In-place" deployment with Load Balancer** as an interim solution.
- Implement Blue/Green deployment at a later phase.
- Prioritize application feature development.

---

## 🔍 Status Check

### Team Condition

- 🟢 Green – 2
- 🟡 Yellow – 1
- 🟠 Orange – 1
- 🔴 Red – 0

### Challenges

- Time pressure with the demo deadline.
- Introducing frontend workflows into the project.

### Growth & Goals

- **Growth Areas:**
    - Continue learning through project-based development.
- **Goals:**
    - Successfully complete the course and internship.
    - Aim to begin working at DH in the new year.

### Reflections

- Continuous desire to improve delivery speed and system understanding.

### Team Relationships

- Good communication across the team.
- Collaborative efforts during integration tasks are working well.


## 📘 Meeting Log

### Morning Meeting

- **Attendees:** All crew
- **Time:** 10:10 – 11:10
- **Location:** On-site meeting room

**Discussion:**

- Reviewed today’s agenda and responsibilities.
- Agreed to:
    - Trial Sebas's DevOps proposal.
    - Submit PRs for `meal` and `member` to `dev` branch.
    - Transition to `achievement` and `coupon` features if PRs are approved.
- Performed individual **status checks**.


## 💡 Business Logic Discussion

- Move business logic from **Service Layer** to **Entity**, when logical and encapsulated.
- Draft of **Post-Order Processing Flow:**

```plaintext
-> Create Order
-> Process Order
-> Complete Order

-> Update member.streakCount based on order data

Options:
1) Handle achievement unlocking inline (in same class/method).
2) Separate achievement logic into an endpoint, syncing with frontend after order completion.
```

### Example Entity Structures

```kotlin
Member
- name, email, password, role, cartItems, tagIds, dayIds, couponIds, streakCount, id
+ increaseStreakCount(orderInfo)

Day
- name, memberId, id

Tag
- name, id

Meal
- name, quantity, price, imageUrl, description, cartItems, tags, id

Achievement
- name, requiredStreak, ..., id

Coupon
- name, ..., memberId, id
```


## 🚧 Other Progress

- **Bo**: Generated dummy `meal` data using AI and exported to `.csv`.
- **Alex**: Built a pipeline to insert `.csv` data into the database.

### Development Environment

- Created:
    - Development pipeline
    - Development instance
    - PostgreSQL development database

**Next Steps:**
- Configure DB to work with the application.
- Plan database migration using initial dataset.
- Apply `BigDecimal` over `Double` for a data type.
