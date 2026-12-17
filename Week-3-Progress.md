## Week 3 Progress

### 12/12
- Added the Database class (libpqxx connection, students table created in a transaction)
- Added the add and list commands with parameterized queries
- Duplicate ID or email is rejected with a clear error message
- Added the ./sis wrapper script and updated start.sh to run the list command

Next: update and delete commands, validation, logging, tests, CI, documentation.

### 13/12 - 14/12
- Added update and delete commands (partial update in a single transaction)
- Added input validation (ID, names, department, email) before any database call
- Added a small logger with timestamps (INFO and ERROR)

### 15/12 - 16/12
- Added 11 unit tests and 8 integration tests (GoogleTest)
- One test proves a failed update is rolled back
- Added the GitHub Actions workflow (PostgreSQL service, shellcheck, build, tests)
- Wrote MANUAL.md and INSTALL.md

### 17/12
- Merged develop into main and created the v1.0 release
- Pushed the final image (v1.0 and latest) to Docker Hub
- Final checks: shellcheck clean, start.sh idempotent, 19 tests passed

