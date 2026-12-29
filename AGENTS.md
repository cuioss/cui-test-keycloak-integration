# cui-test-keycloak-integration

Test library with ready-made Keycloak integration-test infrastructure on Testcontainers: consumers add it as a test
dependency and extend `KeycloakITBase` to get a Keycloak container with TLS and an imported test realm, plus helpers for
OIDC token requests. Published as `de.cuioss.test:cui-test-keycloak-integration`; Java 25+, parent
`de.cuioss:cui-java-parent`. The package is `de.cuioss.test.keycloakit` (`keycloakit`, not `keycloak`).

## Build

The tests start Keycloak in Docker, so a Docker daemon must be running. CI builds on Java 25 and 27
(`.github/project.yml`).

- Build and test: `./mvnw clean verify`
- Build without tests: `./mvnw clean install -DskipTests`
- One test: `./mvnw test -Dtest=KeycloakITBaseTest#shouldStartKeycloak`
- Pre-commit: `./mvnw -Ppre-commit clean install` rewrites sources (licence headers and every configured OpenRewrite
  recipe, modernisation included, not only formatting): review the diff and commit it

## Code and tests

- The Testcontainers dependencies, `testcontainers-keycloak` included, stay in `compile` scope: the library ships a
  base class that consumers compile against.
- The realm file `oauth_integration_tests-realm.json` is in `src/main/resources`, not in the test resources, because it
  ships to consumers. `TestRealm` holds its names and credentials as constants; change both together.
- `KeycloakITBaseTest` shows the usage, including the RestAssured TLS setup with the provided keystore.

## Git workflow

`main` is protected: never push to it directly. Every change reaches it through a pull request and the merge queue,
which squashes.

1. Create a feature branch, commit and push it.
2. Open the pull request: `gh pr create --repo cuioss/cui-test-keycloak-integration --base main --title "<title>" --body "<body>"`
3. Wait for CI and the automated reviews: `gh pr checks --watch`
4. Handle every review comment (`gh api --paginate repos/cuioss/cui-test-keycloak-integration/pulls/<pr-number>/comments`):
   - clearly valid and fixable: fix it, commit, push, reply with what changed and resolve the thread
   - disagreed or out of scope: reply with the reason and resolve the thread
   - not certain: ask the user before acting

   Every comment gets a reply and its thread is resolved.
5. Do not merge or enable auto-merge unless the user explicitly says so; wait for their approval.
6. After the merge: `git checkout main && git pull`

## Releases

Merging a change of `release.current-version` in `.github/project.yml` to `main` publishes a release to Maven Central,
so change that value only as part of a release.
