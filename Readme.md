

GPGS Backend
Backend API for Gopal's Paying Guest Services (GPGS) — a MERN-based property and PG management application.

This repository contains the Node.js/Express backend used by the GPGS web application. It provides REST APIs for authentication, role-based access, property and bed management, client bookings, rent and finance workflows, employee operations, tickets, housekeeping, electricity-bill tracking, and dashboards.

Project note: This README documents the architecture and workflows established for the GPGS project. Confirm the exact route names, environment-variable names, and available npm scripts against the current source code before using this as a deployment runbook.

Contents
Technology Stack
Project Capabilities
Architecture
Requirements
Getting Started
Environment Configuration
Run the Backend
API Usage
Authentication and Authorization
Main Business Modules
File and Attachment Handling
Security
Database and Backups
Docker
Deployment
Troubleshooting
Development Guidelines
Technology Stack
Area	Technology
Runtime	Node.js
API framework	Express.js
Database	MongoDB
ODM	Mongoose
Authentication	Project authentication middleware and session/token configuration
File storage	Cloudinary (where configured)
Development server	Nodemon
Process management	PM2 (VPS deployment)
Containerization	Docker (for container-based deployment)
The frontend is a separate React application. The backend exposes APIs consumed by that frontend.

Project Capabilities
The backend supports the core operational workflows of a PG/property-management business, including:

User login, authentication, roles, and permissions.
Property, room, bed, and availability management.
Client onboarding, booking, rent history, notice, and move-out/settlement workflows.
Employee-related operations and attendance/salary workflows.
Expense, bank transaction, and payment tracking.
Electricity-bill (EB) records and review workflows.
Housekeeping activities and notifications.
Ticket creation, assignment, status tracking, and dashboards.
Dashboard and reporting APIs.
Master data/options used by frontend forms and filters.
Attachment upload and retrieval.
The exact modules enabled in a particular deployment depend on the routes and controllers included in that source version.

Architecture
Typical request flow:

React Frontend
      |
      | HTTP request (/api/...)
      v
Express Application
      |
      +--> Routes
      |
      +--> Authentication / Authorization Middleware
      |
      +--> Controllers
      |
      +--> Services / Helpers (where implemented)
      |
      +--> Mongoose Models
      |
      v
MongoDB

Optional external services:
  - Cloudinary for uploaded files
Backend responsibilities
Receive and validate API requests.
Authenticate the requesting user.
Check role and module-level permissions.
Execute business logic in controllers/services.
Read or update MongoDB through Mongoose.
Return a consistent JSON response to the frontend.
Requirements
Install the following before running the project:

Node.js LTS (use the version supported by the current project dependencies).
npm.
MongoDB local instance or a MongoDB Atlas database.
Git.
Optional: Docker Desktop for local container-based development.
Getting Started
1. Clone the repository
git clone <YOUR_GPGS_BACKEND_REPOSITORY_URL>
cd <BACKEND_PROJECT_DIRECTORY>
2. Install dependencies
npm install
3. Configure environment variables
Create a .env file in the backend root directory. Use the variable names expected by the current source code.

A sample configuration is shown below. It is a template, not a guarantee that every variable name matches your current implementation:

NODE_ENV=development
PORT=5000
TZ=Asia/Kolkata

# Use either a local MongoDB URI or your MongoDB Atlas URI.
MONGO_URI=mongodb://127.0.0.1:27017/myDatabase

# Add the actual keys used by your application.
JWT_SECRET=
SESSION_SECRET=

# If Cloudinary is enabled:
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

# Add any encryption keys, frontend origin, mail, or other
# integration variables required by your current source code.
Important:

Check server.js, database configuration, authentication code, and existing environment reads to confirm the exact variable names.
Never commit .env files or production credentials.
Keep separate environment values for local development and production.
Do not use example secrets in a live environment.
4. Start MongoDB
For a local MongoDB installation, make sure the MongoDB service is running before starting the backend.

Example local connection:

MONGO_URI=mongodb://127.0.0.1:27017/myDatabase
If MongoDB runs in Docker, the connection hostname depends on where the backend runs:

Backend running directly on the host: a published host port can be accessed through 127.0.0.1.
Backend running in another Docker container: use the MongoDB service/container name on the shared Docker network, not 127.0.0.1.
Run the Backend
The development command used by this project is:

npm run dev
The current development setup uses Nodemon to restart server.js when source files change.

Typical local address:

http://localhost:5000
The API base path used by the frontend is:

http://localhost:5000/api
Confirm the actual PORT and API mount path in the current server.js before deployment.

API Usage
The frontend uses the backend API under the /api prefix. Requests are made using HTTP methods such as:

