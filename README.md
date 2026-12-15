
# Replate

Replate is a food surplus donation management system connecting foodservice organizations with food assistance recipients.

## Technology Stack

- React and Vite
- Node.js and Express
- MySQL
- Git and GitHub
- Session-based authentication

## System Requirements

- Node.js 20.19+ or 22.12+, or a compatible newer release
- npm
- MySQL Server
- Git
- Modern web browser

## Installation

Clone the repository:

```bash
git clone https://github.com/mrussell-iu/replate.git
cd replate
```

Check the application version:

```bash
git rev-parse HEAD
```

Use the submitted commit when reproducing assignment results.

## Database Setup

1. Start MySQL Server.
2. Open MySQL Workbench.
3. Review and execute database/schema.sql in a local development database.
4. Optionally execute database/seed.sql for demonstration data.

Review database scripts before executing them against an existing database.

## Environment Configuration

The environment template is located at .env.example in the repository root.

Copy the template to backend/.env and configure:

```dotenv
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=YOUR_MYSQL_PASSWORD
DB_NAME=replate
PORT=3000
SESSION_SECRET=YOUR_UNIQUE_RANDOM_SECRET
```

SESSION_SECRET is required and must contain at least 32 characters.

Generate a secret:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Never commit actual credentials or backend/.env.

## Start the Backend

From the repository root:

```bash
cd backend
npm ci
node server.js
```

Backend health endpoint:

http://localhost:3000/api/health

## Start the Frontend

Open a second terminal from the repository root:

```bash
cd frontend
npm ci
npm run dev
```

Open the URL displayed by Vite, normally:

http://localhost:5173

Windows PowerShell users may use npm.cmd instead of npm.

## Test Accounts

The existing seeded accounts are not suitable for authentication testing.

Register fresh accounts using the application interface:

- Food Donor A
- Food Donor B
- Recipient A
- Recipient B

Use unique test email addresses and separate organizations.

Use separate browser profiles when testing simultaneous authenticated sessions.

## Isolated Test Database

Use a separate database named replate_test for system and regression testing.

Create local copies of the existing schema and seed scripts.

Review and change database-selection statements in those copies so that they target replate_test rather than replate.

Execute the test-specific schema and configure backend/.env with:

```dotenv
DB_NAME=replate_test
```

Restart the backend after changing its configuration.

Register fresh test accounts and create donations with future pickup dates and claim deadlines.

Do not execute destructive test procedures against production or shared development data.

## Core Workflow Verification

1. Register and authenticate a donor.
2. Post a valid food donation.
3. Record the donation ID.
4. Edit the donation quantity.
5. Refresh and verify persistence.
6. Authenticate as a recipient.
7. Review the pickup schedule.
8. Claim the same donation.
9. Confirm pickup.
10. Refresh and verify completed pickup history.
11. Verify corresponding MySQL donation and claim records.

## Error Handling and Authorization Testing

Verify:

- Duplicate-email registration rejection.
- Invalid login rejection.
- Invalid donation quantity rejection.
- Unauthorized donation posting.
- Cross-organization editing rejection.
- Duplicate-claim prevention.
- Repeated pickup confirmation rejection.
- Pickup cancellation without database changes.
- Donor history access restrictions.
- Available-list refresh after conflicting claims.

## Code Verification

From the frontend directory:

```bash
npm run lint
npm run build
```

From the repository root:

```bash
node --check backend/server.js
node --check backend/routes/users.js
node --check backend/routes/donations.js
node --check backend/repositories/userRepository.js
node --check backend/repositories/donationRepository.js
```

## Testing Evidence

Record the test ID, requirement, tester, date, tested commit, expected result, actual result, and supporting evidence.

Use screenshots, HTTP responses, and MySQL query results where applicable.

The default backend npm test placeholder does not establish an automated backend test suite. Backend verification currently relies on documented manual API, integration, and database tests unless an executable suite is added.

## Repository

https://github.com/mrussell-iu/replate
