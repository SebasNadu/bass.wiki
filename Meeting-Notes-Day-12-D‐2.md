# Meeting Notes – Day 12

## Agenda
- Share current progress and align on remaining tasks.

## Meeting Details
- **Date & Time:** Day 12, 10:00–11:10 AM  
- **Location:** On-site meeting room  
- **Participants:** All team members

## Discussion Summary

### Key Tasks by Team Members

- **Bo**
  - Implement and refine the Member Profile API endpoint
  - Continue improving the recommendation system logic

- **Alex**
  - Integrate coupon application logic into order processing
  - Connect frontend and backend functionality

- **Sebas**
  - Set up domain connection for the frontend
  - Assist with frontend-backend integration

- **San**
  - Feed expanded datasets into the server via API:
    - Additional members
    - More tags
    - New cart items
    - New orders
  - Prepare a backup strategy to export database records

- **Others**
  - Implement a scheduled batch (similar to a cron job) to update/reset the `streakCount` of `Member` entities
  - Begin preparing the presentation for Demo Day

### Progress Updates

- ✅ Completed data feeding into the server
- 🐛 Identified a bug in the recommendation system (incorrect member recommendations)
- 🚧 Frontend development for the demo is in progress
- ☁️ Added an additional EC2 instance under a load balancer (port 80):
  - Integrated the new instance into AWS CodePipeline for deployment automation
