
## Functional Requirements Implementation

This page documents the implementation of each functional requirement in the Firebase Ticket Reservation Application, mapping features to the source code that delivers them.

---

## FR1 — User Registration

**What it does:** A new user fills in their full name, username, password, email, phone number, and role, and the system creates a persistent account in Firestore.

**Implementation:**

Registration is handled by `UserRegisterService.registerUser()`. Before writing to Firestore, the service enforces two levels of validation:

1. **Field validation** (`validateInputs`): Rejects the registration if any required field (username, password, full name, role, userId) is missing, and ensures the user has provided at least one contact method (email or phone).

2. **Uniqueness validation** (`validateExistingAccount`): Fires three parallel Firestore queries using `Tasks.whenAllSuccess()` to check that the username, email, and phone number are not already taken by another account. If any conflict is found the service returns an `IllegalArgumentException` with a descriptive `"already taken"` message.

Only after both layers pass does the service write the `User` document to the `users` collection under `users/{userId}`.

The UI is delivered by `RegisterActivity`, which collects all fields and delegates entirely to the service.

**Key classes:** `UserRegisterService`, `RegisterActivity`, `User`

---

## FR2 — User Login

**What it does:** A registered user provides their username and password and receives access to the application, with their profile held in a session for the duration of use.

**Implementation:**

`UserLogInService.loginUser()` queries Firestore with a compound `whereEqualTo("username")` + `whereEqualTo("password")` filter on the `users` collection. If the query returns an empty result, an `AuthenticationException("Invalid username or password")` is returned through the callback. On success, the full `User` object is deserialized from the Firestore document and stored in the singleton `UserSession`, making the current user accessible application-wide without repeated database calls.

Role-based routing happens immediately after login: admin users are directed to `AdminManageEventsActivity`; customers are directed to `DashboardActivity`.

**Key classes:** `UserLogInService`, `LoginActivity`, `UserSession`, `AuthenticationException`

---

## FR3 — Event Browsing & Search / Filter

**What it does:** Users can browse all available events and narrow results by category, location, and/or date.

**Implementation:**

`UserSearchEventService.getEvents()` builds a dynamic Firestore `Query` object by conditionally chaining `whereEqualTo()` filters only for the parameters that are non-null and non-empty. This means any combination of zero to three filters is supported in a single Firestore call:

```
Query query = eventsRef;
if (category != null && !category.isEmpty()) query = query.whereEqualTo("category", category);
if (location != null && !location.isEmpty()) query = query.whereEqualTo("location", location);
if (date     != null && !date.isEmpty())     query = query.whereEqualTo("date", date);
```

Results are deserialized directly into a `List<Event>` via `snapshot.toObjects(Event.class)` and returned through the `EventSearchCallback`. With no filters applied, all events are returned.

The UI layer (`SearchActivity`, `AllEventsActivity`) renders results in a `RecyclerView` backed by `EventAdapter`.

**Key classes:** `UserSearchEventService`, `SearchActivity`, `AllEventsActivity`, `EventAdapter`, `Event`

---

## FR4 — Event Reservation

**What it does:** A logged-in customer selects an event, chooses a ticket type (General Admission, VIP, or Student), and confirms a reservation.

**Implementation:**

`UserEventReserveService.reserveEvent()` enforces a three-step validation chain before writing:

1. **Input guard:** Rejects null or empty `userId` / `eventId` immediately.
2. **Duplicate check:** Queries the `reservations` collection for an existing document matching both `userId` and `eventId`. If one exists, an `IllegalStateException("User is already registered for this event")` is returned — a user cannot hold two reservations for the same event.
3. **Existence check:** Verifies the event document exists in `events/{eventId}`, then verifies the user document exists in `users/{userId}`. Both checks are performed against live Firestore before any write occurs.

On success, a new `Reservation` object with a UUID-generated `reservationId` is written to `reservations/{reservationId}`.

After the reservation is confirmed, `ReserveEventActivity` triggers `NotificationService` to deliver a confirmation both by **SMS** (via Twilio) and by **email** (via JavaMail/Gmail SMTP), alerting the user on both channels simultaneously.

**Key classes:** `UserEventReserveService`, `ReserveEventActivity`, `NotificationService`, `Reservation`

---

## FR5 — Reservation Cancellation (User)

**What it does:** A customer can cancel one of their existing reservations.

**Implementation:**