GET — retrieve data.
POST — create records or perform actions.
PUT / PATCH — update records.
DELETE — remove records, where permitted.
Example request:

curl http://localhost:5000/api
This is only a connectivity example. The root API path may not have a handler. Use the routes in the repository to identify the available endpoints.

API conventions
Send and receive JSON for standard API operations.
Use multipart/form-data for endpoints that accept file uploads.
Include the authentication information required by the configured auth middleware.
For browser requests, the frontend is configured to send credentials (withCredentials: true); ensure the backend CORS and cookie settings match the deployed frontend origin.
Authentication and Authorization
GPGS uses role-based access and module-level permissions.

The established application roles include:

Admin: administrative access, with permission checks bypassed where the application explicitly implements the Admin override.
Employee: access controlled by assigned module permissions and actions.
Client: client-facing access; client navigation and redirects are handled separately from employee/admin navigation.
Permission checks may include actions such as:

Add
Edit
Delete
Single record view
Do not rely only on frontend menu visibility for security. Every protected backend route must enforce authentication and authorization on the server.

Main Business Modules
The following is a high-level guide to the GPGS business areas represented in the application.

Properties, rooms, and beds
Property and location information.
Room and bed inventory.
Bed availability and booking-related conditions.
Filters for property, location, gender, sharing, AC, bathroom, rent, and other bed attributes.
Client/booking records that affect whether a bed is available.
Clients, bookings, rent, and settlement
Client records and onboarding.
Booking and login enablement/verification workflows.
Rent history and outstanding amounts.
Notice-period and move-out workflows.
Full and final settlement (FNF) and related dues.
Finance and expenses
Expense workflows include categories such as:

New Setup Expenses
PG Property Monthly Expenses
Property Owner Expenses
Office Expenses
Asset and Inventory Expenses
Marketing and HR Expenses
Bank Service Charges and UPI Charges
Festival and Other Expenses
GPMS, CA, Legal, and IT Expenses
Bank transactions can include expense category/type, expense code, assignee, status, reviewer/auditor information, and work logs, depending on the transaction workflow.

Employees, attendance, and salary
Employee records and department/designation information.
Attendance check-in/check-out.
Working-hour calculations and attendance cut-offs.
Salary calculations, payable days, paid amounts, advances, and deductions.
Department-based access rules.
Business date calculations are intended to follow the Asia/Kolkata timezone where configured. Keep timezone handling consistent across API queries, date boundaries, and frontend display.

Electricity bills (EB)
Monthly electricity records associated with properties and billing cycles.
Unit and bill calculations.
Assignment, review, status, payment status, and attachments.
Workflow statuses such as Open, WIP, RoadBlock, Updated, Review Done, and Closed, where configured.
Housekeeping
Housekeeping activity records.
Property and activity master data.
Assignment and notification workflows.
History and dashboard data.
Tickets
Ticket creation by clients and employees.
Property, room, and bed references.
Title, description, attachments, assignee, and status.
Assignment, progress, resolution, reopening, and audit/work-log history.
Ticket dashboard counts and filters.
Master data and options
The application uses master/options data for configurable values such as categories, statuses, expense codes, and activity lists. Check the relevant model and controller before adding or changing a master key because frontend forms and backend filters may depend on the exact key.

File and Attachment Handling
The application supports attachments in workflows such as tickets and other operational records. Cloudinary is used where enabled.

When changing attachment logic:

Validate file type and size on the backend.
Do not trust a filename or MIME type supplied by the client without validation.
Preserve existing attachment metadata when updating a record.
Store secure URLs and required metadata rather than relying on temporary local paths.
Keep Cloudinary credentials in environment variables.
Handle upload failures and cleanup of orphaned files where appropriate.
Security
Security controls should be enabled and reviewed for every production deployment.

Recommended controls include:

Helmet for HTTP security headers.
CORS restricted to trusted frontend origins.
Rate limiting for API and login routes.
Server-side authentication and authorization on protected routes.
Request validation and safe error handling.
Strong, unique production secrets.
HTTPS for frontend-to-backend communication.
No secrets or personal data in logs.
Database access restricted by network/IP rules and database credentials.
Regular dependency updates and vulnerability checks.
The project has used rate-limit targets such as 300 requests / 15 minutes for general API traffic and 10 requests / 15 minutes for login attempts. Verify the current middleware configuration and tune limits based on actual traffic and legitimate user activity.

If request/response encryption is enabled, keep key management and encryption/decryption logic consistent between frontend and backend. Encryption does not replace HTTPS, authentication, authorization, or input validation.

Database and Backups
GPGS uses MongoDB. The database may run locally, in Docker, or on MongoDB Atlas depending on the environment.

