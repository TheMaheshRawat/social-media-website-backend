# Social Media Backend API

A comprehensive backend for a social media platform built with Node.js, Express, MongoDB, and Redis. The API supports authentication, posts, comments, follows, notifications, and caching.

## Table of Contents

- [Features](#features)
- [Technology Stack](#technology-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running](#running)
- [Testing](#testing)
- [Continuous Integration](#continuous-integration)
- [Docker](#docker)
- [API Reference](#api-reference)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [License](#license)

## Features

- User registration and login with JWT authentication
- Profile update, password change, and account deactivation
- Create, read, update, and delete posts
- Like, share, and comment on posts
- Follow/unfollow users and manage follow requests
- Notification delivery for likes, comments, follows, and mentions
- Redis caching for feed and popular content
- Input validation and rate limiting for improved security
- CORS and Helmet security middleware

## Technology Stack

- **Backend**: Node.js, Express.js
- **Database**: MongoDB with Mongoose
- **Caching**: Redis
- **Authentication**: JWT
- **Validation**: express-validator
- **Security**: Helmet, CORS, express-rate-limit

## Prerequisites

- Node.js v14 or higher
- MongoDB v4.4 or higher
- Redis v6 or higher
- npm or yarn

## Installation

```bash
git clone <repository-url>
cd social-media-backend
npm install
```

## Configuration

Copy the example file and update the values:

```bash
cp .env.example .env
```

Required variables:

```env
PORT=3000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/social-media-db
REDIS_URL=redis://localhost:6379
JWT_SECRET=your-jwt-secret
JWT_EXPIRE=7d
FRONTEND_URL=http://localhost:3000
```

## Running

Start the app in development mode:

```bash
npm run dev
```

For production mode:

```bash
npm start
```

## Testing

Run the test suite:

```bash
npm test
```

For watch mode:

```bash
npm run test:watch
```

## Continuous Integration

This project includes a GitHub Actions workflow at `.github/workflows/ci.yml` that installs dependencies, runs linting, and executes tests on push and pull requests to `main`.

## Docker

Start the full stack with Docker Compose:

```bash
docker-compose up --build
```

The API will be available at `http://localhost:3000`.

## API Reference

### Auth

| Method | Route | Description |
| --- | --- | --- |
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login and receive a JWT |
| GET | `/api/auth/profile` | Get authenticated user profile |
| PUT | `/api/auth/profile` | Update authenticated user profile |
| PUT | `/api/auth/change-password` | Change user password |
| DELETE | `/api/auth/deactivate` | Deactivate authenticated account |
| GET | `/api/auth/users` | List users |
| GET | `/api/auth/users/:identifier` | Get a user by ID or username |

### Posts

| Method | Route | Description |
| --- | --- | --- |
| GET | `/api/posts` | Get feed posts |
| GET | `/api/posts/popular` | Get popular posts |
| GET | `/api/posts/user/:userId` | Get posts for a specific user |
| GET | `/api/posts/:id` | Get a single post |
| POST | `/api/posts` | Create a post |
| PUT | `/api/posts/:id` | Update a post |
| DELETE | `/api/posts/:id` | Delete a post |
| POST | `/api/posts/:id/like` | Like a post |
| POST | `/api/posts/:id/share` | Share a post |

### Comments

| Method | Route | Description |
| --- | --- | --- |
| POST | `/api/comments/posts/:postId/comments` | Create a comment |
| GET | `/api/comments/posts/:postId/comments` | List comments for a post |
| PUT | `/api/comments/:id` | Update a comment |
| DELETE | `/api/comments/:id` | Delete a comment |
| POST | `/api/comments/:id/like` | Like a comment |

### Follow

| Method | Route | Description |
| --- | --- | --- |
| POST | `/api/follow/:userId` | Follow a user |
| DELETE | `/api/follow/:userId` | Unfollow a user |
| PUT | `/api/follow/:userId/accept` | Accept a follow request |
| PUT | `/api/follow/:userId/reject` | Reject a follow request |
| GET | `/api/follow/:userId/followers` | Get followers for a user |
| GET | `/api/follow/:userId/following` | Get accounts a user is following |
| GET | `/api/follow/:userId/status` | Get follow status |
| GET | `/api/follow/requests` | List follow requests |

### Notifications

| Method | Route | Description |
| --- | --- | --- |
| GET | `/api/notifications` | List notifications |
| GET | `/api/notifications/stats` | Get notification stats |
| PUT | `/api/notifications/:id/read` | Mark a notification as read |
| PUT | `/api/notifications/read-all` | Mark all notifications as read |
| DELETE | `/api/notifications/:id` | Delete a notification |

## Architecture

Client → API Server → MongoDB
                     → Redis

- **API Server**: Node.js + Express
- **Database**: MongoDB via Mongoose
- **Cache**: Redis for feed and popular content

## Project Structure

```
social-media-backend/
├── config/
│   ├── database.js
│   └── validateEnv.js
├── controllers/
│   ├── authController.js
│   ├── commentController.js
│   ├── followController.js
│   ├── notificationController.js
│   └── postController.js
├── middleware/
│   ├── auth.js
│   └── validation.js
├── models/
│   ├── Comment.js
│   ├── Follow.js
│   ├── Like.js
│   ├── Notification.js
│   ├── Post.js
│   └── User.js
├── routes/
│   ├── auth.js
│   ├── comments.js
│   ├── follow.js
│   ├── index.js
│   ├── notifications.js
│   └── posts.js
├── tests/
│   ├── api.test.js
│   └── server.test.js
├── .dockerignore
├── .env.example
├── Dockerfile
├── docker-compose.yml
├── package.json
├── README.md
└── server.js
```

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
