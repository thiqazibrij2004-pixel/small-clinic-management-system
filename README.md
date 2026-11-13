# NexusHealth — Small Clinic Management System

NexusHealth connects patient registration, appointment scheduling, consultations, prescriptions, pharmacy inventory, billing, and clinic administration in a Java web application with five role dashboards.

## Dashboard gallery

Screenshots show the running application with synthetic accounts in a separate demo database. Empty lists reflect a fresh clinic.

### Administrator

Manage staff and doctor accounts, patients, appointments, reports, and clinic settings.

![Administrator dashboard](docs/screenshots/admin-dashboard.png)

### Doctor

View schedules, manage availability, record vitals and consultations, review history, and issue prescriptions.

![Doctor dashboard](docs/screenshots/doctor-dashboard.png)

### Receptionist

Register patients, manage appointments and check-in, generate bills, record payments, and update profile details.

![Receptionist dashboard](docs/screenshots/receptionist-dashboard.png)

### Pharmacist

Review and dispense prescriptions, manage medicine stock and expiry dates, view alerts, and access invoices.

![Pharmacist dashboard](docs/screenshots/pharmacist-dashboard.png)

### Patient

Book, reschedule, or cancel appointments; view history, prescriptions, invoices, and receipts; maintain a patient profile.

![Patient dashboard](docs/screenshots/patient-dashboard.png)

## Technology

| Component | Implementation |
| --- | --- |
| Language | Java 21 target; verified with JDK 22 |
| Server | Spring Boot 4.0.5, Spring MVC, embedded Tomcat |
| Views | Thymeleaf, HTML, CSS, JavaScript |
| Database | SQLite, Xerial JDBC 3.44.0.0, direct JDBC queries |
| Password hashing | Spring Security Crypto BCrypt |
| Build and tests | Maven Wrapper, Spring Boot Test, JUnit Jupiter |

## Setup and run

Install a JDK supporting Java 21 and set `JAVA_HOME` to the JDK. The Maven Wrapper requires internet access on its first run to download Maven and dependencies. No separate database server or Node.js installation is needed.

Open a terminal in the directory containing `pom.xml`.

Windows PowerShell:

```powershell
.\mvnw.cmd test
.\mvnw.cmd spring-boot:run
```

Linux/macOS:

```sh
chmod +x mvnw
./mvnw test
./mvnw spring-boot:run
```

Open <http://localhost:8080>. Stop the application with `Ctrl+C`.

### First login

A fresh database receives an administrator account:

| Email | Password |
| --- | --- |
| `admin@clinic.com` | `Admin@123` |

Change the default password after signing in. The initializer skips account creation if an administrator already exists. Administrators create staff and doctor accounts. Patients register through `/signup` or through clinic staff.

### Packaged application

```powershell
.\mvnw.cmd clean package
java -jar target/Clinic-0.0.1-SNAPSHOT.jar
```

The executable JAR includes the server, templates, static resources, and dependencies. Launch from a consistent working directory because the database location depends on that directory. To change ports:

```powershell
java -jar target/Clinic-0.0.1-SNAPSHOT.jar --server.port=8081
```

## Clinic workflow

1. An administrator creates doctor and staff accounts and configures clinic settings.
2. A patient registers, or a receptionist registers the patient.
3. The patient or receptionist books a doctor appointment.
4. The receptionist manages check-in and appointment updates.
5. The doctor records consultation details, vitals, and prescriptions.
6. The pharmacist dispenses medicines and maintains inventory.
7. Staff generate invoices and record payments; patients view invoices and receipts.
8. Administrators review clinic activity and revenue reports.

## Architecture

MVC controllers serve Thymeleaf pages and JSON APIs. Dashboard JavaScript calls those APIs. Services implement business logic and query SQLite through JDBC. DTOs define request/response data; model classes represent clinic entities.

