# CSIR WebApp

A full-stack web application with Angular frontend and Node.js/Express backend.

## Project Structure

```
csir-webapp/
├── backend/          # Node.js/Express API
│   ├── src/
│   │   └── server.ts
│   ├── package.json
│   └── tsconfig.json
├── frontend/         # Angular application
│   ├── src/
│   │   ├── app/
│   │   ├── index.html
│   │   └── main.ts
│   ├── angular.json
│   ├── package.json
│   └── tsconfig.json
├── package.json      # Root package.json for concurrent scripts
└── README.md
```

## Prerequisites

- Node.js 18+ 
- npm 9+

## Installation

Install all dependencies:

```bash
npm run install-all
```

Or install individually:

```bash
# Backend
cd backend
npm install

# Frontend
cd frontend
npm install
```

## Development

Run both frontend and backend concurrently:

```bash
npm start
```

Or run separately:

```bash
# Terminal 1 - Backend
npm run backend

# Terminal 2 - Frontend
npm run frontend
```

### Backend

- Runs on `http://localhost:5000`
- API endpoints available at `/api/*`

### Frontend

- Runs on `http://localhost:4200`
- Connects to backend API on port 5000

## Building

Build both applications:

```bash
npm run build
```

Build individually:

```bash
# Backend
npm run backend:build

# Frontend
npm run frontend:build
```

## Environment Configuration

### Backend

Create a `.env` file in the `backend` directory (copy from `.env.example`):

```env
PORT=5000
NODE_ENV=development
```

## API Endpoints

- `GET /` - Welcome message
- `GET /api/health` - Health check

## Technologies Used

### Backend
- Express.js
- TypeScript
- Node.js

### Frontend
- Angular 17+
- TypeScript
- RxJS

## License

ISC
