# Meeting Notes – Day 09 (Sprint 2 Review)

## Date  
**August 22, 2025**  
**Time**: 10:00 – 11:00  
**Location**: Team Room  
**Attendees**: All team members present  


## Agenda

- Team lunch planning
- Core feature development progress
  - Coupon with Achievement
  - Recommendation Engine
  - AI Chat Feature
- Frontend development updates
- Fake meal data generation
- Team name restoration



## Sprint 2 Objectives Review

| Objective | Status | Assignee(s) | Notes |
|----------|--------|-------------|-------|
| Implement core features (2–3 essential API endpoints) | ☐ In Progress | Alex, Sebas, Bo |  |
| - Coupon with Achievement | ☐ In Progress | Alex, Sebas | See detailed breakdown below |
| - Recommendation | ☐ In Progress | Sebas, Bo | Flow diagram created |
| - AI Chat | ☐ Not started | Sebas |  |
| Document APIs (Swagger) | ✅ Completed | San | Executable docs not available due to CORS/network issues (possibly AWS firewall) |
| Add Swagger annotations (title, desc, auth) | ☐ Optional | San |  |
| Logging strategy (info/warn/error) | ☐ In Progress | Bo |  |
| Production deployment | ☐ In Progress | San, Sebas | Pipeline & infra ready; HTTPS and domain pending |
| - HTTPS | ☐ Pending | Sebas |  |
| - Domain | ☐ Pending | Sebas |  |
| Production DB setup and access policy | ☐ In Progress | San, Sebas | Dev DB complete; Prod DB setup pending |
| - App user without DROP privileges | ✅ Done | San |  |
| - Dev DB | ✅ Done | San, Sebas |  |
| - Prod DB | ☐ Pending | San, Sebas |  |
| Monitoring/log observability | ☐ In Progress | San | See checklist below |

#### Monitoring Tasks
- [ ] Research log consolidation for observability
  - [ ] Store logs in S3 as a buffer
- [ ] Add EC2 instance metrics
- [ ] Add application-level metrics


## Discussion Highlights

### 🍽️ Team Lunch Plan
- **When**: Monday, August 25th (Lunch)
- **Where**: TBD


### 🔧 Core Feature Logic

#### Coupon with Achievement (Alex, Sebas)
- **Flow**: Order → Payment → `OrderEvent` (Publisher-Listener Pattern)
  - [ ] Implement `OrderEvent`:
    - Check for streak increment via order data
    - Check for freedom-day (streak reset logic)
    - Check for new achievements
      - If new achievement: check for corresponding coupon
  - [ ] Coupon application during ordering - *San*
  - [ ] Transaction management - *Alex*
  - [ ] Handling failures in coupon assignment:
    - [ ] Batch job to backfill missing coupons
    - [ ] Admin feature for manual correction

#### Recommendation Engine (Sebas, Bo)
- Diagram of flow completed by Sebas
- Bo to begin feature implementation

#### AI Chat (Sebas)
- Initial feature setup to begin soon


### 💻 Frontend Development
- No major updates shared in this session


### 🍱 Fake Meal Data Generation
- Pending — needs ownership and next steps


### 🐟 Team Name Restoration
- Restored team name: **BASS – Build A Sustainable Streak**
- (Legacy joke version: *Bless All Santa Shakira*)


## Action Items

| Task | Owner |
|------|-------|
| Finalize team lunch location | All |
| Implement `OrderEvent` logic | Alex |
| Enable coupon usage in order flow | San |
| Start Recommendation feature | Bo |
| Start AI Chat feature | Sebas |
| Complete Prod DB setup | San, Sebas |
| Apply HTTPS and domain for production | Sebas |
| Develop coupon failure handling (batch + admin) | Alex, Sebas |
| Research log metrics and setup | San |
| Initiate fake data generation | TBD |

---