```text
src/main/java/com/NexusHelth/
  ClinicApplication.java       Application entry point
  config/                      Database path configuration
  controller/                  Pages and API endpoints
  service/                     Business logic and JDBC queries
  model/                       Clinic entities
  dto/                         Requests, responses, and reports
  util/                        Initialization, validation, sessions, identifiers
src/main/resources/
  application.properties       Application configuration
  schema.sql                   Database schema and indexes
  templates/                   Public pages and five dashboards
  static/                      Styles, themes, validation, tab authentication
src/test/java/                 Startup and validation tests
docs/screenshots/              Dashboard gallery images
pom.xml                       Dependencies and build configuration
```

The existing Java package spelling is `com.NexusHelth`.

## Pages and APIs

| Area | Routes |
| --- | --- |
| Public | `/`, `/about`, `/contact`, `/login`, `/signup` |
| Dashboards | `/admin-dashboard`, `/doctor-dashboard`, `/receptionist-dashboard`, `/pharmacist-dashboard`, `/patient-dashboard` |
| Authentication | `/api/auth/me`, `/api/logout` |
| Administration | `/api/admin/*`, `/api/settings/*` |
| Appointments | `/api/appointments/*` |
| Doctor and consultations | `/api/doctor/*`, `/api/consultations/*` |
| Reception | `/api/receptionist/*` |
| Pharmacy | `/api/pharmacist/inventory/*`, `/api/pharmacist/prescriptions/*`, `/api/pharmacist/alerts`, `/api/pharmacist/invoices/*` |
| Patient data and billing | `/api/patient-info`, `/api/patient/*` |
| Reports | `/api/reports/*` |

Controller annotations and DTOs define HTTP methods, parameters, and request bodies. Login issues a per-tab token. `static/tab-auth.js` stores it in session storage and attaches `X-Tab-Token` to API calls. Server-side sessions are also used. Sessions and tokens are lost on restart.

## Data and configuration

Startup creates `clinic.db` in the process working directory and initializes the schema. Tables cover users, patients, doctors, appointments, consultations, medicines, prescriptions and their items, invoices, transactions, clinic settings, audit logs, and pharmacist alerts. Initialization also applies compatibility updates to existing databases.

| Setting | Default / behavior |
| --- | --- |
| HTTP port | `8080`; override with `--server.port` |
| Session timeout | 30 minutes of inactivity |
| Database path | `<working-directory>/clinic.db` |
| Appointment fee | Configuration default `500`; persisted clinic settings take precedence |
| Upload limits | 10 MB per file and request |
| Template caching | Disabled |

`DatabaseConfig` determines the path used by JDBC services. Changing only `spring.datasource.url` does not redirect those connections. Back up the database with the application stopped; SQLite can create `-wal` and `-shm` sidecar files while running. Keep databases and runtime logs out of Git.

Payment operations record application transactions; the build does not include an external payment gateway SDK. Before handling real patient data or exposing the server publicly, review authentication, authorization, diagnostic endpoints, logging, and deployment settings. The development configuration uses a non-secure HTTP session cookie.

## Verification

Verified on Windows with JDK 22 on November 13, 2026:

- `mvnw.cmd test`: five tests passed, zero failures or errors.
- `mvnw.cmd package -DskipTests`: executable JAR built successfully after the test run.
- The packaged server was launched on port 8081 with a separate demo database under `target/readme-demo` for dashboard captures.
- Browser smoke checks successfully signed in to all five role dashboards without JavaScript page errors.

Existing tests cover application context startup and input validation. They do not establish complete end-to-end coverage of booking, dispensing, or billing.

## Troubleshooting

- **Java version errors:** check `java -version` and `JAVA_HOME`.
- **Port already in use:** stop the other process or choose `--server.port=8081`.
- **Missing or unexpected data:** check the working directory used to launch the server.
- **Redirect to login:** sign in again to obtain a valid tab token.
- **Missing fonts or icons:** some templates load external assets and need browser network access.
- **Maven download failure:** check repository access and proxy settings.

## Repository notes

The source retains the project's existing history and contributors. No license file is supplied; add an appropriate license before granting reuse permissions. Do not commit real clinic databases, patient exports, credentials, or runtime logs.
