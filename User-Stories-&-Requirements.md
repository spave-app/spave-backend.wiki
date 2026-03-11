# 1. Epic Overview

## 1.1 Epic 1: Authentication

The gateway to personalized features. Users can sign up with phone number, email or Google in under 30 seconds. After login, they access saved spaces, bookings, and listing management. The flow is minimal, only essential info collected. Users are redirected back to where they left off (booking or listing). One account works for both renting and hosting.

## 1.2 Epic 2: Listing (Host)

The host onboarding flow where empty space becomes a bookable asset. Hosts provide photos, description, pricing, availability, and rules. The process is a guided wizard, simple enough to complete in 5-10 minutes. Hosts can save drafts and publish when ready. After publishing, the space appears in search immediately.

## 1.3 Epic 3: Listing (Renter)

The space discovery and viewing experience. Renters browse a map or list view, filter by activity, price and location, and tap into detailed listings. Every detail is visible: photos, amenities, rules, reviews, host info, time slots, and pricing. The booking widget is prominently displayed but only functional for logged-in users. Renters can also search for specific keywords, areas or activities.

## 1.4 Epic 4: Booking

The transaction moment. After selecting dates/times, renters review the full breakdown, add optional message to host, and pay. Booking is instant if host has instant book enabled; otherwise, it's a request. Confirmation is shown immediately and emailed. The calendar blocks the slot to prevent double bookings.

## 1.5 Epic 5: Management

The dashboard for both roles. Hosts manage incoming requests, upcoming bookings, and earnings. Renters view upcoming and past bookings, access instructions, and rebook favorites. This is the command center for all activity.

## 1.6 Epic 6: Check in/out

The operational flow for accessing the space. Hosts provide access instructions (code, key location, door instructions) that are revealed to renters 12-24 hours before booking. After the booking, both parties confirm the space was used appropriately. This closes the loop and triggers payment release.

## 1.7 Epic 7: Payment

The financial engine. Renters pay at booking; funds are held in escrow until after successful check-out. Hosts receive payouts on a schedule (e.g., 24h after booking). Both sides can see transaction history. Refunds and disputes handled manually for MVP.

## 1.8 Epic 8: Reviews

The trust layer. After booking completion, both parties rate each other. Reviews are hidden until both submitted to prevent retaliation. Reviews appear on profiles and space pages, building community trust over time. High ratings improve discovery ranking.

## 1.9 Epic 9: Verification

The safety foundation. Basic verification (email, phone) builds initial trust. Verified users get badges that increase booking conversion. Future (or current) versions can add ID verification, business licenses, etc. Verification is optional but encouraged.

# 2. User Stories

---

### 2.1 Epic 1: Authentication

| ID | User Story | Acceptance Criteria |
|----|------------|---------------------|
| 1.1 | As a visitor, I want to sign up with my phone number so I can quickly create an account | - Phone number input with country code<br>- SMS verification code<br>- Code expires after 10 minutes<br>- Resend option after 60 seconds<br>- Name field after verification |
| 1.2 | As a visitor, I want to sign up with email so I have an alternative to phone | - Email, password, name fields<br>- Password strength indicator<br>- Email verification link<br>- Can skip verification initially |
| 1.3 | As a visitor, I want to sign up with Google so I don't need another password | - Google OAuth integration<br>- Auto-fill name from profile<br>- One-click flow<br>- Redirect back to original page |
| 1.4 | As a user, I want to log in so I can access my account | - Email/phone + password fields<br>- "Remember me" option<br>- Clear error messages<br>- Password reset link |
| 1.5 | As a user, I want to reset my password if I forget it | - "Forgot password" link<br>- Email with reset link<br>- Link expires after 24 hours<br>- Confirm new password |
| 1.6 | As a user, I want to log out so I can secure my account on shared devices | - Logout button in profile menu<br>- Session ends immediately<br>- Redirect to home page |

---

