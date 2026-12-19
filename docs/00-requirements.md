# Requirements Definition (00-requirements)

Status: Requirements definition complete (functional requirements for the happy path, edge cases in Scenes 1–4, scale estimation, non-functional requirements, and surrounding requirements such as accounts have all been agreed. Next: CRUD matrix, ER diagram / data design, and API design)

## Functional Requirements

### Rider

1. Can enter a destination and view the route and a fare estimate
2. Can request a ride
3. Can view the assigned driver's information (name, vehicle model, license plate, and rating)
4. Can view the driver's current location and estimated time of arrival on a map in real time
5. Can check the trip status (driver assigned / en route to pickup / arrived / in progress / completed)
6. Is charged automatically on arrival using a pre-registered payment method
7. Can rate the driver and report a problem if one occurs

### Driver

1. Can toggle between online and offline and signal availability ("I am free now") to the system
2. Continuously sends their location
3. Can accept or reject a ride request assigned by the system
   - The driver does not choose the rider. Assignment is performed by the system (if drivers could choose, they would pick only short trips, for example, and the rider experience would break down)
4. Can view navigation (the route) to the pickup point
5. Can advance the status with button actions such as arrived, trip started, and completed
6. Can view earnings for each trip and total earnings

### System (Matching)

1. Finds a free driver near the rider and assigns the ride
2. Assumption: there is a sufficient number of drivers in the area. A state in which rider demand overwhelms driver supply is avoided
   - How to handle a supply–demand imbalance (making riders wait, raising fares, etc.) is undecided
