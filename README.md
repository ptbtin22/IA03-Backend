# User Registration Backend API

NestJS backend with MongoDB for user registration.

## Tech Stack

- NestJS + TypeScript
- MongoDB + Mongoose
- bcrypt (password hashing)
- class-validator (validation)

## Quick Start

### 1. Install Dependencies
```bash
npm install
```

### 2. Environment Setup
Create `.env` file:
```env
MONGODB_URI=mongodb://localhost:27017/myapp
PORT=3000
FRONTEND_URL=http://localhost:5173
NODE_ENV=development
```

### 3. Run Application
```bash
# Development
npm run start:dev

# Production
npm run build
npm run start:prod
```

Server runs at `http://localhost:3000`

## API Endpoints

### `POST /users/register`
Register a new user.

**Request:**
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Success (201):**
```json
{
  "message": "User registered successfully",
  "user": {
    "_id": "...",
    "email": "user@example.com",
    "createdAt": "2025-11-09T04:31:45.047Z"
  }
}
```

**Errors:**
- `400` - Invalid email/password
- `409` - Email already exists

## Testing

```bash
# Test registration
curl -X POST http://localhost:3000/users/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123"}'
```

## Deployment

**Render/Railway:**
1. Set environment variables: `MONGODB_URI`, `PORT`, `FRONTEND_URL`
2. Build command: `npm install; npm run build`
3. Start command: `npm run start:prod`

**Live Demo:** https://ia03-backend-mfbg.onrender.com

## License

MIT