### 2.2 Epic 2: Listing (Host)

| ID | User Story | Acceptance Criteria |
|----|------------|---------------------|
| 2.1 | As a host, I want to start listing my soccer court so I can earn money from unused time | - "List your space" CTA in profile and footer<br>- Step indicator showing progress<br>- Can save draft and continue later<br>- Takes less than 2 minutes to start |
| 2.2 | As a host, I want to add photos so renters can see the court quality | - Upload from device or take photo<br>- Drag to reorder photos<br>- Minimum 3, maximum 10 photos<br>- First photo becomes cover image<br>- Crop and rotate options |
| 2.3 | As a host, I want to describe my court so renters understand what it offers | - Title field (max 60 chars)<br>- Description field (max 500 chars)<br>- Court size: 5v5, 7v7, full-size options<br>- Surface type: turf, hardcourt, grass<br>- Indoor/outdoor toggle |
| 2.4 | As a host, I want to set my location accurately so renters can find me | - Address search with autocomplete<br>- Pin drops on map for confirmation<br>- Can drag pin to adjust exact location<br>- Show approximate location publicly<br>- Exact address revealed after booking |
| 2.5 | As a host, I want to set my hourly rate so I get paid fairly | - Price input ($/hour)<br>- Currency selection (CAD)<br>- Suggested pricing based on similar courts<br>- Different rates for evenings/weekends? (MVP = one rate) |
| 2.6 | As a host, I want to set my availability so I'm not booked when the court is taken | - Weekly schedule template (e.g., Mon-Fri 6pm-11pm)<br>- Block specific dates (holidays, maintenance)<br>- Set minimum hours (default 1)<br>- Set maximum hours (default 3) |
| 2.7 | As a host, I want to set my booking preference so I control who books | - Instant book ON/OFF toggle<br>- If OFF, manual approval required<br>- Default = OFF for new hosts (builds trust) |
| 2.8 | As a host, I want to list amenities so renters know what's included | - Checkbox list: changing rooms, parking, lights, equipment rental, benches, water fountain<br>- Free text for other amenities<br>- Required? (MVP = optional but encouraged) |
| 2.9 | As a host, I want to set rules so my court is respected | - Default rules provided: no smoking, clean up after use, no glass bottles<br>- Custom rules field<br>- Max 200 chars |
| 2.10 | As a host, I want to preview my listing before publishing so I see what renters see | - Preview button shows full listing view<br>- Can edit from preview<br>- See photos, description, pricing as renter would |
| 2.11 | As a host, I want to publish my listing so it goes live immediately | - Publish button<br>- Success screen with next steps<br>- Option to share listing link<br>- Listing appears in search within minutes |
| 2.12 | As a host, I want to edit my listing after publishing so I can update info | - Edit button on host dashboard<br>- Same fields as creation<br>- Changes go live immediately<br>- Edit history not needed for MVP |

---

### 2.3 Epic 3: Listing (Renter)