Backup with mongodump
Example for a local MongoDB database:

mongodump --uri="mongodb://127.0.0.1:27017/myDatabase" --out="./backup"
Example for Atlas:

mongodump --uri="<MONGODB_ATLAS_URI>" --out="./backup"
Restore with mongorestore
mongorestore --uri="<MONGODB_URI>" --drop --nsInclude="myDatabase.*" "./backup/myDatabase"
Warning: --drop removes matching existing collections before restoring them. Confirm the target database and backup contents before running this command, especially in production.

Maintain backups outside the VPS as well as on the server. Periodically test restoration on a separate database. A VPS snapshot is useful for server recovery but should not be the only database backup.

Docker
Docker can be used to package the backend and run supporting services such as MongoDB in containers.

Typical benefits:

Consistent runtime between development and production.
Easier service isolation.
Repeatable deployments.
Simpler migration between compatible servers.
Separate lifecycle and resource management for the backend and database.
For production, persist MongoDB data using a Docker volume and maintain independent database backups. Do not store important database data only inside a disposable container filesystem.

A Docker deployment should define:

Backend image/build configuration.
Environment variables through a secure environment file or secret manager.
MongoDB service and persistent volume, if MongoDB is containerized.
A shared network between backend and database.
Restart policies and health checks.
Reverse proxy/HTTPS configuration.
Do not expose MongoDB publicly unless there is a deliberate, secured requirement.

Deployment
The backend has been deployed on an Ubuntu VPS using PM2. The known production backend directory used in the deployment environment is:

/var/www/new-backend/GpgsNewBackend
A typical PM2 workflow is:

cd /var/www/new-backend/GpgsNewBackend
npm install
pm2 start server.js --name GPTGSBACKEND
pm2 save
For an existing PM2 process, use the appropriate restart command rather than starting a duplicate process:

pm2 restart GPTGSBACKEND
pm2 status
pm2 logs GPTGSBACKEND
The production API domain planned/used for the application is:

https://api.gpgs24.in
The frontend must point to the correct production API base URL. Configure the reverse proxy (for example, Nginx), TLS certificate, CORS origins, environment variables, and firewall rules for the actual deployment.

Production deployment checklist
Confirm the correct branch and source revision.
Take a database backup before deployment or migration.
Verify production .env values and permissions.
Confirm MongoDB connectivity and access rules.
Install dependencies using the intended lockfile.
Run the backend with the configured process manager/container runtime.
Verify reverse proxy and HTTPS.
Verify CORS and cookie settings for the production frontend.
Check PM2/container logs.
Test login and important business workflows.
Confirm backups and rollback procedure.
Troubleshooting
Backend does not start
Check Node.js and npm versions.
Run npm install.
Confirm the entry file exists (server.js in the current setup).
Check the terminal output for missing environment variables or module errors.
Confirm the configured port is available.
MongoDB connection fails
Confirm MongoDB is running.
Verify the URI, database name, username, and password.
For Atlas, check database-user credentials and network/IP access rules.
If using Docker, verify the backend and MongoDB are on the same network and use the correct hostname.
Frontend reports a network or CORS error
Confirm the frontend API base URL.
Confirm the backend is reachable from the user's device, not just from the VPS itself.
Check reverse-proxy routing, DNS, TLS, CORS origins, and credential/cookie settings.
Check browser console and backend logs.
Uploaded files fail
Verify Cloudinary configuration and account limits.
Check upload size/type validation.
Check backend logs for provider errors.
Confirm the frontend sends the request using the expected multipart field names.
PM2 process is not healthy
pm2 status
pm2 logs GPTGSBACKEND
pm2 describe GPTGSBACKEND
Check environment variables, working directory, port conflicts, and MongoDB connectivity.

Development Guidelines
Keep changes focused and avoid unnecessary refactoring of existing business logic.
Follow the existing route → controller → model structure used by the repository.
Validate request parameters and body data on the backend.
Use Mongoose query projections and .lean() where appropriate for read-heavy queries.
Avoid unnecessary sequential database calls when independent operations can safely run in parallel.
Add or review indexes for frequently filtered and sorted fields.
Handle pagination and search on the backend for large datasets.
Keep date calculations consistent with Asia/Kolkata.
Enforce permissions in backend middleware/controllers, not only in React.
Preserve existing attachment metadata during updates.
Never commit .env, credentials, private keys, database dumps, or production logs.
Maintainers
Project: Gopal's Paying Guest Services (GPGS)
Repository: GPGS Backend
API: Express.js / Node.js
Database: MongoDB

For project-specific setup, confirm the current package.json, server.js, route files, models, and deployment environment. These source files are the authoritative reference for exact commands and configuration.





