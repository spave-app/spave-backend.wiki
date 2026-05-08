## MVP PHASE 2

### 1. Objectives

Building on the current prototype, this phase focuses on transitioning from a static directory to an interactive platform that drives user engagement and prepares the foundation for monetization. We will systematically replace fake listings with real court data while parallelizing venue outreach and availability syncing, keeping the availability module decoupled to allow future swapping of sync logic (iCal, API, etc.) without refactoring the core system.

Authentication and sticky/retention features (saved favorites, availability alerts, watchlists) will be implemented to capture user registrations ahead of marketing campaigns (Instagram, TikTok, etc.), ensuring we have an engaged audience when we scale outreach. Finally, we will lay the groundwork for future payment processing, promotions, and deal management, ensuring a clean path from discovery to transaction without disrupting existing functionality.

---

### 2. Feature Roadmap

| ID | Feature | Dependency | Difficulty | Link |
|----|---------|------------|------------|------|
| F1 | [Authentication](#f1-authentication) | — | 2 | [↓](#f1-authentication) |
| F2 | [Outdoor Courts Availability](#f2-outdoor-courts-availability) | — | 4 | [↓](#f2-outdoor-courts-availability) |
| F3 | [Courts Availability](#f3-courts-availability) | F1* | 5 | [↓](#f3-courts-availability) |
| F4 | [Save Favorite Courts](#f4-save-favorite-courts) | F1 | 1 | [↓](#f4-save-favorite-courts) |
| F5 | ["Watch" Outdoor Court](#f5-watch-outdoor-court) | F1, F2 | 1 | [↓](#f5-watch-outdoor-court) |
| F6 | [Availability Alerts](#f6-availability-alerts) | F1, F3 | 4 | [↓](#f6-availability-alerts) |
| F7 | [Courts View Count](#f7-courts-view-count) | F2 | 1 | [↓](#f7-courts-view-count) |
| F8 | [PWA Download](#f8-pwa-download) | — | 2 | [↓](#f8-pwa-download) |
| F9 | [Technical Foundation](#f9-technical-foundation) | — | 4 | [↓](#f9-technical-foundation) |

> *F3 depends on F1 only if seeing availability requires authentication (recommended).*

---

### 3. Feature Breakdown

#### F1: Authentication

Enable users to create accounts and log in to access personalized features. Establishes user identity for favorites, alerts, and future payments.

- Email/password signup and login
- Session management (JWT or cookies)
- Protected routes and API endpoints
- User profile page (name, email, avatar)
- Basic user settings

[↑ Back to Roadmap](#2-feature-roadmap)

---

#### F2: Outdoor Courts Availability

Display availability for outdoor courts using scraped data without real-time sync. Provides immediate value while more complex integrations are built.

- Scrape outdoor court schedules from public sources (city websites, Google Maps)
- Display availability in a simple list or calendar view
- Mark courts as "likely available" based on historical patterns

[↑ Back to Roadmap](#2-feature-roadmap)

---

#### F3: Courts Availability

Sync real-time availability from venue booking systems (Bond Sports, iCal, etc.) to show users which time slots are free. This is the core technical bridge between Spave and existing venue infrastructure.

- iCal import for venues that provide export URLs
- API integration for providers with open APIs (where available)
- Store availability data in a normalized database schema
- Display available/blocked time slots on court detail pages
- Refresh availability on a scheduled basis (cron job)

[↑ Back to Roadmap](#2-feature-roadmap)

---

#### F4: Save Favorite Courts

Allow users to bookmark courts they like for quick access later. Encourages return visits and builds a personalized experience.

- Add "Save to favorites" button on court cards and detail pages
- Create favorites database table (user_id, court_id, timestamp)
- Display saved courts on a dedicated "My Favorites" page
- Remove from favorites option

[↑ Back to Roadmap](#2-feature-roadmap)

---

#### F5: "Watch" Outdoor Court

Let users "watch" specific outdoor courts to monitor their status without syncing full availability. Keeps users engaged while more complex availability features are built. Allows users to see how busy a court might be at certain times.

- Add "Watch" button on outdoor court pages
- Store watched courts in a separate table (user_id, court_id, alert_enabled)
- Display watched courts on user dashboard
- Display watch count on each outdoor court

[↑ Back to Roadmap](#2-feature-roadmap)

---

#### F6: Availability Alerts

Notify users when a previously booked or unavailable court becomes free. Turns passive browsing into active engagement and solves a core user pain point.

- User sets alert on a specific court and time slot
- Background job checks availability changes at regular intervals
- Send email or push notification when slot becomes free
- Alert management page (view, disable, delete)
- Prevent duplicate alerts (same user, same court, same time)

[↑ Back to Roadmap](#2-feature-roadmap)

---

#### F7: Courts View Count

Track how many times each court has been viewed to identify popular listings and provide analytics to venues. Drives data-informed decisions.

- Increment counter on each court page view (unique per session or total)
- Display view count on venue dashboard (future feature)
- Store daily or weekly aggregates for trend analysis
- Basic protection against bots and refresh spam

[↑ Back to Roadmap](#2-feature-roadmap)

---

#### F8: PWA Download

Convert the web app into a Progressive Web App so users can "install" it on their phone's home screen. Improves retention and feels more app-like without building native.

- Generate manifest.json with icons and theme colors
- Add service worker for offline fallback and faster loading
- Configure iOS meta tags for "Add to Home Screen" support
- Test install prompt on Android (Chrome) and iOS (Safari)

[↑ Back to Roadmap](#2-feature-roadmap)

---

#### F9: Technical Foundation

Establish the development infrastructure and code quality practices that enable fast, reliable shipping. Includes CI/CD, testing, error tracking, and code quality tooling.

- Set up GitHub Actions for CI (lint, test, build on PR)
- Add pre-commit hooks (Husky + lint-staged)
- Integrate Sentry for error tracking
- Configure database indexes for slow queries
- Add idempotency keys for booking endpoints
- Set up staging environment separate from production
- Write basic unit and integration tests for critical paths

[↑ Back to Roadmap](#2-feature-roadmap)

---

## 4. What's Next (Revised)

After Phase 2, the focus shifts from retention features to revenue and growth.

#### Booking & Cancellation Sync

Before adding payments, Spave must reliably sync not just availability but also confirmed bookings and cancellations with venue systems. This ensures that when a user books through Spave, the venue's calendar updates instantly, and when a venue cancels, the user is notified. Requires two-way API integration with providers like Bond Sports or iCal-based confirmations as a fallback.

#### Payment Integration

Implement Stripe Connect to handle payments, commissions, and payouts. This unlocks the core revenue model and allows venues to accept bookings directly through Spave.

#### Venue Outreach at Scale

Expand beyond manual outreach. Build a repeatable process to onboard venues using email sequences, CRM tools, and partnerships with booking providers like Bond Sports and Activity Messenger.

#### Marketing & Launch

Activate waitlist users through email campaigns, launch on Instagram/TikTok to drive player signups, and use Socceroof as a case study to attract more venues.