| ID | User Story | Acceptance Criteria |
|----|------------|---------------------|
| 3.1 | As a renter, I want to see a map of soccer courts near me so I can find options in my area | - Map fills most of screen on mobile<br>- Pins show price on tap<br>- Custom pin color (berry)<br>- "Use my location" button<br>- Map centers on user location with permission |
| 3.2 | As a renter, I want to search by neighborhood or address so I can find courts where I need them | - Search bar with autocomplete<br>- Map recenters on selected location<br>- Recent searches saved locally<br>- Clear search button |
| 3.3 | As a renter, I want to filter courts by price so I stay within budget | - Price range slider ($0-$200)<br>- Real-time result count update<br>- Can set min and max<br>- Clear filters button |
| 3.4 | As a renter, I want to filter by court size so I find the right fit for my group | - Filter chips: 5v5, 7v7, Full-size<br>- Can select multiple<br>- Results update immediately<br>- Active filters highlighted |
| 3.5 | As a renter, I want to filter by indoor/outdoor so I can plan around weather | - Indoor/outdoor toggle<br>- "Both" option default<br>- Results update immediately |
| 3.6 | As a renter, I want to switch between map and list view so I can browse my preferred way | - Toggle button (map/list)<br>- List view shows cards with photo, name, price, distance<br>- Infinite scroll in list view<br>- Map view persists filters |
| 3.7 | As a renter, I want to see basic court info without leaving the map so I can quickly compare | - Pin tap shows mini card<br>- Mini card: photo, name, price, rating<br>- "Quick view" button<br>- Tap mini card to go to full listing |
| 3.8 | As a renter, I want to view full court details so I can decide if it's right for my team | - Photo gallery with swipe<br>- Amenities with icons<br>- House rules section<br>- Host name and response rate<br>- Location map with approximate pin<br>- Reviews section with ratings |
| 3.9 | As a renter, I want to see available time slots so I know when I can book | - Calendar view (current + next month)<br>- Available slots highlighted<br>- Gray out past/unavailable<br>- Select start time and duration<br>- Shows price in real-time |
| 3.10 | As a renter, I want to see pricing breakdown so there are no surprises | - Hourly rate × hours<br>- Service fee (if any)<br>- Total displayed prominently<br>- Tooltip explaining fees |
| 3.11 | As a renter, I want to save courts so I can book them later | - Heart/save icon on listing card and detail page<br>- Saved list in profile<br>- Remove from saved option<br>- See if saved court price changes |
| 3.12 | As a renter, I want to share court listings with my team so we can decide together | - Share button on listing<br>- Native share sheet (mobile)<br>- Copy link option (desktop)<br>- Link opens listing (no login required to view) |

---

### 2.4 Epic 4: Booking

| ID | User Story | Acceptance Criteria |
|----|------------|---------------------|
| 4.1 | As a renter, I want to select date and time for my soccer game so I can book the court | - Date picker (calendar)<br>- Available time slots shown<br>- Can't select past dates<br>- Duration selector (1-3 hours default)<br>- Real-time price calculation |
| 4.2 | As a renter, I want to add a message to the host so I can communicate special requests | - Optional text field before booking<br>- Character limit (300)<br>- Preview before send<br>- Can include phone number for day-of coordination |
| 4.3 | As a renter, I want to review my booking details before paying so there are no mistakes | - Summary card: date, time, duration<br>- Court name and location<br>- Price breakdown<br>- Host name and response rate<br>- Edit button to go back |
| 4.4 | As a renter, I want to pay for my booking so it's confirmed | - Payment form (Stripe)<br>- Card only (MVP)<br>- Save card option for future<br>- Loading state during processing<br>- Error handling for declined cards |
| 4.5 | As a renter, I want to receive confirmation so I know it worked | - Confirmation screen with booking ID<br>- Email confirmation sent<br>- Add to calendar option (download .ics)<br>- Countdown to booking |
| 4.6 | As a renter, I want to request a booking if host requires approval | - "Request to book" button instead of instant<br>- Pending state with estimated response time<br>- Notification when approved/declined<br>- No payment until approved |
| 4.7 | As a host, I want to receive booking requests so I can approve or decline | - Notification (email + in-app)<br>- Request details: date, time, renter name<br>- Approve/Decline buttons<br>- Auto-decline after 24 hours no response |
| 4.8 | As a host, I want to approve a booking so the renter can pay and confirm | - Approve button sends payment link to renter<br>- Calendar blocks slot provisionally<br>- If renter doesn't pay within 24h, slot releases |

---

### 2.5 Epic 5: Management

