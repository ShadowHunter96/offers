# Reproduction of defects found by testing

The thesis (chapter 4.1) describes three defects that the automated tests revealed
during development. Each patch in this folder re-introduces one of them into the
current, fixed code, so anyone can see which tests catch it:

```bash
git apply defect-reproduction/defect-2-exceptions-not-mapped.patch
mvn test            # some tests fail - this is the point of the exercise
git apply -R defect-reproduction/defect-2-exceptions-not-mapped.patch
```

| Patch | Defect | Failed tests (of 99) | Caught by |
|---|---|---|---|
| `defect-1-repository-not-registered.patch` | Repositories are not registered as Spring Data JPA repositories, the application context cannot start | 33 (errors) | context test (1), HTTP integration tests (32) |
| `defect-2-exceptions-not-mapped.patch` | Application exceptions are not mapped to HTTP statuses, 404/409 become 500 | 9 | MockMvc tests (3), HTTP integration tests (6) |
| `defect-3-entity-validation.patch` | `@FutureOrPresent` on the entity blocks transitions of expired offers (500) | 1 | HTTP integration test `cancelsOfferWhoseValidityHasAlreadyExpired` |

Unit tests with mocked repositories pass in all three cases: none of these defects
can be detected without the Spring context, the web layer or the database.
Measured with commit-local `mvn test` (JUnit 5, Surefire reports).
