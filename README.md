# LearnHub – Your Center for Skill Enhancement

**LearnHub** is a full-stack **online learning platform** built using the **MERN stack (MongoDB, Express.js, React.js, Node.js)**.  
The platform supports three distinct user roles—**Student, Teacher, and Admin**—and provides a structured environment for course creation, enrollment, and platform-wide monitoring.

---

## Project Overview

LearnHub is designed to simulate a real-world e-learning system where instructors can publish courses, students can enroll and manage their learning, and administrators can monitor platform activity. The application focuses on role-based access control, scalability, and a responsive user experience.

---

## Key Features

### Student
- User registration and authentication
- Browse all available courses
- Filter courses by **All / Free / Paid**
- Enroll in courses with a single click
- View enrolled courses in a personalized dashboard
- Resume learning at any time

### Teacher
- Create and delete courses
- Upload course details including video, description, and price
- View enrollment count for each course

### Admin
- Access a dedicated admin dashboard at `/admin/dashboard`
- View total number of students, teachers, and courses
- Monitor total revenue generated from enrollments (based on course price)
- View detailed course information including instructor name and enrollments

---

## Tech Stack

| Layer | Technologies |
|------|-------------|
| Frontend | React.js, Vite, Tailwind CSS, Bootstrap, Material UI |
| Backend | Node.js, Express.js |
| Database | MongoDB with Mongoose |
| Authentication | JWT (JSON Web Tokens) |
| File Uploads | Multer (for course videos) |
| UI Libraries | Bootstrap, Ant Design, Material UI |

---

## Application Flow

1. Students register and browse available courses.
2. Courses can be filtered by pricing type.
3. Students enroll in courses and access them from their dashboard.
4. Teachers create and manage courses and monitor enrollments.
5. Admins track platform-wide statistics and revenue metrics.

---

## Core Functional Modules

- Role-based authentication and authorization
- Protected routes for Student, Teacher, and Admin
- RESTful APIs for users, courses, and enrollments
- Course management and enrollment tracking
- File upload handling using Multer
- Dashboard-based UI separation for each role

---

## Demo Link

https://drive.google.com/file/d/1q6X1rG0WTpSlsfoq-y75QU_797gu7oEv/view?usp=drive_link

---

## Installation & Setup

```bash
git clone https://github.com/AmarShaik/LearnHub-Your-Center-for-Skil-Enhancement.git

cd frontend
npm install
npm run dev

cd ../backend
npm install
npm start
