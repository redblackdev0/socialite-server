# Next.js Backend API with MongoDB Atlas

A modern backend API built with [Next.js](https://nextjs.org) and [MongoDB Atlas](https://www.mongodb.com/cloud/atlas), using TypeScript and the App Router.

## Features

- REST API endpoints for User management
- MongoDB Atlas integration with Mongoose
- TypeScript for type safety
- ESLint and code quality tools
- Health check endpoint
- Error handling and validation

## Prerequisites

- Node.js 18+
- npm or yarn
- MongoDB Atlas account (free tier available at https://www.mongodb.com/cloud/atlas)

## Setup Instructions

### 1. Create MongoDB Atlas Cluster

1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a free account or sign in
3. Create a new project and cluster
4. Add a database user with username and password
5. Configure IP whitelist (or allow access from anywhere: 0.0.0.0/0)
6. Get your connection string from "Connect" → "Drivers"

### 2. Configure Environment Variables

Copy the example environment file and add your MongoDB URI:

```bash
cp .env.local.example .env.local
```

Edit `.env.local` and add your MongoDB connection string:

```env
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/<dbname>?retryWrites=true&w=majority
```

### 3. Install Dependencies

Dependencies are already installed, but if you need to reinstall:

```bash
npm install
```

### 4. Run the Development Server

```bash
npm run dev
```

The API will be available at `http://localhost:3000`

## API Endpoints

### Health Check
- **GET** `/api/health` - Check if API is running and connected to MongoDB

### Users
- **GET** `/api/users` - Get all users
- **POST** `/api/users` - Create a new user
- **GET** `/api/users/[id]` - Get a specific user
- **PUT** `/api/users/[id]` - Update a user
- **DELETE** `/api/users/[id]` - Delete a user

## Example API Requests

### Get All Users
```bash
curl http://localhost:3000/api/users
```

### Create a User
```bash
curl -X POST http://localhost:3000/api/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "password123"
  }'
```

### Get Specific User
```bash
curl http://localhost:3000/api/users/[USER_ID]
```

### Update User
```bash
curl -X PUT http://localhost:3000/api/users/[USER_ID] \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Jane Doe",
    "email": "jane@example.com"
  }'
```

### Delete User
```bash
curl -X DELETE http://localhost:3000/api/users/[USER_ID]
```

## Project Structure

```
src/
├── app/
│   └── api/
│       ├── users/
│       │   ├── route.ts          # Users list and create
│       │   └── [id]/
│       │       └── route.ts      # Individual user operations
│       └── health/
│           └── route.ts          # Health check endpoint
├── models/
│   └── User.ts                   # MongoDB User schema
└── lib/
    └── mongodb.ts                # MongoDB connection utility
```

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Mongoose Documentation](https://mongoosejs.com)
- [MongoDB Atlas Documentation](https://docs.atlas.mongodb.com)
