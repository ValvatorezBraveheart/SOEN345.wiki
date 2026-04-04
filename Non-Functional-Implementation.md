
## Non-Functional Requirements Implementation

---

## NFR-1 — Concurrency Support

**Requirement:** The system shall support multiple concurrent users without performance degradation.

**Implementation:**

Concurrency is handled at two levels:

**Firestore (callback-based async):** All Firestore reads and writes use Android's asynchronous listener model (`addOnSuccessListener` / `addOnFailureListener`). These callbacks execute only after I/O completes and never block the Android main thread, meaning multiple users' requests are handled in parallel without interference. No shared mutable state exists between requests — each service method is stateless and scoped to its own callback chain.

**Notification delivery (explicit background threads):** Twilio SMS and JavaMail SMTP are synchronous library calls that cannot run on the main thread. `NotificationService` wraps both in `new Thread(() -> { ... }).start()`:

```java
public void sendSmsMessage(String targetPhone, String messageText, NotificationCallback callback) {
    new Thread(() -> {
        try {
            smsSender.send(targetPhone, sourcePhoneNumber, messageText);
            callback.onSuccess();
        } catch (Exception e) {
            callback.onFailure(e);
        }
    }).start();
}
```

The same pattern applies to `sendEmail()`. This ensures notification delivery never blocks or slows down the UI for any user, regardless of how many are active simultaneously.

**Duplicate reservation guard:** `UserEventReserveService` checks for an existing reservation via a Firestore query before writing, preventing data race conditions where two requests for the same user/event could both succeed:

```java
isAlreadyRegistered(userId, eventId, (isRegistered, error) -> {
    if (isRegistered) {
        callback.onFailure(new IllegalStateException("User is already registered for this event"));
        return;
    }
    // proceed to write
});
```

---

## NFR-2 — High Availability

**Requirement:** The system must be cloud-based (use of Firebase) to ensure 24/7 access and data redundancy.

**Implementation:**

The application uses **Firebase Cloud Firestore** as its sole data store — a fully managed, globally distributed NoSQL database backed by Google's infrastructure. This provides:

- **No server management:** There is no application server to go down. All infrastructure is managed by Google with a 99.95% uptime SLA.
- **Data redundancy:** Firestore replicates data across multiple data centres automatically, so no single hardware failure can result in data loss.
- **Offline resilience:** The Firestore Android SDK includes a built-in local disk cache. If a user loses connectivity, reads still succeed from the cache and writes are queued and replayed automatically when the connection is restored — the app remains functional without any extra implementation effort.

The Firebase BOM in build.gradle.kts keeps all Firebase library versions pinned to a tested-compatible set (version `34.10.0`), ensuring stability:

```kotlin
implementation(platform(libs.firebase.bom))
implementation(libs.firebase.firestore)
```

---

## NFR-3 — Usability

**Requirement:** The UI must be simple, intuitive, and user-friendly.

**Implementation:**

- **Role-aware navigation:** A persistent bottom navigation bar (Home, Tickets, Profile, Manage Events) appears across all main screens. The "Manage Events" item is conditionally hidden for customer accounts so they are never presented with controls irrelevant to them:

```java
if ("customer".equals(UserSession.getInstance().getUser().role)) {
    navManageEventsContainer.setVisibility(View.GONE);
}
```

- **Immediate feedback:** Every asynchronous operation results in a `Toast` message on the main thread, so users are always informed of success or failure without blocking further interaction (e.g., "Login Successful", "Please fill in all fields").

- **Category filtering:** `DashboardActivity` exposes single-tap chip filters (All, Concerts, Sports, Theaters) that invoke `UserSearchEventService.getEvents()` with the appropriate category — no separate search screen needed for common browsing patterns.

- **Efficient data passing:** `Event` and `Reservation` implement `Parcelable`, so data already loaded on one screen is passed directly to the next via `Intent.putExtra()` — no redundant Firestore re-fetches that would introduce loading delays between screens.

- **Input guards with clear messaging:** Before any network call is made, services validate inputs locally and surface plain-language errors (e.g., `"Please fill in all reservation details"`, `"Invalid username or password"`), so users understand exactly what to correct.