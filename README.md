# CipherSQLStudio — SQL Learning Platform

## Project Overview

CipherSQLStudio is a browser-based SQL learning platform where students can practice SQL queries on pre-configured assignments. The system provides real-time query execution and intelligent hints to guide users in solving SQL problems.

The goal of this project is to provide an interactive environment where users can learn SQL concepts by writing and testing queries.

---

## Features Implemented

### 1. Assignment Listing Page
- Displays all SQL assignments
- Shows assignment title, difficulty and description
- Allows users to select an assignment

### 2. Assignment Attempt Interface
- Question panel showing assignment details
- Schema viewer showing table structure and sample data
- SQL editor for writing queries
- Query execution results panel
- Hint generation using LLM API

### 3. Query Execution Engine
- Executes SQL queries on PostgreSQL sandbox database
- Returns query results or errors
- Validates queries before execution

### 4. LLM Hint System
- Provides hints to guide students
- Does not provide complete solutions
- Uses prompt engineering to ensure learning-focused responses

---

## Tech Stack

### Frontend
- React.js
- SCSS (mobile-first responsive design)
- Monaco SQL Editor
- Axios for API calls

### Backend
- Node.js
- Express.js
- PostgreSQL (SQL execution)
- MongoDB (assignment storage)

### AI Integration
- OpenAI / Gemini / Anthropic API (configurable)

---

## Project Architecture

User → React Frontend → Express Backend → Database / LLM API → Response → UI Update

### Data Flow
1. User selects assignment → frontend requests assignments from backend.
2. Backend fetches assignment data from MongoDB.
3. User executes SQL → backend executes query on PostgreSQL.
4. Results returned and displayed.
5. User requests hint → backend calls LLM API → hint displayed.

---

## Installation and Setup

### 1. Clone Repository

git clone <repo-url>
cd CipherSQLStudio



---

### 2. Install Frontend Dependencies

cd client
npm install

---

### 3. Install Backend Dependencies

cd server
npm install

---

### 4. Configure Environment Variables

Create `.env` inside `server` folder using `.env.example`.

Required variables:

PORT=5000
POSTGRES_HOST=localhost
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_password
POSTGRES_DB=cipher_sql_sandbox
MONGODB_URI=mongodb://localhost:27017/cipher_sql_studio
OPENAI_API_KEY=your_api_key

---

### 5. Start Backend

cd server
node src/server.js

---

### 6. Start Frontend

cd client
npm run dev

Open:

[http://localhost:5173](http://localhost:5173)

---

## API Endpoints

### Assignments
- `GET /api/assignments` → fetch assignments

### Query Execution
- `POST /api/execute` → execute SQL query

### Hint Generation
- `POST /api/hints` → generate hint using LLM

### Health Check
- `GET /api/health`

---

## Technology Choices

- **React** used for building interactive UI.
- **Express** used for backend API handling.
- **PostgreSQL** used as sandbox SQL execution engine.
- **MongoDB** used to store assignment metadata.
- **LLM API** used to provide intelligent hints to guide students.

---

## LLM Hint Design

The system sends the assignment question and user's query to the LLM.  
The prompt instructs the model to:

- provide hints only
- avoid giving full solutions
- guide conceptually
- keep response concise

This ensures students learn instead of copying answers.

---

## Future Improvements

- User authentication system
- Saving user query attempts
- Enhanced query validation
- Better UI improvements

---

