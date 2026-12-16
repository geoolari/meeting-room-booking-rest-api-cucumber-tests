# Meeting Room Booking API — Cucumber tests

Automated black-box tests for the supplied meeting room booking application. Gherkin describes observable business behavior; Java step definitions and API clients perform HTTP interactions and protocol-level assertions. The AUT's test data is reset before each scenario.

## Prerequisites

### Test project

- **JDK 25** (a JDK, not only a JRE). Download a build such as [Eclipse Temurin 25](https://adoptium.net/temurin/releases/?version=25). The project compiles with Java release 25.
- **Apache Maven 3.9 or later**. Download the binary distribution from the [official Maven download page](https://maven.apache.org/download.cgi) and follow the [installation guide](https://maven.apache.org/install.html). This project has no Maven wrapper, so the `mvn` command must be installed and available on `PATH`.
- **Internet access for the first Maven build**, so Maven can download the declared dependencies and plugins from configured repositories. No external service is needed by the tests at runtime beyond the AUT.

On Windows, set `JAVA_HOME` to the JDK 25 installation directory and add `%JAVA_HOME%\bin` and Maven's `bin` directory to `PATH` using Environment Variables. Open a new terminal after changing environment variables, then verify the tools:

```powershell
java -version
javac -version
mvn -version
```

Each command should report Java 25; `mvn -version` also shows the Java runtime Maven is using. If it reports another JDK, correct `JAVA_HOME`/`PATH` before testing.

### Application Under Test (AUT)

The AUT must be running and healthy before you run the tests. You need Docker Engine with Docker Compose v2 or later (or Docker Desktop using Linux containers) and port **8080** available. The tests do not require authentication, a database installation, or any other external service.

The AUT image archives and Compose files are supplied separately from this test project; they are not included in this repository. Keep the candidate package folders (`linux-amd64` and `linux-arm64`) available and follow these steps to start a fresh AUT:

1. From the candidate package root, check the Docker architecture:

   ```shell
   docker info --format '{{.Architecture}}'
   ```

2. Enter the matching folder:

   | Docker architecture | Folder |
   |---|---|
   | `amd64` or `x86_64` | `linux-amd64` |
   | `arm64` or `aarch64` | `linux-arm64` |

   For example, on an AMD64 host:

   ```shell
   cd linux-amd64
   ```

3. Load that folder's supplied image archive and start its Compose service:

   ```shell
   docker load -i meeting-room-booking-aut.tar
   docker compose up --build -d
   ```

   Load only the archive from the selected architecture folder. The Compose file in that folder selects the corresponding local image.

4. Wait for the service to become healthy and check it responds:

   ```shell
   docker compose ps
   docker compose logs --tail=100
   ```

   Open `http://localhost:8080/api/rooms` in a browser. The endpoint must return HTTP 200 and the three predefined rooms (Atlas, Orion, and Phoenix) before running tests. If it does not, review the Docker logs and confirm port 8080 is available.

This project README assumes the supplied AUT package is present as described above; it does not contain the image archive or Compose files. Refer to the shared application README for Docker installation and architecture-specific troubleshooting.

After testing, stop the AUT from the same architecture folder:

```shell
docker compose down
```

## Open the test project

Obtain or extract this test project, then open the project directory that contains `pom.xml` in your IDE. Do not open only the `src` directory.

In IntelliJ IDEA:

1. Select **File → Open** and choose the test project directory containing `pom.xml`.
2. If prompted, open it as a project and trust the project. Allow IntelliJ to load it as a Maven project.
3. Set the project SDK and Maven runner JDK to **JDK 25** under **File → Project Structure** and Maven settings.
4. Wait for Maven dependency import and indexing to finish. Use the Maven tool window or the terminal to run the project.

In another Maven-compatible IDE, import or open the directory as an **existing Maven project**, then select JDK 25 for the project and Maven runtime. The `pom.xml` supplies the dependencies and build configuration; do not add them manually.

The AUT package is separate from this test project. It is not required just to open or browse the code, but it must be available and running to execute the API scenarios.

## Maven configuration

No Maven plugin needs to be installed globally or configured separately in an IDE. Plugin versions and test dependencies are declared in this project's `pom.xml`; Maven resolves them automatically when building:

| Component | Configured version | Purpose |
|---|---:|---|
| Maven Compiler Plugin | 3.14.1 | Compiles tests with `maven.compiler.release=25` |
| Maven Surefire Plugin | 3.5.4 | Runs the JUnit Platform test suite during `mvn test` |
| Cucumber | 8.1.0 | Gherkin execution, Java step definitions, and PicoContainer scenario scope |
| REST Assured | 7.0.0 | HTTP requests and JSON response assertions |
| JUnit Jupiter API / JUnit Platform Suite API and Engine | 6.1.3 | Assertions and discovery/launch of the Cucumber suite |
| Jackson | 2.19.2 | JSON serialization support used by REST Assured |

If using an IDE, import the project as a Maven project, select JDK 25 as the project SDK, and select the same JDK for Maven's runner. Do not separately add these dependencies to the IDE; the `pom.xml` is the source of truth.

### Optional IntelliJ IDEA support

The IDE plugins are **not required** to compile or run the tests with Maven. For Gherkin syntax highlighting, step navigation, and Cucumber run configurations in IntelliJ IDEA, install and enable [Cucumber for Java](https://plugins.jetbrains.com/plugin/7212-cucumber-for-java) from **Settings → Plugins → Marketplace**, then restart the IDE if prompted. Enable the Gherkin plugin if IntelliJ prompts for it as a dependency. No plugin-specific project configuration is needed; reopen or reload the Maven project after installing.

The Maven command `mvn test` remains the supported way to run the full suite, regardless of which IDE plugins are installed.

## Project structure

The project separates business scenarios, HTTP transport, scenario state, assertions, and test discovery:

```text
.
|-- pom.xml
|-- README.md
|-- .github/
|   `-- copilot-instructions.md
`-- src/test/
    |-- java/com/meetingroom/booking/
    |   |-- client/
    |   |   |-- ApiRequestFactory.java
    |   |   |-- TestDataResetApiClient.java
    |   |   |-- AvailabilityApiClient.java
    |   |   |-- ReservationApiClient.java
    |   |   |-- ReservationPayloadFactory.java
    |   |   `-- RoomApiClient.java
    |   |-- config/
    |   |   `-- ApiBaseUrlProvider.java
    |   |-- common/
    |   |   |-- ApiResponseUtils.java
    |   |   `-- TestDataResetAssertions.java
    |   |-- runner/
    |   |   `-- RunCucumberTest.java
    |   |-- hooks/
    |   |   `-- TestDataResetBeforeScenarioHook.java
    |   |-- steps/
    |   |   |-- TestDataResetSteps.java
    |   |   |-- AvailabilitySteps.java
    |   |   |-- ReservationSteps.java
    |   |   `-- RoomSteps.java
    |   `-- context/
    |       `-- ScenarioContext.java
    `-- resources/features/
        |-- rooms.feature
        |-- reservations.feature
        |-- availability.feature
        `-- test-data-reset.feature
```

### File responsibilities

| File or directory | Responsibility |
|---|---|
| `pom.xml` | Defines Java 25, Maven plugins, Cucumber, REST Assured, JUnit, Jackson, and dependency versions. This is the source of truth for the build. |
| `README.md` | Describes prerequisites, setup, execution, report locations, project structure, assumptions, and known gaps. |
| `.github/copilot-instructions.md` | Contains repository-specific development rules for maintainers and coding agents. It does not participate in test execution. |
| `ApiBaseUrlProvider.java` | Resolves and normalizes the API base URL from the Maven property, environment variable, or default; `ApiRequestFactory` uses it when creating requests. |
| `ApiRequestFactory.java` | Creates a fresh REST Assured request specification for each API operation, with the resolved base URI and `Accept: application/json`; API clients add operation-specific paths, parameters, and JSON bodies. |
| `TestDataResetApiClient.java` | Calls the AUT test-data reset endpoint, restoring the three rooms, removing reservations, and resetting ID allocation. |
| `RoomApiClient.java` | Sends room list and room retrieval requests. |
| `ReservationApiClient.java` | Sends reservation create, list, retrieve, and cancel requests and coordinates simultaneous create requests for the conflict scenario. |
| `ReservationPayloadFactory.java` | Builds reservation payloads using centralized JSON field names, including explicit missing, null, and malformed-field variants used by reservation scenarios. |
| `AvailabilityApiClient.java` | Sends room availability requests. |
| `ScenarioContext.java` | Holds scenario-scoped state, including the latest API response, requested interval, and concurrent booking responses. PicoContainer creates an independent instance for each scenario. |
| `TestDataResetBeforeScenarioHook.java` | Test infrastructure hook that resets the AUT before each scenario through `TestDataResetApiClient` and validates the reset response. |
| `TestDataResetSteps.java` | Implements the explicit reset step used only by the dedicated assessment reset behavior feature. |
| `RoomSteps.java` | Maps room-catalog and room-retrieval Gherkin steps to API calls and room assertions. |
| `ReservationSteps.java` | Maps reservation creation, listing, retrieval, cancellation, and simultaneous-booking steps to API client operations; verifies reservation results. |
| `AvailabilitySteps.java` | Maps availability-query steps to API calls and validates the availability response. |
| `ApiResponseUtils.java` | Holds protocol-level response checks reusable across capabilities: error response shape, nonblank values, and UTC timestamp semantics. Domain assertions stay with their capability step definitions. |
| `TestDataResetAssertions.java` | Verifies the reset endpoint's documented success status and response value, shared by the scenario step and setup hook. |
| `RunCucumberTest.java` | Discovers Cucumber features and starts the suite through JUnit Platform. It configures the glue package and HTML/JSON report locations. |
| `rooms.feature` | Observable room discovery behavior: listing rooms, retrieving a room, missing rooms, and invalid room IDs. |
| `reservations.feature` | Reservation behavior: create, retrieve, list, cancel, IDs, repeated cancellation, overlap, adjacency, different rooms, concurrency, missing reservations, and reservation-request validation. |
| `availability.feature` | Availability behavior: active reservations, cancelled reservations, adjacent intervals, timezone instants, missing rooms, malformed IDs, missing/invalid timestamps, and representative interval validation. |
| `test-data-reset.feature` | Assessment support behavior: creates a booking, resets test data, and verifies reservations are cleared, the prior slot is available, and ID allocation restarts at 1. Kept separate from employee-facing room, reservation, and availability features. |

### Test execution flow

1. PicoContainer creates a new `ScenarioContext` for each Cucumber scenario.
2. `hooks/TestDataResetBeforeScenarioHook` calls `POST /api/test/reset` before the scenario as test setup; this infrastructure behavior is separate from the employee-facing feature scenarios.
3. Cucumber matches each business-focused Gherkin step to its capability-specific step definition.
4. The step definition calls the relevant API client. `ApiRequestFactory` supplies a new REST Assured request specification with the resolved base URI and `Accept: application/json`; the client adds operation-specific paths, parameters, and JSON bodies.
5. Responses are stored in `ScenarioContext`, shared by the step classes through PicoContainer.
6. Capability-specific step classes assert business outcomes and the required HTTP status/schema; reusable response checks use `ApiResponseUtils`.
7. The next scenario receives fresh state and performs reset again, so scenarios are independent.

HTTP transport and endpoint definitions belong in the matching capability-specific API client. Common REST Assured setup belongs in `ApiRequestFactory`, while base URL resolution belongs in `ApiBaseUrlProvider`. Capability-specific step classes map business language to client operations and keep domain assertions close to the capability under test. `ApiResponseUtils` contains reusable protocol-level checks; reset-specific response checks are in `TestDataResetAssertions`. Per-scenario state belongs in `ScenarioContext`. Feature files describe business behavior and avoid HTTP methods, status codes, endpoint paths, and payload serialization details.

`ApiRequestFactory` uses the **Simple Factory** pattern to centralize creation of configured REST Assured requests. API clients use **composition**: they receive the factory through constructor injection rather than inheriting shared setup from a base client. This keeps request initialization reusable while each client remains responsible for its own API operations.

## Run the suite

### 1. Start and verify the application

The Application Under Test (AUT) must be running before this test suite starts. The suite does not start Docker or the AUT for you.

Open this address in a browser or run a request:

- http://localhost:8080/api/rooms

You should receive HTTP 200 and a JSON list containing Atlas, Orion, and Phoenix.

If it does not respond, start the supplied AUT using the architecture-specific instructions in **Prerequisites → Application Under Test (AUT)** above. Run Docker commands from the selected `linux-amd64` or `linux-arm64` folder, not from this test project's directory. Once started, wait for Docker health and verify `http://localhost:8080/api/rooms` before continuing.

### 2. Open a terminal in the test project

Open PowerShell, Command Prompt, Terminal, or your IDE terminal and change to the directory that contains this test project's `pom.xml`:

```shell
cd <path-to-this-test-project>
```

Confirm Maven can find the project:

```shell
mvn -version
```

You should see Maven and Java 25 information. Do not continue if Maven is using an older Java version.

### 3. Run the complete suite

For the default URL (`http://localhost:8080`), run the complete suite:

```shell
mvn test
```

To remove generated build output and reports before running the complete suite, use:

```shell
mvn clean test
```

Use `clean` before `test`; `mvn test clean` runs the test phase before cleaning its outputs. The first run may take longer while Maven downloads dependencies. The suite currently contains 70 Cucumber scenario executions. A successful run includes `BUILD SUCCESS` near the end and `Tests run: 70, Failures: 0, Errors: 0, Skipped: 0` in the Surefire report. Maven continues through the suite after a scenario fails, then exits with a failure status if any scenario failed.

### Run selected scenarios

Use Cucumber's name filter to run one scenario by a distinctive name. The filter is a regular expression; `.` matches any character, so the periods below match the spaces in the scenario name without using spaces or shell-special characters.

**PowerShell**

```powershell
mvn '-Dcucumber.filter.name=The.initial.booking.identifier.is.one' test
```

**Command Prompt**

```bat
mvn -Dcucumber.filter.name=The.initial.booking.identifier.is.one test
```

To select scenarios whose names contain a word, pass that word as the filter. For example, this selects scenarios containing `booking`.

**PowerShell**

```powershell
mvn '-Dcucumber.filter.name=booking' test
```

**Command Prompt**

```bat
mvn -Dcucumber.filter.name=booking test
```

Replace `booking` with another distinctive word from a scenario name, such as `reservation`, to select a different group. The same per-scenario reset hook runs for each selected scenario. No Cucumber tags are currently assigned to the features.

### 4. Run against a different application URL

Use a Maven property:

```shell
mvn test -Dapi.base.url=http://localhost:8081
```

The property takes precedence over all environment variables.

For PowerShell with an environment variable:

```powershell
$env:API_BASE_URL = "http://localhost:8081"
mvn test
```

To remove the PowerShell environment variable after testing:

```powershell
Remove-Item Env:API_BASE_URL
```

For Command Prompt:

```bat
set API_BASE_URL=http://localhost:8081
mvn test
set API_BASE_URL=
```

For Linux, macOS, or a Bash terminal:

```shell
export API_BASE_URL=http://localhost:8081
mvn test
unset API_BASE_URL
```

The default remains `http://localhost:8080` when neither the Maven property nor environment variable is set.

### 5. Understand reset behavior

The suite calls `POST /api/test/reset` before every scenario. It verifies HTTP 200 and `{"status":"RESET_COMPLETED"}`.

Reset deletes all reservations and resets the next reservation ID to 1. Therefore:

- Do not run multiple copies of this suite against the same AUT at the same time.
- Do not create or cancel reservations through another tool while the suite is running.
- Each scenario is independent, but a failed reset also fails scenario setup.

If a scenario fails, later scenarios still reset the AUT before they start.

### 6. Results and reports

After `mvn test` finishes, open these locations from the test project directory:

| Result | Location | What to check |
|---|---|---|
| Maven/Surefire summary | `target/surefire-reports/com.meetingroom.booking.runner.RunCucumberTest.txt` | Pass/failure count |
| Surefire XML | `target/surefire-reports/TEST-com.meetingroom.booking.runner.RunCucumberTest.xml` | Machine-readable test result |
| Cucumber HTML report | `target/cucumber-report.html` | Open in a browser for scenario details |
| Cucumber JSON report | `target/cucumber.json` | Machine-readable scenarios and step results |

Open the Cucumber HTML report:

**PowerShell**

```powershell
Start-Process .\target\cucumber-report.html
```

**Windows Command Prompt**

```bat
start target\cucumber-report.html
```

**Linux**

```shell
xdg-open target/cucumber-report.html
```

**macOS**

```shell
open target/cucumber-report.html
```

You can also open `target/cucumber-report.html` directly by double-clicking it in a file explorer.

### Common problems

| Problem | Meaning | Action |
|---|---|---|
| Maven cannot find `java` or uses the wrong Java | JDK 25 is not active | Set `JAVA_HOME` to JDK 25 and add `%JAVA_HOME%\bin` to `PATH` on Windows |
| Maven cannot download dependencies | Internet or Maven repository access is unavailable | Restore network access; Maven dependencies are only needed for the first build |
| Connection refused or reset failure | AUT is not running or URL is wrong | Verify `http://localhost:8080/api/rooms` and correct `-Dapi.base.url` or `API_BASE_URL` |
| Reset succeeded but scenarios fail | AUT/API behavior differs or data changed | Make sure no other caller is modifying the same AUT |
| Cucumber report is missing | Maven did not reach test execution | Check the Maven output and `target/surefire-reports/` |
| HTTP 400 during a request scenario | The application rejected JSON syntax, a required field, email, timezone offset, or interval duration | Recheck the request against Swagger and the specified 15-minute to 4-hour limits |
| HTTP 409 during booking | The room already has an ACTIVE reservation overlapping the requested interval | Reset the AUT or use a different room/non-overlapping interval |

## Results

- Maven test summary: `target/surefire-reports/`
- Cucumber HTML report: `target/cucumber-report.html`
- Cucumber JSON report: `target/cucumber.json`

## Contract, assumptions, and known gaps

### Confirmed contract and coverage

| Specification area | Covered behavior |
|---|---|
| Rooms | List and retrieve the three predefined rooms; missing rooms return 404 and malformed IDs return 400 |
| Reservations | Required fields, email validation, offset timestamps, interval boundaries, UTC instants, ID uniqueness, ACTIVE/CANCELLED states, retrieval, and listing ACTIVE and CANCELLED reservations in ascending ID order |
| Conflicts and cancellation | Same-room overlaps and concurrency, allowed adjacency, different-room independence, cancellation, retained cancelled records, and freed availability |
| Availability | Only ACTIVE reservations block; checks do not reserve; simultaneous bookings of all three rooms make each room unavailable for the interval and are verified in the booking list; missing rooms return 404; interval validation is tested separately for this endpoint |
| Test-data reset | Reset success response, cleared reservations, freed previously booked interval, and ID allocation restarted at 1; the initial room catalog is verified separately |

The supplied specifications also confirm the reset contract (`POST /api/test/reset`, HTTP 200, `RESET_COMPLETED`), the predefined room catalog order, `ACTIVE`/`CANCELLED` status values, ascending numeric IDs for every reservation-list response, and the error response fields. Error assertions check the documented shape and nonblank message fields, not unspecified wording. Timestamp checks enforce UTC semantics without requiring a literal `Z` suffix. The suite is unauthenticated as specified.

### Explicitly bounded test choices

- Email tests cover a conventional valid address, a malformed value, and blank values. The contract does not define a complete email-validation grammar, so edge-case syntax is not asserted.
- Fixed timestamps in 2030 keep scenarios deterministic. Past-time acceptance or rejection is not specified and is not inferred.
- Failed booking ID consumption is unspecified; tests verify successful unique IDs and reset-to-1 behavior only.
- Reservation scenarios contain the full invalid-interval and timestamp edge-case matrix, including equal-time and inclusive 15-minute/4-hour duration boundaries. Availability scenarios retain missing-time parameter checks and one representative missing-offset case; the detailed validation matrix is kept in reservations to avoid duplicating examples.
- Fixed emails and times are safe for this assessment AUT because each scenario resets shared data. Reset mutates shared state, so do not run concurrent suite instances against the same AUT.

### Open clarification questions

- Should the API enforce a particular email standard beyond the representative valid and invalid values covered?
- Are past-dated reservations or availability checks allowed?
- Should failed reservation creation attempts consume IDs?
- How should unsupported content types, extra JSON properties, and timestamp precision beyond seconds be handled?

### Known gaps and limitations

- The OpenAPI contract provides no room create/update/delete endpoints, so room immutability cannot be tested through the documented API.
- Because the API provides no room mutation operation, the suite cannot alter the catalog before reset to independently verify restoration of modified room data; it verifies the reset response and other observable reset effects.
- OpenAPI's generic 500 responses have no supported fault-injection path in the supplied AUT; the suite does not fabricate server failures. Generic 400/404 entries for no-input list/reset operations are not treated as independently triggerable cases.
- Unsupported content types, extra JSON properties, exact error wording, and timestamp precision beyond seconds are not tested because behavior is unspecified.
- Concurrency testing releases two requests from a shared latch and verifies one success and one conflict, but cannot guarantee identical network arrival times on every run.
- The suite resets through the documented endpoint before each scenario; AUT restart behavior is outside the test setup flow.

### Negative HTTP status coverage

| Endpoint | Positive | Negative behavior covered |
|---|---:|---|
| `POST /api/test/reset` | 200 | Reset success body/status; no negative business case is defined |
| `GET /api/rooms` | 200 | 404 is not a triggerable business case because no room is selected |
| `GET /api/rooms/{id}` | 200 | 400 for a non-integer ID; 404 for a missing room |
| `GET /api/reservations` | 200 | No negative business case is defined |
| `POST /api/reservations` | 201 | 400 for missing, null, malformed, or invalid data; 404 for a missing room; 409 for overlap |
| `GET /api/reservations/{id}` | 200 | 400 for a non-integer ID; 404 for a missing reservation |
| `POST /api/reservations/{id}/cancel` | 200 | 400 for a non-integer ID; 404 for a missing reservation |
| `GET /api/rooms/{id}/availability` | 200 | 400 for invalid IDs, timestamps, intervals, or missing timestamps; 404 for a missing room |
