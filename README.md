## Add README to GitHub:

1. Go to your GitHub repo in the browser
2. Click **"Add a README"** button or **"Add file" → "Create new file"**
3. Name it `README.md`
4. Paste this content:

---

```markdown
# Smart Task Manager

A full-stack task management application built with React, Node.js, and MongoDB.

## Features
- User Registration and Login with JWT authentication
- Create, Read, Update, Delete tasks
- Filter tasks by status and priority
- Secure password hashing with bcrypt

## Tech Stack
- **Frontend:** React.js
- **Backend:** Node.js, Express.js
- **Database:** MongoDB
- **Authentication:** JWT

## Prerequisites
- Node.js (v14 or higher)
- MongoDB
- Postman (for API testing)

## How to Run

### 1. Start MongoDB
```bash
mongod
```

### 2. Start Backend
```bash
cd backend
npm install
npm start
```

### 3. Start Frontend
```bash
cd frontend
npm install
npm start
```

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/register | Register user |
| POST | /api/auth/login | Login user |
| POST | /api/tasks | Create task |
| GET | /api/tasks | Get all tasks |
| GET | /api/tasks/filter | Filter tasks |
| PUT | /api/tasks/:id | Update task |
| DELETE | /api/tasks/:id | Delete task |


5. Scroll down, click **"Commit changes"**

Done! Your project now looks very professio
