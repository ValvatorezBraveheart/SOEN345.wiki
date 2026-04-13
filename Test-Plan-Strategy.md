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


### Test Environment
- Platform: Android
- App ID: `com.example.soen345`
- E2E Framework: Maestro
- Backend: Firebase Firestore
- Test Device: Android emulator 

### Entry Criteria
E2E testing begins when:
- the app builds successfully
- the main screens are accessible
- Firebase is connected correctly
- test accounts and sample events exist in the database

### Exit Criteria
E2E testing is considered complete when:
- all critical user and admin flows have been executed
- all test cases have documented results
- no blocking defects remain in the tested flows