| ID | User Story | Acceptance Criteria |
|----|------------|---------------------|
| 5.1 | As a host, I want to see incoming booking requests so I can respond quickly | - List of pending requests in dashboard<br>- Sort by newest first<br>- Request shows: renter name, date, time, duration<br>- Message preview<br>- Approve/Decline buttons |
| 5.2 | As a host, I want to see my upcoming bookings so I can prepare the court | - Calendar view of confirmed bookings<br>- List view alternative<br>- Each booking shows: time, renter name, contact<br>- Check-in/out times highlighted |
| 5.3 | As a host, I want to message renters before their booking so we can coordinate | - In-app messaging thread per booking<br>- Push/email notifications<br>- Can share access instructions<br>- Message history visible |
| 5.4 | As a host, I want to block dates on my calendar so I don't get booked | - Calendar with block option<br>- Block single or multiple days<br>- Recurring block (e.g., every Sunday)<br>- Reason optional (maintenance, closed) |
| 5.5 | As a host, I want to cancel a booking if something urgent comes up | - Cancel button with reason field<br>- Penalty logic? (MVP = free cancellation)<br>- Notification to renter<br>- Refund initiated automatically |
| 5.6 | As a host, I want to see my earnings so I track income | - Earnings dashboard with total<br>- Per-booking breakdown<br>- Pending vs paid out<br>- Filter by date range |
| 5.7 | As a renter, I want to see my upcoming bookings so I don't forget | - List of upcoming in profile<br>- Date, time, court name, address<br>- Status: confirmed, pending, cancelled<br>- Countdown to booking |
| 5.8 | As a renter, I want to access booking details so I have all info in one place | - Full details page per booking<br>- Access instructions (when available)<br>- Host contact button<br>- Cancel button<br>- Add to calendar again |
| 5.9 | As a renter, I want to cancel a booking if my plans change | - Cancel button in booking details<br>- Cancellation policy shown<br>- Confirmation step<br>- Refund processed automatically |
| 5.10 | As a renter, I want to see my past bookings so I remember where I've played | - List of past bookings<br>- Rebook button (same court, new time)<br>- Leave review button<br>- Filter by date |
| 5.11 | As a renter, I want to view my saved courts so I can book them later | - Grid/list of saved courts<br>- Remove from saved option<br>- See if price changed<br>- Book now CTA |

---

### 2.6 Epic 6: Check-in/out

| ID | User Story | Acceptance Criteria |
|----|------------|---------------------|
| 6.1 | As a host, I want to provide access instructions so renters can get into the facility | - Text field for instructions (500 chars)<br>- Can set default per court<br>- Can override per booking<br>- Supports door codes, key pickup, etc. |
| 6.2 | As a renter, I want to receive access instructions before my booking so I can get in | - Instructions appear in booking details 12h before<br>- Email with instructions sent at same time<br>- SMS option? (v2)<br>- Emergency contact number provided |
| 6.3 | As a renter, I want to confirm check-in so the host knows we arrived | - "I'm here" button in app<br>- Button activates 15min before start<br>- Notification to host<br>- Timestamp recorded |
| 6.4 | As a host, I want to confirm check-out so I know the court is free and can release payment | - "Booking complete" button<br>- Available after end time<br>- Triggers payment release<br>- Review prompts for both |
| 6.5 | As a renter, I want to report an issue if something is wrong with the court | - Report button in active booking<br>- Issue categories: not as described, maintenance, access problem<br>- Photo attachment option<br>- Escalates to support |
| 6.6 | As a host, I want to report a no-show so I still get paid | - "Renter didn't show" button<br>- Requires waiting 30min past start time<br>- Triggers payment release to host<br>- Renter penalized? (v2) |

---

### 2.7 Epic 7: Payment

