All tests run automatically on every pull request via GitHub Actions CI.

**CI Execution Links:**
- [Tests run](https://github.com/ValvatorezBraveheart/SOEN345/actions/runs/24311547065)

87 = 33 integration tests + 54 unit test cases (parameterized tests each count individually in the JUnit XML report)
<img width="709" height="192" alt="image" src="https://github.com/user-attachments/assets/c70518ce-16b8-4a08-ae6a-40a7ea31e36a" />
<img width="831" height="189" alt="image" src="https://github.com/user-attachments/assets/56c1f0ef-3711-4c50-97d9-dae4ddaf8b95" />



---

## Test Types

| Type | Location | Framework | Runs On |
|---|---|---|---|
| Unit | test | JUnit 5 + Mockito | JVM |
| Integration | androidTest | JUnit 4 + AndroidJUnit4 | Android Emulator + Firestore Emulator |
| End-to-End Tests | maestro/flows | Maestro | Android Emulator + Maestro Studio |


---

## Unit Tests

| Service | Test Cases |
|---|---|
| `UserLogInService` | Login success; wrong username; wrong password; Firestore error |
| `UserRegisterService` | All required fields null/empty (×10 parameterized); missing email+phone (×4); success; duplicate username/email/phone |
| `UserSearchEventService` | No filters; category only; location only; date only; all filters combined; success callback; failure callback |
| `UserEventReserveService` | Null/empty userId or eventId (×4); already registered; event not found; user not found; success |
| `UserEventCancelService` | Null reservationId; empty reservationId; success; Firestore error |
| `AdminAddEventService` | Event fields null/empty (×12 parameterized); admin not found; user not admin; Firestore error; success |
| `AdminEditEventService` | Event fields null/empty (×12 parameterized); success; Firestore error |
| `AdminCancelEventService` | Null eventId; empty eventId; success; Firestore error |
| `NotificationService` | SMS success; SMS failure; null phone; empty message |
| `UserDeleteAccountService`| Delete account successfull; empty/null userId; Firestore error; No account found with given userId|

---

## Integration Tests

Integration tests seed real data into the Firestore emulator before each test and verify the actual Firestore state after each operation.

| Service | Test Cases |
|---|---|
| `UserLogInService` | Login with correct credentials → correct User returned; wrong username → AuthenticationException; wrong password → AuthenticationException |
| `UserRegisterService` | Valid user → document written and all fields verified in Firestore; missing fields → rejected; duplicate username/email/phone → rejected |
| `AdminAddEventService` | Admin adds valid event → document verified in Firestore; non-existent adminId → SecurityException; customer role → SecurityException; invalid event → IllegalArgumentException |
| `UserSearchEventService` | No filters returns all 3 seeded events; category filter returns 2; location filter returns 2; date filter returns 2 |
| `UserEventReserveService` | Valid reservation → document written and verified; duplicate → IllegalStateException; non-existent event → IllegalArgumentException; non-existent user → IllegalArgumentException; null userId/eventId → IllegalArgumentException |
| `UserEventCancelService` | Valid cancel → document deleted and verified gone; null/empty reservationId → IllegalArgumentException |
| `AdminEditEventService` | Valid edit → Firestore document verified with updated field values; null name/null event → IllegalArgumentException |
| `AdminCancelEventService` | Valid cancel → event document deleted and verified gone; null/empty eventId → IllegalArgumentException |

---

## E2E Tests

| Feature / Flow | Test Cases |
|---|---|
| `Authentication E2E` | Login success and dashboard opens |
| `User Registration E2E` | Signup as customer; login with newly created account; navigate to profile; open delete account flow |
| `Dashboard Category Filter E2E` | View concerts filter; view sports filter; view theaters filter; return to all events |
| `Event Search E2E` | Search by date; search by location; open event from search results; return back to home |
| `Event Reservation E2E` | Browse all events; open event details; reserve event with VIP ticket; redirect to Registered Events |
| `Ticket Viewing E2E` | Open Tickets page; select reserved event; view My Ticket screen |
| `Reservation Cancellation E2E` | Open registered event; cancel reservation; choose cancellation reason; confirm cancellation |
| `Admin Create Event E2E` | Login as admin; open Manage Events; create new event with title, organizer, category, date, time, location, and description; publish event |
| `Admin Edit Event E2E` | Login as admin; open Manage Events; select existing event; edit title, organizer, and location; update event |
| `Admin Cancel Event E2E` | Login as admin; open Manage Events; select existing event; cancel event; return to Manage Events |

---

## Results Summary

| Suite | Tests | Passed | Failed |
|---|---|---|---|
| Unit Tests | 48 | 48 | 0 |
| Integration Tests | 33 | 33 | 0 |
| End-to-End Tests | 11 | 11 | 0 |
| **Total** | **98** | **87** | **0** |