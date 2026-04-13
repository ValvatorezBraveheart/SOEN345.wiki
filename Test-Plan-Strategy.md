## Integration Testing Plan

In this project, integration tests live in androidTest and run on an Android emulator using `AndroidJUnit4`. A shared `FirestoreInitializer` helper provides a connection to the local Firestore emulator so tests never touch production data.

---

### Setup Required

- Firebase Firestore Emulator running locally
- `FirestoreInitializer` helper class to point tests at the emulator
- Each test class cleans up its own data in `@Before` / `@After` hooks to keep tests independent

---

### Services to Test & What to Verify

#### 1. `UserLogInService` — User Login
| Test Case | Description |
|---|---|
| Login with valid credentials | User exists in Firestore → callback returns the correct `User` object |
| Login with wrong password | No matching document → callback returns `AuthenticationException` |
| Login with non-existent username | No matching document → callback returns `AuthenticationException` |

---

#### 2. `UserRegisterService` — User Registration
| Test Case | Description |
|---|---|
| Register a new valid user | User document is written to `users` collection successfully |
| Register with duplicate username | Service detects conflict → callback returns failure |
| Register with missing required fields | Validation fails before hitting Firestore → callback returns `IllegalArgumentException` |

---

#### 3. `AdminAddEventService` — Admin Creates an Event
| Test Case | Description |
|---|---|
| Admin adds a valid event | Event document appears in `events` collection |
| Non-admin user tries to add an event | Service checks role in Firestore → callback returns `SecurityException` |
| Admin adds event with missing fields | Validation fails → callback returns `IllegalArgumentException` |

---

#### 4. `UserSearchEventService` — Search / Filter Events
| Test Case | Description |
|---|---|
| Search with no filters | Returns all events from Firestore |
| Search by category | Returns only events matching that category |
| Search by location | Returns only events at that location |
| Search by date | Returns only events on that date |
| Search with no matching results | Returns an empty list (not an error) |

---

#### 5. `UserEventReserveService` — Reserve an Event
| Test Case | Description |
|---|---|
| Valid user reserves an existing event | Reservation document written to `reservations` collection |
| User tries to reserve the same event twice | Service detects duplicate → callback returns `IllegalStateException` |
| Reserve with a non-existent eventId | Service checks Firestore → callback returns `IllegalArgumentException` |
| Reserve with a non-existent userId | Service checks Firestore → callback returns `IllegalArgumentException` |

---

#### 6. `UserEventCancelService` — Cancel a Reservation
| Test Case | Description |
|---|---|
| Cancel an existing reservation | Reservation document is deleted from `reservations` collection |
| Cancel with a non-existent reservationId | Firestore delete on missing doc → callback still succeeds (Firestore delete is idempotent) |
| Cancel with null/empty reservationId | Input validation fails → callback returns `IllegalArgumentException` |

---

#### 7. `AdminEditEventService` — Admin Edits an Event
| Test Case | Description |
|---|---|
| Edit an existing event with valid data | Event document in `events` is overwritten with new values |
| Edit with missing required fields | Validation fails → callback returns `IllegalArgumentException` |

---

#### 8. `AdminCancelEventService` — Admin Deletes an Event
| Test Case | Description |
|---|---|
| Delete an existing event | Event document is removed from `events` collection |
| Delete with null/empty eventId | Input validation fails → callback returns `IllegalArgumentException` |

---

### What Is Out of Scope

- **`NotificationService`** — sends real SMS (Twilio) and email, which involves external paid APIs. This is not suitable for automated integration testing and is covered at the unit level only.
- **UI / Activity flows** — testing Activities (login screen, dashboard, etc.) goes beyond integration testing scope and would fall under end-to-end (Espresso) testing, which is a separate effort.



---


## E2E Testing Plan

### Objective
The objective of end-to-end testing is to validate that the application works correctly from the user’s perspective by testing complete workflows across multiple screens and integrated components.

### Scope
The E2E tests cover the following major application flows:

- User login
- User signup
- Dashboard browsing
- Category-based event filtering
- Event search by date and location
- Event reservation
- Ticket viewing
- Reservation cancellation
- Admin event creation
- Admin event update
- Admin event cancellation


## Detailed Strategy for E2E Test Cases

### E2E-01: Login with valid customer account

**Preconditions**
- The app is installed and launches correctly
- The customer account exists

**Steps**
1. Launch the application
2. Tap the login button on the main screen
3. Enter username `sara`
4. Enter password `123456`
5. Tap the login button

**Expected Result**
- The dashboard opens
- The text `Find your next event.` is visible

**Actual Result**
- The dashboard opened successfully and displayed `Find your next event.`

**Status**
- Passed

---

### E2E-02: Signup new customer and login

