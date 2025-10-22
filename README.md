# Student Management System

A full-stack web application for managing student records with automatic grade calculation.

## Features

- Add new students with registration number, name, and subject marks
- Automatic calculation of total marks, average, and grade
- Display all students in a responsive card layout
- Delete student records
- Grade system: A+, A, B+, B, C, D, F based on average percentage

## Tech Stack

- **Frontend**: React.js
- **Backend**: Node.js with Express
- **Database**: MongoDB
- **Styling**: CSS3 with modern design

## Project Structure

```
├── frontend/          # React frontend
├── backend/           # Node.js backend
├── package.json       # Root package.json for scripts
└── README.md
```

## Installation & Setup

1. **Install dependencies for all parts:**
   ```bash
   npm run install-all
   ```

2. **Start MongoDB:**
   Make sure MongoDB is running on your system (default: localhost:27017)

3. **Run the application:**
   ```bash
   npm run dev
   ```
   This will start both frontend (http://localhost:3000) and backend (http://localhost:5000)

## Individual Setup

### Backend Setup
```bash
cd backend
npm install
npm run dev
```

### Frontend Setup
```bash
cd frontend
npm install
npm start
```

## API Endpoints

- `GET /api/students` - Get all students
- `POST /api/students` - Add new student
- `DELETE /api/students/:id` - Delete student

## Grade Calculation

- **A+**: 90-100%
- **A**: 80-89%
- **B+**: 70-79%
- **B**: 60-69%
- **C**: 50-59%
- **D**: 35-49%
- **F**: Below 35%

## Environment Variables

Create a `.env` file in the backend folder:
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/studentdb
```