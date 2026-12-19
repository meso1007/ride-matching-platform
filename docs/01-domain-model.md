# Domain Model (01-domain-model)

Status: Agreed (2026-12-19; incorporates the review of surrounding requirements and the CRUD matrix). See `00-requirements.md` for the requirements. The working source for the CRUD matrix is the Google Sheets spreadsheet "Ride-Matching Platform Design".

Criterion: anything that has its own lifecycle and needs to be retained as history is modeled as an independent entity; anything that is merely a value is modeled as an attribute.

## Entities

### Account
- Login identity, email verification status, and account status (active / suspended / withdrawn)
- Holds rider information by default; driver registration is added to the same account

### Rider
- Rider information linked to an account, and an aggregate rating
- Unpaid balance (a rider with an unpaid balance cannot request new rides)

### Driver
- Driver information linked to an account, rating (aggregate value), and payout bank account
- Screening status (pending / approved / rejected) and availability status (see the state transitions below)
- Reference to the vehicle currently in use
- Current location is treated as an attribute (its history is streamed separately as events)

### Vehicle
- Make/model, license plate number, vehicle class, and screening status (pending / approved / rejected)
- A driver can register multiple vehicles and selects one vehicle to use before going online

### Trip
- A single ride: the rider, the confirmed driver and vehicle, the pickup location, and the destination
- Upfront fixed fare (determined at request time and recorded on the trip)
- Status (see the state transitions below) and the timestamp of each transition
- Cancellation reason (rider-initiated / driver-initiated / no-show / no driver found)
- Number of rematches and cumulative time spent in the searching state

### Dispatch Offer
- An assignment offer from the system to a driver, linked to a trip and a driver
- Status: offered / accepted / declined / timed out (7 seconds) / withdrawn
- The history of driver changes is retained here

### Payment
- Fare or cancellation fee, linked to a trip
- Status: processing / succeeded / failed
- Doubles as the idempotency record: a unique constraint is placed on the unique ID for the ride, and a "processing" record is inserted before execution to prevent double charging (see Scene 4 in `00-requirements.md` for details)

### Rating
- Bidirectional star rating: at most one per direction per trip, and not editable
- Neither party's rating is revealed until both have rated or the deadline has passed; aggregate values are stored on the rider and driver

### Payment Method
- Linked to an account. The card details themselves are held by the payment provider; we store only a token and display information

### Report Case
- Linked to a trip and the reporting account. Status: open / under review / resolved
- Records the outcome, such as a warning, account suspension, or refund. The decision itself is mocked

### Payout
- Record of a periodic aggregated payment to a driver. The actual bank transfer is mocked

### Treated as attributes or derived values
- Location: the driver's current value
- Fare estimate: a value recorded on the trip as the fixed amount
- Driver's total earnings: a derived value aggregated from payments

## State Transitions

### Trip

```
REQUESTED (searching for a driver)
  → MATCHED (driver confirmed, en route to pickup)
  → DRIVER_ARRIVED (arrived, waiting for the rider)
  → IN_PROGRESS (trip in progress)
  → COMPLETED (completed)
```

- A trip can transition to CANCELLED from any state; the reason is stored separately
- COMPLETED means the trip itself is complete; whether payment succeeded is tracked separately in the payment status (a trip counts as completed even if payment fails)
- As an exception, exactly one "backward" transition is allowed: MATCHED → REQUESTED. When a driver cancels, the same trip returns to searching. The upfront fixed fare carries over, and the 3-minute cancellation-fee grace period restarts from the new match confirmation time
- Limits on re-searching (agreed 2026-12-19):
  - At most 3 rematches
  - Searching ends if the cumulative time in the searching state (REQUESTED) exceeds 5 minutes; time spent en route to pickup does not count toward searching time
  - If either limit is hit, the trip becomes CANCELLED (reason: no driver found) and the rider is notified; no cancellation fee is charged
- Invalid transitions (e.g., arrival after CANCELLED, cancellation after COMPLETED) are rejected. Conflicting operations are resolved by server arrival order

### Driver

```
OFFLINE
  → AVAILABLE (free)
  → ASSIGNED (on a trip: from accepting an offer until the trip completes or is cancelled)
  → AVAILABLE …
```

- A driver whose location updates stop for a certain period is treated as effectively offline and excluded from matching candidates

### Dispatch Offer

```
OFFERED
  → ACCEPTED / DECLINED / TIMED_OUT (no response within 7 seconds) / WITHDRAWN (e.g., rider cancels while searching)
```

- On decline or timeout, the system offers the trip to the next candidate without showing anything to the rider

### Payment

```
PROCESSING
  → SUCCEEDED / FAILED
```

- On failure, the payment is retried; if it still fails, it is charged at a later date
- A resubmission of an already-succeeded payment returns the same success result instead of an error

## Invariants

- A driver can be assigned to at most one trip at a time (no double dispatch)
- A rider can have at most one active trip at a time
- Fare payment for a single trip succeeds exactly once (exactly-once)
- Every state transition and its timestamp is recorded (serving as evidence for cancellation-fee and no-show decisions)
- An account that is online as a driver cannot request a ride as a rider
- Only an approved driver who has selected an approved vehicle can go online
- Payment records are created at completion, cancellation, or no-show; the system then executes and updates the existing record (separating creation from execution)

## ER Diagram (Conceptual)

