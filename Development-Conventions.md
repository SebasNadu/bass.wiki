# Development Conventions in bass

## Coding Convention

1. Adopt IDE formatting with `ktlint` settings
2. Follow [Kotlin Coding Convention](https://kotlinlang.org/docs/coding-conventions.html)
3. For Date-Time API,
    - Use `Instant`, rather than `LocalDateTime.now()` to prevent confusion occurred by date and time value generation based on the location.
    - `Instant` only generate date and time based on UTC.

## Git Commit Convention

1. Follow the **AngularJS commit message convention**

## Pull Request Convention

1. Respect and Follow the **PR Template**
    - The template is currently saved in our Wiki
    - applied to the codebase in `.github/pull_request_template.md`

## Branch Strategy & Git Rules

- use `main` branch as our **deployment branch**
- use `dev` branch as our **development branch**
- Applied branch protection rules:
    - No direct push to `main`
    - Pull Request + Approval required for merges
- choose **feature-based branching strategy**
    - branch naming convention is following:
        - format: `{flag}/{title}`
        - ex) `feat/implement_recommendation_logic`, `config/apply_dependency`, `fix/third_party_exception`
- merge and deploy strategy into `main`
    - Monday & Friday mornings when having team daily meeting