| ID | User Story | Acceptance Criteria |
|----|------------|---------------------|
| 7.1 | As a renter, I want to pay securely so my money is safe | - Stripe payment element integrated<br>- Card only (MVP)<br>- PCI compliance handled by Stripe<br>- Payment confirmation screen |
| 7.2 | As a renter, I want to save a payment method so future bookings are faster | - "Save card for future" checkbox at checkout<br>- CVV still required each time (MVP)<br>- View saved cards in profile<br>- Remove card option |
| 7.3 | As a renter, I want to see my payment history so I track spending | - Transaction list in profile<br>- Amount, date, court name<br>- Status: completed, refunded, pending<br>- Download option? (v2) |
| 7.4 | As a host, I want to receive payouts so I get paid for my court | - Bank account setup via Stripe<br>- Payouts sent 24h after check-out<br>- Payout history visible<br>- Minimum payout amount? (MVP = no minimum) |
| 7.5 | As a host, I want to see my transaction history so I track earnings | - Earnings dashboard<br>- Per-booking breakdown<br>- Platform fees shown<br>- Pending vs paid out |
| 7.6 | As a host, I want to understand fees so I know my net earnings | - Clear fee display at listing creation<br>- Fee breakdown per booking<br>- Total after fees shown |
| 7.7 | As a user, I want refunds processed if I cancel or something goes wrong | - Refund initiated automatically on cancellation<br>- Full refund if cancelled >24h before<br>- Partial refund logic (v2)<br>- Support can manually refund |

---

### 2.8 Epic 8: Reviews

| ID | User Story | Acceptance Criteria |
|----|------------|---------------------|
| 8.1 | As a renter, I want to review the court so other players know about the experience | - Review prompt appears after check-out<br>- 1-5 stars rating<br>- Optional text review (max 300 chars)<br>- 14-day window to review<br>- Can edit review within 24h |
| 8.2 | As a host, I want to review the renter so other hosts know who to expect | - Same flow as renter<br>- Reviews hidden until both submitted<br>- Can't see other's review until done<br>- Prevents retaliation |
| 8.3 | As a user, I want to see reviews so I can make informed decisions | - Reviews displayed on court pages<br>- Reviews displayed on user profiles<br>- Sorted by recent<br>- Average rating shown as stars<br>- Total review count |
| 8.4 | As a user, I want to report an inappropriate review so the community stays healthy | - Report button on each review<br>- Report reasons: offensive, fake, irrelevant<br>- Admin review queue<br>- Removal option for admins |
| 8.5 | As a host, I want to respond to reviews so I can address feedback | - Reply field below each review<br>- One reply per review<br>- Publicly visible<br>- Can't edit after 7 days |
| 8.6 | As a user, I want my rating to improve with good reviews so I build trust | - Average rating displayed on profile<br>- Separate ratings as renter vs host<br>- Verified badge for 5+ reviews<br>- Trust score algorithm (v2) |

---

### 2.9 Epic 9: Verification

| ID | User Story | Acceptance Criteria |
|----|------------|---------------------|
| 9.1 | As a user, I want to verify my email so I have a more complete profile | - Email verification on signup<br>- Resend verification link option<br>- Verified badge appears on profile<br>- Unverified users can still book (MVP) |
| 9.2 | As a user, I want to verify my phone so hosts/renters can reach me | - Phone number field in profile<br>- SMS verification code<br>- Code valid for 10 minutes<br>- Verified badge updates |
| 9.3 | As a host, I want to see verified renters so I feel safer accepting bookings | - Verification badge on renter profiles<br>- Badge visible in booking requests<br>- Filter by verification level (v2) |
| 9.4 | As a renter, I want to see verified hosts so I trust the court listing | - Same badge on host profiles<br>- Badge visible on listing page<br>- Encourages hosts to verify |
| 9.5 | As a host, I want to verify my identity with ID so I can build more trust | - ID upload option (v2)<br>- Selfie match (v2)<br>- "ID verified" badge<br>- Higher trust score |
| 9.6 | As a platform, I want to flag unverified users so trust is maintained | - Visual indicator for unverified (gray badge)<br>- Tooltip explaining verification benefits<br>- Prompt to verify in profile |
```

# 3. Business Rules

# 4. Edge Cases

# 6. Data Requirements