**Preconditions**
- The app is installed and launches correctly
- The username and email used for signup do not already exist

**Steps**
1. Launch the application
2. Tap the signup button
3. Fill in full name, email, phone, username, and password
4. Select role `Customer`
5. Tap signup
6. Log in using the newly created credentials
7. Navigate to profile
8. Tap delete account

**Expected Result**
- Signup succeeds
- User is redirected to login
- Login succeeds
- Dashboard opens
- Profile page opens
- Delete account flow can be accessed

**Actual Result**
- Signup and login completed successfully, and delete account flow entry was accessible

**Status**
- Passed

---

### E2E-03: Filter events by category

**Preconditions**
- The customer account exists
- Events exist in multiple categories

**Steps**
1. Launch the application
2. Log in as `sara`
3. Tap `Concerts`
4. Verify events list appears
5. Open an event and go back
6. Tap `Sports`
7. Verify events list appears
8. Open an event and go back
9. Tap `Theaters`
10. Tap `All`

**Expected Result**
- Category filters open filtered event lists correctly
- User can navigate into event details and return

**Actual Result**
- Category navigation and filtered event display worked as expected

**Status**
- Passed

---

### E2E-04: Search events by date

**Preconditions**
- The customer account exists
- Searchable event data exists

**Steps**
1. Launch the application
2. Log in as `sara`
3. Open the search screen
4. Select a date from the previous month
5. Tap search
6. Open an event from the results
7. Tap back and return home

**Expected Result**
- Search results are displayed
- Event details open successfully
- User can navigate back to home

**Actual Result**
- Date-based search worked and navigation succeeded

**Status**
- Passed

---

### E2E-05: Search events by location

**Preconditions**
- The customer account exists
- Search feature is available

**Steps**
1. Launch the application
2. Log in as `sara`
3. Open the search screen
4. Enter a location value
5. Tap search
6. Open an event from the results
7. Tap back and return home

**Expected Result**
- Results list is shown
- Event details page opens
- Navigation back to home works

**Actual Result**
- Location search and result navigation worked as expected

**Status**
- Passed

---

### E2E-06: Reserve an event

**Preconditions**
- The customer account exists
- At least one reservable event exists

**Steps**
1. Launch the application
2. Log in as `sara`
3. Tap `See All`
4. Open an event
5. Tap `Reserve`
6. Select ticket type `VIP`
7. Confirm the reservation

**Expected Result**
- Reservation is completed successfully
- User is redirected to `Registered Events`

**Actual Result**
- Reservation completed successfully and Registered Events opened

**Status**
- Passed

---

### E2E-07: View reserved ticket

**Preconditions**
- The customer account has at least one reserved event

**Steps**
1. Launch the application
2. Log in as `sara`
3. Open `Tickets`
4. Select a reserved event

**Expected Result**
- The `My Ticket` page is displayed

**Actual Result**
- My Ticket page opened successfully

**Status**
- Passed

---


### E2E-08: Cancel reservation

**Preconditions**
- The customer account has at least one active reservation

**Steps**
1. Launch the application
2. Log in as `sara`
3. Open `Tickets`
4. Select a registered event
5. Tap `Cancel Reservation`
6. Choose cancellation reason `Other`
7. Confirm cancellation

**Expected Result**
- Reservation is cancelled successfully
- User is returned to `Registered Events`

**Actual Result**
- Reservation cancellation completed successfully

**Status**
- Passed

---

### E2E-09: Admin creates event

**Preconditions**
- The admin account exists
- Admin has permission to manage events

**Steps**
1. Launch the application
2. Log in as `bhumi`
3. Open `Manage Events`
4. Tap `Add Event`
5. Fill in event title, organizer, category, date, start time, end time, location, and description
6. Tap `Publish Event`

**Expected Result**
- Event is created successfully
- User is returned to `Manage Events`

**Actual Result**
- Event was published successfully and Manage Events opened

**Status**
- Passed

---

### E2E-10: Admin updates an event

**Preconditions**
- The admin account exists
- At least one editable event exists

**Steps**
1. Launch the application
2. Log in as `bhumi`
3. Open `Manage Events`
4. Select an existing event
5. Modify title, organizer, and location
6. Tap `Update Event`

**Expected Result**
- Event changes are saved
- User is returned to `Manage Events`

**Actual Result**
- Event update completed successfully

**Status**
- Passed

---


### E2E-11: Admin cancels an event

**Preconditions**
- The admin account exists
- At least one event exists in Manage Events

**Steps**
1. Launch the application
2. Log in as `bhumi`
3. Open `Manage Events`
4. Select an event
5. Tap `Cancel Event`

**Expected Result**
- Event is cancelled
- User is returned to `Manage Events`

**Actual Result**
- Event cancellation completed successfully

**Status**
- Passed