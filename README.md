# CareerConnect

A campus placement and job portal built with Spring Boot, React and MySQL-compatible storage. Students, recruiters, placement officers and administrators have dedicated workflows.

## Live project

| Link | Description |
| --- | --- |
| [CareerConnect portal](https://careerconnect-job-portal-frontend.onrender.com) | Main React portal |
| [Interactive demo](https://careerconnect-job-portal-frontend.onrender.com/demo/index.html) | Explore fictional role dashboards without signing in |
| [API health](https://careerconnect-job-portal-api.onrender.com/api/health) | Backend health endpoint |

The interactive demo is bundled with the frontend. Its sample records and changes stay in the browser. It does not create real accounts, send email or write to the backend database.

## Features

- **Students** — Browse opportunities, apply to jobs and track applications, interviews and offers.
- **Recruiters** — Publish jobs, review applicants and manage interviews and offers.
- **Placement officers** — Organize campus drives and track registrations and selections.
- **Administrators** — Manage platform users and companies and review activity.

## Technology

- **Frontend:** React, Vite, React Router and Axios
- **Backend:** Java 21, Spring Boot, Spring Data JPA and Flyway
- **Database:** MySQL-compatible database, including TiDB Cloud
- **Email:** Mailjet transactional email
- **Hosting:** Render web service and static site

## Repository layout

```text
frontend/          React application and browser-local demo
  src/             Pages, components and application code
  public/demo/     Interactive demo preview
src/main/          Spring Boot application and database migrations
src/test/          Backend tests
docker/            Container startup files
docs/              Deployment documentation
Dockerfile         Backend container build
render.yaml        Render Blueprint
```

## Run locally

Install Java 21, Node.js with npm, and a MySQL-compatible database for the full application. Configure the backend for your local database and email environment before starting it. See the [deployment guide](docs/DEPLOYMENT.md) for the project's configuration reference.

From the repository root, start the backend in one terminal.

```powershell
.\mvnw.cmd spring-boot:run
```

Start the frontend in another terminal.

```powershell
cd frontend
npm ci
npm run dev
```

Set the frontend's `VITE_API_BASE_URL` to the address of your local API, such as `http://localhost:8080/api`, before starting Vite. The interactive preview is available at `/demo/index.html` without a backend.

## Build and test

```powershell
.\mvnw.cmd clean test
```

```powershell
cd frontend
npm ci
npm run build
npm run test:e2e
```

The browser tests use fixtures by default. The repository also provides `npm run test:e2e:fullstack` for its separate full-stack test setup.

## Deployment

The root [Render Blueprint](render.yaml) describes the backend and frontend services. Follow [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) for the database, email and deployment requirements.

Render's free web service may sleep when idle. Files stored on its local filesystem can be lost when the service restarts. Use fictional data for demonstrations and avoid relying on local uploads for permanent storage.

## Demo data

The preview contains 30 students, 5 recruiters, 2 placement officers, 1 administrator, 8 jobs and 60 applications. Use **Explore role** to switch dashboards and **Reset demo data** to restore the browser's sample records.

These are preview identities. The live login page requires accounts created in the actual application database; preview identities have no working login passwords.

## License

[MIT](LICENSE)
