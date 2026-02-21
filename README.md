# College Course Portal - Online Student Course Selection and Scheduling System

A complete React.js front-end application for managing student course registration with a realistic college portal design.

## 🎓 System Overview

This is a full-featured college course management system with:
- **Blue and white theme** - Professional college portal look
- **Simple, realistic design** - Basic tables, no fancy animations
- **Conflict detection** - Automatic schedule conflict checking
- **Role-based access** - Separate interfaces for Students and Admins

## 📋 Features

### Student Features
- Register/Login with CAPTCHA verification
- View available courses in table format
- Enroll in courses with conflict detection
- View weekly timetable grid
- Drop courses
- Track total credits

### Admin Features
- Add new courses
- Update course details
- Delete courses
- Assign faculty and timings
- View student registrations
- Track enrollment statistics

## 🛠️ Technologies Used

- **Frontend**: React.js (Functional Components + Hooks)
- **Routing**: React Router v6
- **Styling**: Custom CSS (Blue & White Theme)
- **Data**: JSON (Structured like MySQL/MongoDB tables)

## 📁 Project Structure

```
src/
├── components/
│   ├── Navbar.js          # Top navigation bar
│   └── Sidebar.js         # Side navigation menu
├── pages/
│   ├── StartPage.js       # Landing page with "Get Started"
│   ├── Signup.js          # User registration
│   ├── Login.js           # Login with CAPTCHA
│   ├── StudentDashboard.js    # Student overview
│   ├── CourseList.js      # Browse and enroll courses
│   ├── Timetable.js       # Weekly schedule grid
│   ├── AdminDashboard.js  # Admin overview
│   ├── ManageCourses.js   # Add/Edit/Delete courses
│   └── Registrations.js   # View student enrollments
├── data/
│   └── data.json          # Database-like JSON structure
├── App.js                 # Main app with routing
├── App.css                # Blue & white theme styling
└── index.js               # Entry point
```

## 🚀 Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Steps to Run

1. **Navigate to project folder**
   ```bash
   cd college-portal
   ```

2. **Install dependencies** (already done)
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm start
   ```

4. **Open in browser**
   - Automatically opens at `http://localhost:3000`
   - Or manually navigate to `http://localhost:3000`

## 🔐 Demo Credentials

### Student Account
- Username: `student1`
- Password: `pass123`
- Role: Student

### Admin Account
- Username: `admin`
- Password: `admin123`
- Role: Admin

**Note**: CAPTCHA is randomly generated - just type what you see!

## 📊 System Workflow

1. **Student logs in** → Redirected to Student Dashboard
2. **Views available courses** → Course List page with table
3. **Selects courses** → Click "Enroll" button
4. **System checks conflicts** → Automatic detection
5. **If conflict** → Warning popup with details
6. **If no conflict** → Course added to timetable
7. **Admin manages** → Add/Edit/Delete courses and view registrations

## ⚠️ Schedule Conflict Logic

Two courses conflict if they share a common day AND their times overlap:

```javascript
NewCourse.start < ExistingCourse.end 
AND 
NewCourse.end > ExistingCourse.start
```

**Example:**
- Course A: Monday 9:00-10:30
- Course B: Monday 10:00-11:30
- **Result**: CONFLICT (overlaps 10:00-10:30)

## 🎨 UI Design

- **Theme**: Blue (#003366, #0066cc) and White
- **Layout**: Navbar + Sidebar + Content Area
- **Tables**: Simple bordered tables for data
- **Timetable**: Weekly grid (Monday-Friday, 8:00-15:00)
- **Responsive**: Optimized for laptop screens
- **No animations**: Clean, professional look

## 📄 Pages Overview

1. **Start Page** - Welcome screen with "Get Started" button
2. **Signup Page** - New user registration form
3. **Login Page** - Authentication with CAPTCHA
4. **Student Dashboard** - Overview of enrolled courses and credits
5. **Course List** - Table of all available courses with enroll button
6. **My Timetable** - Weekly grid view + enrolled courses table
7. **Admin Dashboard** - Statistics and course overview
8. **Manage Courses** - Add/Edit/Delete courses form
9. **Student Registrations** - View enrollments per course

## 🗄️ Data Structure

JSON data is structured like database tables:

```json
{
  "users": [
    {
      "id": 1,
      "username": "student1",
      "password": "pass123",
      "role": "student",
      "name": "John Doe",
      "email": "john@college.edu",
      "enrolledCourses": []
    }
  ],
  "courses": [
    {
      "id": 1,
      "code": "CS101",
      "name": "Introduction to Programming",
      "faculty": "Dr. Smith",
      "credits": 3,
      "days": ["Monday", "Wednesday"],
      "startTime": "09:00",
      "endTime": "10:30",
      "capacity": 40,
      "enrolled": 25,
      "semester": "Fall 2024"
    }
  ]
}
```

## 🔧 Build for Production

```bash
npm run build
```

Creates optimized production build in `build/` folder.

## 📦 Deployment

### Deploy to Vercel

1. Install Vercel CLI:
   ```bash
   npm install -g vercel
   ```

2. Login:
   ```bash
   vercel login
   ```

3. Deploy:
   ```bash
   vercel --prod
   ```

### Deploy to Netlify

1. Build the project:
   ```bash
   npm run build
   ```

2. Drag and drop the `build/` folder to Netlify

## 🐛 Troubleshooting

**Port already in use:**
```bash
npx kill-port 3000
```

**Module not found:**
```bash
rm -rf node_modules package-lock.json
npm install
```

**CAPTCHA not showing:**
- Refresh the page
- Check browser console for errors

## 📝 Key Features Implemented

✅ Start page with "Get Started" button  
✅ Signup page with role selection  
✅ Login page with CAPTCHA verification  
✅ Student dashboard with statistics  
✅ Course list with enrollment functionality  
✅ Schedule conflict detection with popup warning  
✅ Weekly timetable grid view  
✅ Admin dashboard with overview  
✅ Course management (Add/Edit/Delete)  
✅ Student registration tracking  
✅ Blue and white college portal theme  
✅ Navbar + Sidebar layout  
✅ Simple table-based design  
✅ Responsive for laptop screens  

## 🎯 Expected Output

- ✅ Students get clear timetable grid
- ✅ No overlapping classes (with warnings)
- ✅ Easy course registration process
- ✅ Admin can manage courses easily
- ✅ Professional college portal look
- ✅ Simple and realistic design

## 📧 Support

For issues or questions, check the browser console for error messages.

## 📄 License

MIT License - Free for educational use

---

**Created with React.js** - A complete college course management system
