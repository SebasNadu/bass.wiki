# 📝 Meeting Notes - Day 03

📅 **Date**: 14.08.2025.

## 📌 Agenda

* Add tasks to **GitHub Projects**
* Research more about **Open Food APIs**
* Apply the new **Pull Request (PR) template**
* Begin refactoring our new codebase


## 🗒️ Meeting Log

### 🔄 User Flow Discussion

* **San** presented new [**User Flow Charts**](https://github.com/SebasNadu/bass/wiki/User-Flow-Charts) to visualize service logic:

  * Member Registration
  * Order a *healthy* meal on a *Non-Freedom Day*
  * Order a *non-healthy* meal on a *Non-Freedom Day*
  * Order a *healthy* meal on a *Freedom Day*

* Discussed how to implement these flows, including whether each API endpoint should map directly to a UI page component.


### 🚀 Codebase Initialization & Branching

* **Sebas** committed the initial codebase.
* Introduced new **branch naming convention**:
  Format: `{prefix}/{description}`
  Examples:

  * `feat/product_to_meal`
  * `fix/bug_from_controller`
  * `config/add_dotenv_dependency`


### 🧹 Refactoring & Implementation Start

* Created branch: `feat/product_to_meal`

  * Pair programming session with:

    * **Driver**: Sebas
    * **Navigators/Observers**: San, Alex, Bo
  * Refactored `product` and `option` to `meal`
  * ✅ Application runs without exit
  * ✅ Tests pass without failure


### 📚 Documentation

* Added **Development Conventions** to GitHub Wiki, including:

  * Coding conventions
  * Git commit rules
  * PR template usage
  * Branching strategy


### 🔍 Research & Planning

* **Bo** began researching and drafting a proposal for the **Recommendation System** implementation.


### 📊 Sprint Review 1/2 Preparation

* Discussed presentation content for upcoming Sprint Review:

  * **Team Name**: *bass*

  * **Project Name**: *bass*

  * **Project MVP** (San):

    * A healthy meal ordering service
    * Users can select 1–2 “freedom days” per week for fast food
    * Remaining days prioritize healthy meals

  * **Key Features** (Alex):

    * Meal recommendation system
    * Achievement-based coupons

  * **Deliverables**:

    * (Sebas) Database ERD
    * (Bo) User Stories
    * (San) User Flow Charts

  * **Collaboration Tools** (mentioned only):

    * GitHub Projects / Issues / PRs / Wiki
    * Miro

  * **Development Conventions** (San):

    * Coding / commit / PR conventions
    * Git rules and branch strategy


### 🧭 Sprint 3 Outlook

* Brief discussion on how to handle more advanced Sprint 3 topics


### ✅ Current Status

* Codebase refactored and initialized
* Repo forked & cloned by all members
* Ready to begin implementation 🚀


### TODOs

- [ ] Divide tasks into features
- [ ] Distribute tasks and start implementation
- [ ] Research on advanced topics for sprint 3
