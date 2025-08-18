# 📝 Meeting Notes — Day 04

- **Date:** *15.08.2025.*
- **Sprint:** Sprint 1
- **Attendees:** Sebas, San, Bo, Alex


## 📌 Agenda

* Divide tasks into feature-based units
* Distribute responsibilities and begin implementation
* Begin research on advanced topics for Sprint 3


## 🧾 Meeting Log

### ✅ Progress Updates

**Sebas**

* Finalized refactoring for the project’s initial codebase.
* Updated feature request issues with additional technical details.

**San**

* Added a new user flow:
  * Members receive an `achievement` along with a `coupon`.
* Swagger / Open API integration:
  * Experimenting with applying OpenAPI via library.
  * Will revisit later to decide whether to adopt it.
* Configured GitHub Actions for CI:
  * Implements build and test pipeline as a safeguard for PRs from `dev` to `main`.

**Bo**

* Researched public APIs related to food data:
  * Example: [Open Food Facts API](https://openfoodfacts.github.io/openfoodfacts-server/api/)

### 🧩 Technical Discussions

* **Data Model: Member-Day Relationship**
  * Finalized as a `OneToMany` relationship.
* **ERD Update**
  * Updated schema available here: [View ERD](https://dbdiagram.io/d/Schema-6888be9fcca18e685c413eeb)

### 🔄 Task Distribution

* Task division completed based on defined features.
* Implementation has begun; refer to [GitHub Issues](https://github.com/SebasNadu/bass/issues) for assignments.

### ✅ Sprint 1 Review

* Participated in review session with other teams and coaches.
* Prepared for Sprint 2:
  * Docker configuration in progress (application, RDS, frontend)
  * GitHub Actions configured for CI pipeline


## 🤝 Team Communication Principles

### 📜 Ground Rule 1.0

#### Creeds

* Clear and purpose-driven communication is a key value.
* Share knowledge, ideas, and updates proactively — avoid the *bus factor*.
* Mutual respect and equality are core to our team.
* Be active, be proactive.

#### Rules

* If you're unable to attend the 10:00 AM daily meeting, notify the team.
  * Meeting can be rescheduled to lunch or evening.
* Take pride in the final result — everyone contributes meaningfully.
* Communication sessions: 15–60 minutes per session.
* Decision-making:
  * Primary: Team voting
  * Secondary: `// TODO:` comments and tagging unsure items
* Slack Communication:
  * Use `[URGENT]` keyword for time-sensitive messages

> “Great teams don't avoid conflict — they have ways to handle it well.”

#### 🔁 Reflection Questions

* What kind of teammate do I want to be — especially under pressure?
* What habit can I bring to make the team feel safer and smoother?
* How can I invite feedback — and share mine — in a way that builds trust?


## 🔧 Current To-Do Items

| Issue                  | Owner |
| ---------------------- | ----- |
| [#30](https://github.com/SebasNadu/bass/issues/30) | Sebas |
| [#32](https://github.com/SebasNadu/bass/issues/32) | Sebas |
| [#24](https://github.com/SebasNadu/bass/issues/24) | San   |
| [#25](https://github.com/SebasNadu/bass/issues/25) | San   |


## 📅 Upcoming Discussion Topics

* Evaluation and selection of public food APIs
* Docker setup for development and deployment
* Monday morning merge strategy:
  * Merge PRs into `dev`
  * Prepare PR for `dev → main` transition