```mermaid
erDiagram
    ACCOUNT ||--|| RIDER : "has by default"
    ACCOUNT ||--o| DRIVER : "adds driver registration"
    ACCOUNT ||--o{ PAYMENT_METHOD : "registers"
    DRIVER ||--o{ VEHICLE : "registers multiple"
    RIDER ||--o{ TRIP : "requests"
    DRIVER ||--o{ TRIP : "is assigned to"
    VEHICLE ||--o{ TRIP : "is used for"
    TRIP ||--o{ DISPATCH_OFFER : "generates"
    DRIVER ||--o{ DISPATCH_OFFER : "receives"
    TRIP ||--o{ PAYMENT : "has"
    PAYMENT_METHOD ||--o{ PAYMENT : "is used for"
    TRIP ||--o{ RATING : "is rated in both directions"
    ACCOUNT ||--o{ REPORT_CASE : "reports"
    TRIP ||--o{ REPORT_CASE : "is the subject of"
    DRIVER ||--o{ PAYOUT : "receives earnings via"
```

## CRUD Matrix (agreed 2026-12-19)

43 operations × 11 entities. A blank cell means the operation does nothing to that entity. Conditions for conditional operations are recorded in the notes column of the Google Sheets spreadsheet.

| Actor | Operation | Rider | Driver | Vehicle | Trip | Dispatch Offer | Payment | Rating | Account | Payment Method | Report Case | Payout |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| User | Register an account | C |  |  |  |  |  |  | C |  |  |  |
| User | Log in |  |  |  |  |  |  |  | R |  |  |  |
| User | Verify email address |  |  |  |  |  |  |  | RU |  |  |  |
| User | Reset password |  |  |  |  |  |  |  | RU |  |  |  |
| User | Edit profile |  |  |  |  |  |  |  | RU |  |  |  |
| User | Delete account | U | U | U | U |  |  |  | U | D |  |  |
| User | Report an issue |  |  |  | R |  |  |  | R |  | C |  |
| Rider | View fare estimate |  |  |  |  |  |  |  |  |  |  |  |
| Rider | Request a ride | R |  |  | C |  |  |  |  |  |  |  |
| Rider | View driver information and trip status |  | R | R | R |  |  |  |  |  |  |  |
| Rider | View driver location and ETA |  | R |  | R |  |  |  |  |  |  |  |
| Rider | Cancel a trip (rider) | R | RU |  | RU | U | C |  |  |  |  |  |
| Rider | Rate the driver |  | U |  | R |  |  | C |  |  |  |  |
| Rider | Register a payment method | R |  |  |  |  |  |  | R | C |  |  |
| Rider | Delete a payment method | R |  |  |  |  |  |  |  | D |  |  |
| Rider | View trip history and receipts | R | R | R | R |  | R |  | R |  |  |  |
| Driver | Go online / offline |  | RU | R |  |  |  |  | R |  |  |  |
| Driver | Send location updates |  | U |  |  |  |  |  |  |  |  |  |
| Driver | Accept a dispatch offer |  | RU |  | RU | RU |  |  |  |  |  |  |
| Driver | Decline a dispatch offer |  | R |  |  | U |  |  |  |  |  |  |
| Driver | Mark arrival at pickup |  | R |  | RU |  |  |  |  |  |  |  |
| Driver | Start the trip |  |  |  | RU |  |  |  |  |  |  |  |
| Driver | Complete the trip |  | U |  | RU |  | C |  |  |  |  |  |
| Driver | Cancel a trip (driver) | R | U |  | RU |  |  |  |  |  |  |  |
| Driver | End trip as rider no-show | U | U |  | RU |  | C |  |  |  |  |  |
| Driver | View earnings and totals |  | R |  | R |  | R |  |  |  |  |  |
| Driver | Apply for driver registration |  | C |  |  |  |  |  | R |  |  |  |
| Driver | Register a vehicle |  | R | C |  |  |  |  | R |  |  |  |
| Driver | Select the vehicle to use |  | RU | R |  |  |  |  |  |  |  |  |
| Driver | View trip history and statements |  | R |  | R |  | R |  | R |  |  | R |
| Driver | Rate the rider | U |  |  | R |  |  | C |  |  |  |  |
| Driver | Register payout bank account |  | U |  |  |  |  |  | R |  |  |  |
| System | Find nearby drivers and send an offer |  | R | R | R | C |  |  |  |  |  |  |
| System | Handle offer timeout |  |  |  | R | RU |  |  |  |  |  |  |
| System | Re-search after driver cancellation |  | R | R | RU | C |  |  |  |  |  |  |
| System | End and report when no driver is found |  |  |  | RU |  |  |  |  |  |  |  |
| System | Execute fare payment | U |  |  | R |  | RU |  |  | R |  |  |
| System | Retry payment | U |  |  | R |  | RU |  |  | R |  |  |
| System | Charge cancellation fee | U |  |  | R |  | RU |  |  | R |  |  |
| System | Apply driver screening result |  | RU |  |  |  |  |  | R |  |  |  |
| System | Apply vehicle screening result |  | R | RU |  |  |  |  |  |  |  |  |
| System | Pay driver earnings |  | R |  |  |  | R |  | R |  |  | C |
| Support | Review and handle a report case | U | U |  |  |  | C |  | U |  | RU |  |
