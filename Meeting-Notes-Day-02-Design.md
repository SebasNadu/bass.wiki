# 📝 Meeting Notes — Day 02

**Date:** 13.08.2025.  
**Attendees:** Alex, Sebas, Bo, San  

## 📌 Agenda

* Decide whether to use a starter **codebase** or start **from scratch**
* Explore integrating **Swagger** for API documentation
* Discuss **coding convention**, **commit convention**, and **PR template**
* Decide on **test libraries** to use

## 🗒️ Discussion Summary

### 🔍 Review

* Showcased our **Team Wiki**
* Reviewed **Day 01** meeting notes

### 💻 Development Conventions

#### Coding Convention

* Adopt IDE formatting with `ktlint` settings

#### Git Commit Convention

* Follow the **AngularJS commit message convention**

#### Pull Request Template

* Introduced a new **PR template** in our Wiki
* Will be applied to the codebase later

### 🧩 Database Design (ERD)

Defined initial entities and their relationships:

#### 🔗 Bridge Tables (Many-to-Many)

* `member_day`
* `meal_tag`
* `member_tag`
* `member_achievement`

#### 📦 Core Entities

* `member`
* `day` (weekday)
* `meal`
* `tag`
* `achievement`
* `coupon` (One-to-Many from `member`)

> **Justin's Comment**
> Starting from an ERD/schema isn't ideal for OOP.
> He recommends focusing on **Object Diagrams** or **User Flows** as more object-oriented approaches.


### 🧱 Entity Design

* Entity design will be **referenced from the ERD**
* Not a perfect fit for OOP, but accepted as a **valid starting point**


## 🧑‍💻 Codebase Decision

* Team members presented their codebases
* Chosen codebase: **Sebas' codebase**


### 🔧 Refactoring Plan

* Refactor collaboratively via **pair programming**
* Start with entity renaming:

  * `Product` → `Meal`
  * `Option` → `Tag`


## ✅ TODOs

* [ ] Add tasks to **GitHub Projects**
* [ ] Research more about **Open Food APIs**
* [ ] Apply the new **PR template** into the repository
* [ ] Start refactoring our new codebase
