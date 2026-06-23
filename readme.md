# Social Media Platform

A full-stack Social Media Platform built using Express.js, MySQL, HTML, CSS, and JavaScript.

## Features

* User Registration & Login
* JWT Authentication
* User Profiles
* Create Posts
* View Posts Feed
* Like System
* Comment System
* Follow Users
* Responsive UI
* MySQL Database Integration

## Tech Stack

### Frontend

* HTML5
* CSS3
* Bootstrap 5
* JavaScript

### Backend

* Node.js
* Express.js
* JWT Authentication
* bcryptjs

### Database

* MySQL

## Project Structure

```text
Social_Media_App/
│
├── backend/
│   ├── config/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── .env
│   ├── package.json
│   └── server.js
│
└── frontend/
    ├── app.js
    ├── style.css
    ├── index.html
    ├── login.html
    ├── register.html
    └── profile.html
```

## Installation

### Clone Repository

```bash
git clone <repository-url>
cd Social_Media_App
```

### Install Backend Dependencies

```bash
cd backend
npm install
```

### Configure Environment Variables

Create a `.env` file:

```env
PORT=5000

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=social_media

JWT_SECRET=mysecretkey123
```

### Start Server

```bash
npm run dev
```

### Open Frontend

Open:

```text
frontend/login.html
```

or use VS Code Live Server.

## API Endpoints

### Authentication

* POST /api/auth/register
* POST /api/auth/login

### Users

* GET /api/users/profile
* PUT /api/users/profile

### Posts

* POST /api/posts
* GET /api/posts

### Comments

* POST /api/comments/:postId

### Likes

* POST /api/likes/:postId
* DELETE /api/likes/:postId

### Follow

* POST /api/follow/:id

## Future Enhancements

* Real-time Notifications
* Image Uploads
* Dark Mode
* Search Users
* WebSocket Integration
* Mobile App Version

## Author

Rekha Gadige
