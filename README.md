# G-Collab (GITAM Collab) – Campus Collaboration Platform

A full-stack MERN web application that helps students connect, form teams, and collaborate on projects.

**Live Application:** https://gcollab-1.onrender.com
**Backend Health Check:** https://gcollab-bxky.onrender.com/api/health
**GitHub Repository:** https://github.com/Banusai/gcollab

---

## 1. Project Name and Description

**G-Collab** is a campus collaboration platform where students can create projects, find teammates, send requests to join projects, and share updates on a common community notice board.

### Problem Statement
As a fresher, I didn't know anyone on campus, which made it very hard to find teammates for hackathons and college competitions. G-Collab solves this by giving students a single place to showcase their projects and skills and find people to collaborate with.

---

## 2. Features and Functionality

- User registration and login (JWT-based authentication)
- Project creation and management
- Project editing
- Join requests: students browse projects and request to join
- Community notice board to post and read updates
- Centralized data storage using MongoDB Atlas

### Main User Workflow
1. A student signs up or logs in.
2. They land on the main dashboard.
3. They create and manage their own projects.
4. Other students browse available projects and send join requests.
5. Everyone can post and read updates on the community notice board.

---

## 3. Technologies Used

| Layer | Technology |
|---|---|
| Frontend | React.js |
| Backend | Node.js, Express.js |
| Database | MongoDB (MongoDB Atlas) with Mongoose |
| Authentication | JSON Web Tokens (JWT) |
| Hosting | Render (frontend and backend) |
| AI Dev Tool | Code0 VS Code Extension |

---

## 4. Application Architecture

G-Collab follows a **client–server architecture**.

```
React.js (Frontend)
      │  HTTP / REST API calls
      ▼
Node.js + Express.js (Backend)
  Routes → Middleware (JWT auth) → Controllers → Mongoose Models
      │
      ▼
MongoDB Atlas (Cloud Database)
```

- **Frontend (React.js):** handles user interaction, page navigation, application data, and UI components. Pages, reusable components, styles, and API calls are kept in separate modules.
- **Backend (Node.js + Express.js):** handles API requests, application logic, authentication, and authorization.
- **Database (MongoDB Atlas):** stores user accounts, project information, and community data, accessed through Mongoose.

### Project Structure
Frontend and backend live in separate folders so changes on one side don't affect the other.

- Backend modules: Routes, Controllers, Database models, Middleware, Configuration and helper utilities
- Frontend: Pages, reusable components, styles, API calls
- Deployment-specific values (database connection string, API URLs) are stored in environment variables.

---

## 5. Setup and Installation

### Prerequisites
- [Node.js](https://nodejs.org/) and npm
- A [MongoDB Atlas](https://www.mongodb.com/atlas) account (or a local MongoDB instance)
- Git

### Steps

**1. Clone the repository**
```bash
git clone https://github.com/Banusai/gcollab.git
cd gcollab
```

**2. Install backend dependencies**
```bash
cd backend
npm install
```

**3. Install frontend dependencies**
```bash
cd ../frontend
npm install
```

**4. Configure environment variables**

Copy the example environment file in each folder and fill in your own values (see the `.env.example` files in the repository for the exact variable names). Typically these include:

- Backend: MongoDB connection string, JWT secret, server port, allowed frontend origin (CORS)
- Frontend: the backend API URL

> **Note:** In MongoDB Atlas, make sure your IP address is allowed under *Network Access*.

---

## 6. Running the Application

**Start the backend** (from the `backend` folder):
```bash
npm start
```

**Start the frontend** (from the `frontend` folder, in a second terminal):
```bash
npm start
```

Then open the frontend URL shown in the terminal in your browser.

To verify the backend is running, open its health endpoint: `/api/health`
(live example: https://gcollab-bxky.onrender.com/api/health).

> If your scripts differ (for example `npm run dev`), check the `scripts` section of each `package.json`.

---

## 7. Screenshots / Demonstration

**Live demo:** https://gcollab-1.onrender.com

<!-- Replace the paths below with your actual screenshots (e.g., put images in a /screenshots folder) -->

| Screen | Screenshot |
|---|---|
| Login / Sign up | [View screenshot](https://drive.google.com/file/d/1LAMMDFtKEoSYJgB9R0ZNr1VgLCjqNSFW/view?usp=drive_link) |
| Dashboard | [View screenshot](https://drive.google.com/file/d/1VOn3XhvtQLINSH82-6yRhaWGHHuvOVOf/view?usp=drive_link) |
| Create Project | [View screenshot](https://drive.google.com/file/d/15QJh55Svx_xCwms_1kYae1edx5eHIbCD/view?usp=drive_link) |
| Browse Projects & Join Requests | [View screenshot](https://drive.google.com/file/d/1XbUdE4S6qhyT7GtTnvLkj-ePjIUaEXk6/view?usp=drive_link) |
| Community Notice Board | [View screenshot](https://drive.google.com/file/d/1W3HfRmNLevMGmly5f5qFDJojKffYIPpf/view?usp=drive_link) |

---

## 8. AI Development Experience – Code0

I used the **Code0 VS Code Extension** ([Marketplace link](https://marketplace.visualstudio.com/items?itemName=frigga.code0)) inside VS Code to explore the codebase, plan the UI styling, and plan feature checks.

**How I used it:** Code0 helped speed up exploration and styling work. I did not rely on its output blindly: I checked the actual source files in the repo and manually tested the live workflows on the deployed app.

**Limitation I faced:** My Code0 credits ran out, so some of the suggested UI/dark-theme changes could not be applied or reflected in the live UI.

---

## 9. Specific Tasks Where Code0 Was Used

1. **Application understanding:** Walked through the folder layout, frontend components, routes, backend controllers, models, and middleware to understand how they connect. *Verified by reading the source files directly.*
2. **UI design improvement:** Mapped out a consistent dark theme and reviewed layout and visual suggestions. *Verified in the frontend app; not fully applied because credits were exhausted.*
3. **CSS development:** Used while editing `frontend/src/styles.css` (theme variables, background shades, surfaces, text colours, accent colours). *Verified by inspecting the stylesheet; changes are not fully reflected in the UI because credits ran out.*
4. **Codebase relationship analysis:** Used Code0's Graph view to trace links between frontend and backend modules (routes, controllers, models, utilities). *Cross-checked against the real directories and files.*
5. **Testing and verification planning:** Drafted a checklist covering routes and core features. *I then manually tested sign-up, login, project creation, project edits, data persistence, and join requests on the deployed app.*

---

## Debugging and Deployment Notes

While deploying, I resolved issues with:
- MongoDB Atlas connection strings and network access
- Deploying the backend service on Render
- Pointing frontend API calls to the live backend
- CORS rules between frontend and backend origins
- Client-side routing and Render deployment settings
- JavaScript syntax errors on the backend

## Known Limitations

- No automated test suite yet.
- Community comments, reactions, and polls still need final end-to-end verification.
- Database persistence was verified manually on the tested flows, not through automated integration tests.

## Future Improvements

- Add automated unit and integration tests
- Finish verification of community comments, reactions, and polls

---

## Author

**Banusai** – https://github.com/Banusai
