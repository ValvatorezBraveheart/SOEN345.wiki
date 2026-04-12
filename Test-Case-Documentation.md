All tests run automatically on every pull request via GitHub Actions CI.

**CI Execution Links:**
- [Tests run](https://github.com/ValvatorezBraveheart/SOEN345/actions/runs/23987862750/job/69962675480?pr=56)

> 81 = 33 integration tests + 48 unit test cases (parameterized tests each count individually in the JUnit XML report)
<img width="1780" height="492" alt="Screenshot 2026-04-05 at 00 39 14" src="https://github.com/user-attachments/assets/9b6aee14-8bd8-4b8d-af01-281e48d8c54c" />
<img width="1792" height="427" alt="Screenshot 2026-04-05 at 00 39 03" src="https://github.com/user-attachments/assets/30cb097d-ff3d-42b5-b039-eefc9af98d6f" />



---

## Test Types

| Type | Location | Framework | Runs On |
|---|---|---|---|
| Unit | test | JUnit 4 + Mockito | JVM |
| Integration | androidTest | JUnit 4 + AndroidJUnit4 | Android Emulator + Firestore Emulator |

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

## Results Summary

| Suite | Tests | Passed | Failed |
|---|---|---|---|
| Unit Tests | 48 | 48 | 0 |
| Integration Tests | 33 | 33 | 0 |
| **Total** | **87** | **87** | **0** |