3. The fare is an upfront fixed fare: it is fixed at request time and does not vary with distance traveled, time, or route differences (so the fare does not balloon because of a driver's detour or traffic congestion, giving the rider peace of mind)

## Edge Cases

Assumption: the dispatch model is "system-assigned (Model A)." The rider chooses at most the vehicle class, and the system assigns the driver.

### Scene 1: Ride Request to Driver Assignment

- **The rider cancels** (before matching / after matching): the trip moves to a cancelled state. The other party is notified as a state change, not as an "error" (cancellation is not an abnormal termination but one of the normal transitions). An assigned driver immediately returns to free
- **The driver rejects**: this is not shown to the rider, and the trip is assigned to the next candidate driver
- **The driver does not respond**: the dispatch offer times out after 7 seconds and the trip is assigned to the next candidate driver. The rider's screen remains on "Searching"
- **There is no driver nearby**: the search radius has an upper bound (roughly 20 km, to be tuned. In practice, expanding gradually from a small radius is under consideration). If there is no candidate within range, or all candidates reject or time out, the rider is shown "Unavailable" and the request ends
- **Requests compete for the same driver at the same time**: only the first one succeeds, and the other is routed to a different driver. How to guarantee "first" is a design challenge (→ learning objective: "concurrency control and atomicity")
- **The driver's location is stale** (added during review): even if shown as free, a location from several minutes ago leads to incorrect matching. Location freshness (last updated time) is also included in the candidate criteria

### Scene 2: Pickup to Boarding

- **The rider cancels (while the driver is en route)**: a cancellation fee applies. The driver returns to free. The fee rule is as follows (agreed 2026-12-19):
  - Free within 3 minutes after matching is confirmed (grace period). The judgment uses the matching confirmation time recorded on the server as the starting point
  - After 3 minutes: "¥500 + reduction in straight-line distance to the pickup point × ¥200/km." The cap is the upfront fixed fare
  - Why distance rather than time: with a time-based approach, compensation grows even if the driver approaches slowly, but with a distance-based approach only the progress actually made is compensated, so drivers have an incentive to depart promptly and approach, making arrivals faster regardless of whether a cancellation occurs
  - Why reduction in straight-line distance rather than distance traveled: a detour does not increase the fee unless the driver actually gets closer, and it can be computed from just the two points at matching time and cancellation time, making it less susceptible to location accumulation and GPS error
  - The fee is waived if the reduction in straight-line distance is less than 100 m (no meaningful progress), or if arrival is substantially later than estimated
  - The amount is shown on the cancellation confirmation screen before the rider confirms
  - The 3-minute grace period, ¥500 base fee, ¥200/km rate, and 100 m progress threshold are configuration values that can be adjusted later
- **The driver cancels**: the rider is notified that "the driver cancelled," and the system searches for the next driver. This differs from a rejection in Scene 1 in that the rider's wait effectively resets
- **The rider is not at the pickup point (no-show)**: the driver can contact the rider by message or phone (phone numbers are relayed and kept private). Wait time is measured from the arrival time, and if the rider does not appear and cannot be reached after a certain period (roughly 5 minutes), the driver can end the trip as a no-show and the rider receives a penalty (a cancellation fee and a record on the account)
- **The driver does not come**: location data can detect that the driver is "not approaching the pickup point." The rider can cancel free of charge
- **Conflicting operations (arrival vs. cancellation, etc.)**: the order in which operations arrive at and are recorded by the server is the official order. The state transition processed first is finalized, and later operations are judged for acceptability against the current state (an "arrived" after cancellation is finalized is rejected / a cancellation after arrival is finalized is handled under the post-arrival rules)

### Scene 3: During the Trip

- **The rider wants to get out midway (rider-initiated early termination)**: because the fare is an upfront fixed fare, the full estimated amount is charged. The trip is treated as completed at that location
- **The destination was wrong**: the original trip is finalized at the full amount. Travel to the correct destination is registered as a new trip from that location
- **The driver takes a wrong turn / detour**: because the fare is an upfront fixed fare, the amount does not change (the rider does not lose out)
- **Location updates do not arrive (tunnels, etc.)**: because the fare does not depend on distance, there is no impact. The rider's screen keeps showing the last location. So that the trip record has no gaps, the driver's device buffers locations and sends them in bulk on reconnect
- **A destination change conflicts with completion**: this is decided by server arrival order. If completion is finalized first, the destination change is not accepted, and travel to that destination is treated as a new trip (the same shape as the wrong-destination case)

### Scene 4: Arrival to Payment

- **Payment fails**: retry, and if it still fails, debit later. The trip itself is treated as completed, and the platform advances the driver's earnings. While an unpaid balance remains, the rider cannot use a new ride
- **Double-tapping the "Complete" button / resending a payment request (preventing double charging)**: no matter how many times the same payment request arrives, the charge must happen only once (idempotency). The payment request carries a unique ID for that ride, and the payment record is kept in our own database. By first inserting a "processing" record before execution and putting a unique constraint on that ID, only the one request that successfully records it proceeds to payment, and duplicate requests arriving at the same time cannot proceed to payment (with a check-then-execute approach, both would slip through under concurrent execution)
- **Response to a duplicate request**: if the first attempt succeeded, a resend does not return an error but returns the same success result as "already paid." This allows an app that could not receive the result due to a connection drop to resend safely. If payment is still processing, the current state is returned
- **Fare disputes**: because the fare is an upfront fixed fare, disputes over the amount itself almost never arise. The remaining disputes concern judgments such as cancellation fees and no-show determinations, so state transitions and timestamps are kept as evidence

## Scale Estimation (Agreed 2026-12-19)

The assumption is Tokyo at peak time. Because matching only happens between nearby drivers, the unit of design is the scale of one city (the global figures for Uber and DiDi are partitioned by city).

- Online drivers: 10,000
- Location updates: every 3 seconds → roughly 3,300 writes per second. The heaviest flow in the system
- Ride requests: 30 per second at peak (reference: GO's 96.31 million completed rides per year is roughly 3 per second as a nationwide average, so accounting for peak concentration, this is a load comparable to the largest domestic operator)
- Trip history: at an average of 5 per second, roughly 430,000 per day and roughly 13 million per month. A volume at which history partitioning becomes meaningful
- Design implication: request processing itself is light; what is heavy is location-update writes and nearby-driver search (30 times per second). This is where nearby search with Redis GEO and making location updates and events asynchronous (Kafka) are justified

## Non-Functional Requirements (Agreed 2026-12-19)

The priority is: "never break money and assignment; location and history may lag somewhat."

### Latency (p99)

- From ride request acceptance to the dispatch offer to the first driver: within 1 second at p99 (separate from the 7-second wait for driver acceptance)
- Nearby-driver search: within 200 ms at p99 (executed 30 times per second, so if this is slow, everything backs up)
- Location update acceptance: within 100 ms at p99 (roughly 3,300 per second. The premise is to make acceptance alone fast and flow the downstream processing asynchronously)

### Availability

- Matching and payment: 99.9% (tolerating roughly 43 minutes of downtime per month)
- Even if location display or history lookup goes down, do not stop dispatch and payment (degraded operation is allowed)

### Consistency and Durability

- Strong consistency required: driver assignment (no double dispatch), trip state transitions, and payment (exactly-once payment)
- Eventual consistency is acceptable: driver location display, trip history, and earnings aggregation (a lag of a few seconds is tolerated)
- Trip and payment records are never lost. Some loss of location data is tolerated

## Account and Surrounding Requirements (Added in the 2026-12-19 Review)

While creating the CRUD matrix, we realized that requirements outside the dispatch flow were insufficient, so the following were added. For judgments and execution that depend on external services, the requirements describe the real flow, while the implementation substitutes a mock API.

### Accounts

- There is one account, used primarily as a rider. A user who wants to become a driver adds driver registration to the same account
- While online as a driver, a user cannot request a ride for themselves
- Registration, login, email verification, password reset, and profile editing are provided. Full-scale authentication hardening (OAuth 2.0 + PKCE, refresh token rotation, etc.) is handled in Phase 3
- On account deletion, personal information is deleted, and trip and payment records are retained in anonymized form

### Driver and Vehicle Registration and Screening

- Driver registration and vehicle registration require screening, and a person cannot work as a driver until approved. The screening judgment is substituted with a mock API for the external service
- Multiple vehicles can be registered. Each vehicle has its own screening state
- Before going online, the driver selects one vehicle to use. Switching vehicles while online or on a trip is not allowed
- The vehicle actually used is recorded on the trip, so that editing vehicle information later does not change how past trips are displayed

### Payment Methods

- Fare estimates can be viewed without logging in
- At the point of requesting a ride, login and registration of a payment method are required
- Payment execution is substituted with a mock API for the external payment service (our own records, such as idempotency, are built for real)

### History and Receipts

- Both riders and drivers can view their own trip history and receipts / statements
- The only amounts visible are one's own; the other party's payment amount and earnings amount are not shown
- Receipts are primarily screen display, and PDF issuance is deferred

### Ratings and Reports

- Ratings are bidirectional (rider → driver, driver → rider)
- A rating can be given only once per completed trip and cannot be edited. The rating deadline is a configuration value, with 7 days as a guideline
- The other party's rating is not shown until both parties have rated or the deadline has passed (preventing retaliatory ratings)
- A report is recorded as a support case, holding states of open → under review → resolved, and outcomes such as a warning, account suspension, or refund. The judgment is handled with a mock, and the implementation covers recording and state transitions

### Driver Earnings Payout

- The driver registers a bank account for payouts, and earnings are paid on a fixed cycle
- The actual bank transfer is handled with a mock

### Out of Scope and Undecided

- Out of scope: a fully built-out admin console, coupons, scheduled rides, multiple stops, and lost-and-found handling
- Undecided: how notifications are delivered (to be considered separately), and fare changes when supply and demand become imbalanced