`UserEventCancelService.cancelReservation()` validates that the provided `reservationId` is non-null and non-empty, then calls `reservationRef.document(reservationId).delete()` on the `reservations` collection. The result (success or failure) is surfaced through `CancelReservationCallback`.

The UI flow is `RegisteredEventsActivity` → `ReservedEventDetailsActivity` → `CancelReservationActivity`, where the reservation is passed between screens as a `Parcelable`.

**Key classes:** `UserEventCancelService`, `CancelReservationActivity`, `ReservedEventDetailsActivity`

---

## FR6 — Admin: Add Event

**What it does:** An admin user can create a new event that becomes immediately visible to all customers.

**Implementation:**

`AdminAddEventService.addEvent()` performs two sequential checks before writing:

1. **Field validation** (`validateEvent`): All nine event fields (eventId, name, date, startTime, endTime, location, category, description, adminId) must be present and non-empty.
2. **Role check:** The service reads `users/{adminId}` from Firestore and verifies the document exists and that its `role` field equals `"admin"`. A non-existent user returns `SecurityException("User not found")`; a non-admin user returns `SecurityException("User is not an admin")`.

Only after both checks pass does the service write the `Event` document to `events/{eventId}`.

**Key classes:** `AdminAddEventService`, `AdminAddEventActivity`, `Event`

---

## FR7 — Admin: Edit Event

**What it does:** An admin user can update any field of an existing event.

**Implementation:**

`AdminEditEventService.editEvent()` validates all nine fields of the updated `Event` object via `validateNewEventData()`. On success it calls `eventsRef.document(event.eventId).set(event)`, which fully overwrites the existing Firestore document with the new data (a deliberate full-replace strategy, so no stale fields are left behind).

**Key classes:** `AdminEditEventService`, `AdminEditEventActivity`

---

## FR8 — Admin: Cancel Event

**What it does:** An admin user can permanently remove an event from the system.

**Implementation:**

`AdminCancelEventService.cancelEvent()` validates that `eventId` is non-null and non-empty, then calls `eventsRef.document(eventId).delete()`. The result is returned through `CancelEventCallback`.

The admin event list is managed in `AdminManageEventsActivity`, which displays events filterable by status chips (All / Published / Cancelled).

**Key classes:** `AdminCancelEventService`, `AdminManageEventsActivity`

---

## FR9 — Notifications (SMS & Email)

**What it does:** On reservation confirmation, the system proactively notifies the user via SMS and email.

**Implementation:**

`NotificationService` provides two independent notification channels, both executed on background threads to avoid blocking the UI:

- **SMS via Twilio:** `sendSmsMessage()` uses the Twilio Java SDK (`Message.creator()`). Credentials (Account SID, Auth Token, source phone number) are injected at build time via `BuildConfig` fields sourced from local.properties, never committed to source control.
- **Email via Gmail SMTP:** `sendEmail()` uses the JavaMail API over SSL (port 465, `smtp.gmail.com`). Credentials are similarly injected via `BuildConfig`.

Both methods accept a `NotificationCallback` that surfaces success or failure back to the calling Activity. The `SmsSender` interface on the service enables the SMS channel to be substituted with a mock in unit tests without touching any real Twilio API.

**Key classes:** `NotificationService`, `ReserveEventActivity`

---

## FR10 — User Profile Management

**What it does:** A user can view and edit their own profile (name, email, phone).

**Implementation:**

`ProfileActivity` reads the current user from `UserSession.getInstance().getUser()` and displays their information. `EditProfileActivity` allows changes to be made and written back to `users/{userId}` in Firestore.

**Key classes:** `ProfileActivity`, `EditProfileActivity`, `UserSession`

---

## Summary Table

| FR | Feature | Service / Entry Point | Firestore Collection(s) |
|---|---|---|---|
| FR1 | User Registration | `UserRegisterService` | `users` |
| FR2 | User Login | `UserLogInService` | `users` |
| FR3 | Event Search & Filter | `UserSearchEventService` | `events` |
| FR4 | Event Reservation | `UserEventReserveService` | `reservations`, `events`, `users` |
| FR5 | Reservation Cancellation | `UserEventCancelService` | `reservations` |
| FR6 | Admin Add Event | `AdminAddEventService` | `events`, `users` |
| FR7 | Admin Edit Event | `AdminEditEventService` | `events` |
| FR8 | Admin Cancel Event | `AdminCancelEventService` | `events` |
| FR9 | Notifications | `NotificationService` | — (external: Twilio, Gmail) |
| FR10 | Profile Management | `ProfileActivity`, `EditProfileActivity` | `users` |