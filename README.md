# Replate

Replate is a web application that connects foodservice businesses
with food assistance organizations to coordinate surplus food donations.

## Technology

- React
- JavaScript
- Node.js
- Express.js
- MySQL

## Requirements

- Node.js 24.21.0
- npm 11.19.0
- MySQL
- Git
- Modern web browser

## Database Setup

1. Start MySQL.
2. Run `database/schema.sql`.
3. Run `database/seed.sql`.

## Environment Setup

Create a local `.env` file in the backend directory.

Example:

DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=YOUR_PASSWORD
DB_NAME=replate
PORT=3000

Do not commit the `.env` file.

## Start Backend

cd backend
npm.cmd install
node server.js

## Start Frontend

cd frontend
npm.cmd install
npm.cmd run dev

## Test the Vertical Slice

1. Open the React application.
2. Open Post a Donation.
3. Complete the required fields.
4. Select Post Donation.
5. Verify that the donation appears.
6. Refresh the page.
7. Verify that the donation remains.

## Validation Test

1. Open Post a Donation.
2. Leave a required field blank.
3. Select Post Donation.
4. Verify that an error message appears.
5. Verify that the invalid donation is not saved.

## Backend configuration (required)

Create `backend/.env` before starting the server. **`SESSION_SECRET` is required.**

```
DB_HOST=localhost
DB_PORT=3306
DB_USER=<your MySQL user>
DB_PASSWORD=<your MySQL password>
DB_NAME=replate            # use replate_test for system testing
SESSION_SECRET=<long random string>
PORT=3000                  # optional
```

Generate a session secret with:

```
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Never commit `.env` or share real passwords or secrets.

## Test accounts

The accounts created by the seed script **cannot log in**. After starting the
backend and frontend, open the Register tab and create:

1. a fresh **donor** account, and
2. a fresh **recipient** account (use a different organization),

then log in with them. Use unique email addresses for each registration test.

