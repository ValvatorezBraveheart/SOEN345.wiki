## Version Control — GitHub

All source code is hosted on GitHub at `ValvatorezBraveheart/SOEN345`. The team followed a branch-based workflow where all features were developed on separate branches and merged into `main` through Pull Requests. CI must pass before a PR can be merged. API credentials are stored as GitHub Secrets and never committed to the repository.

---

## Continuous Integration — GitHub Actions

The CI pipeline (android.yml) runs automatically on every push to `main` and every pull request. It:

1. Sets up JDK 21 and injects secrets into local.properties
2. Runs unit tests with `./gradlew test` (no device needed)
3. Starts the Firebase Firestore Emulator as a background process
4. Boots an Android API 33 emulator and runs integration tests with `./gradlew connectedDebugAndroidTest`
5. Publishes a test report as a GitHub Check on the PR showing all results

---

## Testing Tools

| Tool | Purpose |
|---|---|
| JUnit 5 + Mockito | Unit tests — all service classes tested in isolation |
| AndroidJUnit4 | Integration tests running on the Android emulator |
| Firebase Firestore Emulator | Local Firestore for integration tests — no production data touched |
| `reactivecircus/android-emulator-runner` | Manages the Android emulator in CI |
| `mikepenz/action-junit-report` | Posts test results as a GitHub Check on each PR |

---

