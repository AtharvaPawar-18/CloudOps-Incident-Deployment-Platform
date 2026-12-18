# CloudOps Incident & Deployment Management Platform

A full-stack MERN application for tracking service incidents and managing deployment records through a dashboard and REST API.

> **Project status:** Functional MVP. This app records and manages incidents/deployments; it does not connect to live cloud infrastructure, monitor production systems, or execute real CI/CD deployments.

## Features

### Incident Management
- Create, view, update, and delete incidents
- Track incident title, service, severity, status, description, and assignee
- Search incidents by title, service, or ID
- Filter incidents by severity and status
- Dashboard counts for total, active, critical, and resolved incidents
- Validate required fields and handle invalid incident IDs

### Deployment Management
- Create, view, update, and delete deployment records
- Track service, version, environment, status, deployer, and description
- Search deployment records and filter by environment/status
- View deployment summary statistics
- Persist deployment status changes in MongoDB

### Technical Features
- React dashboard with a responsive, dark-themed UI
- Express REST API
- MongoDB Atlas persistence using Mongoose
- CORS and JSON request handling
- API success/error response handling
- Postman-based API checks

## Tech Stack

- **Frontend:** React, Vite, Axios, CSS
- **Backend:** Node.js, Express
- **Database:** MongoDB Atlas, Mongoose
- **API testing:** Postman
- **Version control:** Git, GitHub

## Architecture

```text
React + Vite frontend
        |
        | HTTP requests (Axios)
        v
Node.js + Express REST API
        |
        | Mongoose
        v
MongoDB Atlas
```

The frontend communicates with the backend using JSON over HTTP. The backend validates requests, performs database operations, and returns structured responses.

## Project Structure

```text
CloudOps/
├── client/                     # React + Vite frontend
│   ├── src/
│   │   ├── App.jsx             # Dashboard and UI workflows
│   │   ├── App.css             # Dashboard styling
│   │   ├── index.css
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
├── server/                     # Express backend
│   ├── models/
│   │   ├── Incident.js
│   │   └── Deployment.js
│   ├── routes/
│   │   ├── incidentRoutes.js
│   │   └── deploymentRoutes.js
│   ├── server.js
│   ├── package.json
│   └── .env                    # Local environment file (not committed)
├── postman/                    # Postman workspace/export files
└── .gitignore
```

## Requirements

- Node.js and npm
- Git
- MongoDB Atlas account or a local MongoDB instance
- Postman (optional, for API testing)

## Setup and Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/AtharvaPawar-18/CloudOps-Incident-Deployment-Platform.git
cd CloudOps-Incident-Deployment-Platform
```

### 2. Configure the backend

```bash
cd server
npm install
```

Create a `server/.env` file with your own MongoDB connection string:

```env
PORT=5000
MONGO_URI=mongodb+srv://<username>:<password>@<cluster-host>/<database-name>?retryWrites=true&w=majority
```

Replace the placeholders with your own database credentials and cluster details. **Never commit `.env` or share database credentials publicly.**

Start the backend:

```bash
npm run dev
```

The API runs at `http://localhost:5000` when configured with the default port.

### 3. Configure the frontend

Open a second terminal:

```bash
cd client
npm install
npm run dev
```

Vite normally serves the frontend at `http://localhost:5173`.

Keep both terminals running while using the app.

## API Endpoints

Base URLs:

- Incidents: `http://localhost:5000/api/incidents`
- Deployments: `http://localhost:5000/api/deployments`

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/incidents` | List incidents |
| GET | `/api/incidents/:id` | Get one incident |
| POST | `/api/incidents` | Create incident |
| PATCH | `/api/incidents/:id` | Update incident fields/status |
| DELETE | `/api/incidents/:id` | Delete incident |
| GET | `/api/deployments` | List deployments |
| GET | `/api/deployments/:id` | Get one deployment |
| POST | `/api/deployments` | Create deployment |
| PATCH | `/api/deployments/:id` | Update deployment fields/status |
| DELETE | `/api/deployments/:id` | Delete deployment |

### Incident fields

- `title` — required, 3–100 characters
- `service` — required service name
- `severity` — `Critical`, `High`, `Medium`, or `Low`
- `status` — `Open`, `Investigating`, `Monitoring`, or `Resolved`
- `description` — optional incident details
- `assignedTo` — assignee (defaults to `Unassigned`)

### Deployment fields

- `service` — service name
- `version` — deployment version
- `environment` — `Development`, `Staging`, or `Production`
- `status` — `Pending`, `In Progress`, `Successful`, or `Failed`
- `deployedBy` — deployer (defaults to `Admin`)
- `description` — optional deployment notes

## Testing Performed

Manual frontend and API checks were performed during development:

- Incident form blocks submission when the required title is empty
- Incident creation appears in the dashboard and updates summary counts
- Incident search and status update work
- Incident data and updated status persist after browser refresh
- Incident deletion removes the record from the UI/database
- Deployment search, environment/status filters, and Clear Filters work
- Deployment status update persists after browser refresh
- Invalid incident ID returns `400 Bad Request` with an error message
- Invalid deployment ID returns `400 Bad Request` with an error message

These are manual checks, not an automated test suite.

## Screenshots

Add screenshots of your running application here before final submission. Suggested images:

- Dashboard overview
- Incident list with search/filter controls
- Create Incident form
- Deployment list with environment/status filters
- Postman success response and invalid-ID error response

For example, save images in a `screenshots/` folder and reference them like this:

```markdown
![CloudOps Dashboard](screenshots/dashboard.png)
```

## AI-Assisted Development (Code0)

The assessment requires documenting real Code0 usage. Fill this section only with tasks you actually completed using Code0 and independently checked.

| Task | What I asked Code0 to help with | What I checked independently | Outcome |
|---|---|---|---|
| 1 | [Describe your real task] | [How you tested/reviewed it] | [Verified result] |
| 2 | [Describe your real task] | [How you tested/reviewed it] | [Verified result] |
| 3 | [Describe your real task] | [How you tested/reviewed it] | [Verified result] |

Do not claim Code0 performed work unless you actually used it. Include 3–5 genuine examples in the final assessment documentation.

## Known Limitations

- Deployment records are tracked in the application; the app does not deploy software to cloud environments.
- Incident records are entered/managed in the app; it does not ingest live alerts from infrastructure or monitoring services.
- Authentication and role-based access control are not currently implemented.
- Testing is currently manual through the UI and Postman; an automated unit/integration test suite is not included.

## Future Improvements

- User authentication and role-based permissions
- Automated unit and integration tests
- Live monitoring/alert integrations
- CI/CD integration for deployment automation
- Audit history and incident activity timeline

## Author

**Atharva Pawar**

GitHub: [AtharvaPawar-18](https://github.com/AtharvaPawar-18)

## Repository

[CloudOps Incident & Deployment Management Platform](https://github.com/AtharvaPawar-18/CloudOps-Incident-Deployment-Platform)
