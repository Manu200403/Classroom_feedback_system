# Classroom Feedback System

## Overview

The **Classroom Feedback System** is a full-stack web application designed to simplify and digitize the process of collecting, storing, and analyzing student feedback for classroom sessions.

Traditional classroom feedback is often collected using paper forms or manually shared online forms. This makes it difficult for teachers to organize responses, separate feedback for different sessions, analyze ratings, and generate reports efficiently.

The system provides a **session-based QR feedback workflow** where teachers can create a classroom feedback session and generate a unique QR code. Students scan the QR code, access the corresponding feedback form, and submit their ratings and comments.

The submitted feedback is processed by a **Node.js and Express.js backend** and stored in **MongoDB** using Mongoose. Teachers can then view collected responses through the dashboard, analyze feedback using visualizations, and generate a structured report.

### Key Features

- Teacher Login / Signup
- Session-based classroom feedback
- QR code generation for each session
- Student feedback collection
- Rating and comment submission
- MongoDB data storage
- Feedback analytics
- Rating distribution visualization
- Student comments
- Downloadable feedback reports
- Session-wise feedback organization

---

## Problem Statement

Traditional classroom feedback systems have several limitations:

- Manual feedback collection is time-consuming.
- Paper-based feedback is difficult to organize and maintain.
- Feedback from different classes can become mixed together.
- Teachers need to manually analyze large numbers of responses.
- Students need a simple and quick way to provide feedback.
- Generating reports from raw feedback can require additional manual work.

The **Classroom Feedback System** addresses these problems by providing a centralized digital platform where classroom sessions can be created, feedback can be collected through QR codes, responses can be stored in MongoDB, and results can be analyzed through a teacher dashboard.

---

## Solution

The system follows a simple workflow:

```text
Teacher Login
      ↓
Create Classroom Session
      ↓
Generate Unique QR Code
      ↓
Students Scan QR Code
      ↓
Student Feedback Form
      ↓
Submit Rating + Comments
      ↓
Express.js Backend
      ↓
MongoDB Database
      ↓
Analytics
      ↓
Feedback Report
```

---

## Architecture

```text
                    Teacher
                       │
                       ▼
                Teacher Login
                       │
                       ▼
              Teacher Dashboard
                       │
                       ▼
             Create Feedback Session
                       │
                       ▼
               Generate QR Code
                       │
                       ▼
                Student Scans QR
                       │
                       ▼
              Student Feedback Form
                       │
                       ▼
                Submit Feedback
                       │
                       ▼
                Express.js Server
                       │
                       ▼
                  Mongoose
                       │
                       ▼
                    MongoDB
                       │
              ┌────────┴────────┐
              ▼                 ▼
          Analytics          Feedback
              │                 │
              └────────┬────────┘
                       ▼
                Teacher Dashboard
                       │
                       ▼
                Report Generation
```

---

## Processing Flow

```text
Teacher Login
      ↓
Create Feedback Session
      ↓
Generate QR Code
      ↓
Display / Share QR Code
      ↓
Student Scans QR Code
      ↓
Open Feedback Form
      ↓
Submit Rating + Comments
      ↓
Express.js Backend
      ↓
MongoDB Storage
      ↓
Retrieve Feedback
      ↓
Analyze Responses
      ↓
Teacher Dashboard
      ↓
Generate Report
```

---

# Stage Breakdown

## 1. Teacher Login

The system provides a dedicated teacher login and signup interface through which teachers can access the classroom feedback platform.

![Teacher Login](./Screenshots/teacher-login.jpg.png)

---

## 2. Teacher Dashboard

The teacher dashboard is the central interface for creating feedback sessions, managing sessions, generating QR codes, and accessing analytics.

![Teacher Dashboard](./Screenshots/teacher-dashboard.jpg.png)

---

## 3. Create Feedback Session

The teacher creates a feedback session by providing information such as:

- Class
- Section
- Subject
- Today's Topic

Each session receives a unique session ID.

This ensures that feedback from different classes and lectures remains separated and organized.

---

## 4. QR Code Generation

After creating a feedback session, the system generates a unique QR code associated with that session.

Students can scan the QR code using their mobile devices to directly access the feedback form.

This removes the need for students to manually enter URLs or session information.

### QR Code Example 1

![QR Code 1](./Screenshots/qr-code1.jpg.png)

### QR Code Example 2

![QR Code 2](./Screenshots/qr-code2.jpg.png)

### QR Code Example 3

![QR Code 3](./Screenshots/qr-code3.jpg.png)

### QR Code Example 4

![QR Code 4](./Screenshots/qr-code4.jpg.png)

---

## 5. Student Feedback

Students access the feedback interface through the QR code generated for the active session.

The feedback form allows students to indicate how well they understood the topic and optionally provide additional comments.

![Student Feedback](./Screenshots/student-feedback.jpg.png)

---

## 6. Feedback Submission

After completing the feedback form, the student submits the response.

The system displays a confirmation message after the feedback is successfully recorded.

![Feedback Submitted](./Screenshots/feedback-submitted.jpg.png)

---

## 7. MongoDB Data Storage

The application uses **MongoDB** as the persistent database.

The Node.js backend communicates with MongoDB using **Mongoose**.

The database stores teacher information, classroom session information, and student feedback.

### Teacher Data

![MongoDB Teacher](./Screenshots/mongodb-teacher.jpg.png)

### Session Data

![MongoDB Session](./Screenshots/mongodb-session.jpg.png)

### Feedback Data

![MongoDB Feedback](./Screenshots/mongodb-feedback.jpg.png)

---

## 8. Feedback Analytics

The analytics section provides teachers with a visual representation of the collected feedback.

The dashboard displays information such as:

- Total sessions
- Student responses
- Average rating
- Rating distribution
- Rating trend
- Student comments
- Feedback summary

![Analytics Dashboard](./Screenshots/analytics.png)

---

## 9. Report Generation

The system provides a downloadable feedback report containing:

- Session information
- Total responses
- Average rating
- Engagement information
- Visual analytics
- Feedback insights
- Actionable recommendations
- Representative student comments
- Final summary

### Report Page 1

![Report Page 1](./Screenshots/report-page1.jpg.png)

### Report Page 2

![Report Page 2](./Screenshots/report-page2.jpg.png)

---

## Session-Based Feedback Architecture

The core design of the application is based on individual feedback sessions.

```text
Teacher
   │
   ▼
Create Session
   │
   ▼
Session Information
   │
   ▼
Generate QR Code
   │
   ▼
Students Scan
   │
   ▼
Feedback Form
   │
   ▼
Submit Feedback
   │
   ▼
MongoDB
   │
   ▼
Session Analytics
   │
   ▼
Teacher Dashboard
   │
   ▼
Report
```

### Why Session-Based Feedback?

A session-based architecture provides a clear relationship between a classroom activity and its feedback responses.

It prevents feedback from different classes or lectures from being mixed together and makes it possible to analyze feedback on a session-by-session basis.

---

## Database Design

The application uses **MongoDB with Mongoose**.

### Database

```text
classroom_feedback
```

### MongoDB Connection

```text
mongodb://127.0.0.1:27017/classroom_feedback
```

### Logical Data Relationship

```text
Feedback Session
       │
       │ Session ID
       ▼
Student Feedback
       │
       ├── Rating
       ├── Comment
       └── Timestamp
```

---

## Data Flow

```text
Teacher
   │
   ▼
Create Feedback Session
   │
   ▼
Generate QR Code
   │
   ▼
Student
   │
   ▼
Feedback Form
   │
   ▼
Express.js API
   │
   ▼
Mongoose
   │
   ▼
MongoDB
   │
   ▼
Retrieve Feedback
   │
   ▼
Analytics
   │
   ▼
Report
```

---

## Components

| Component | Description |
|---|---|
| Teacher Login | Provides access to the teacher interface |
| Teacher Dashboard | Manages classroom feedback sessions |
| Session Manager | Creates and manages feedback sessions |
| QR Code Generator | Generates QR codes for active sessions |
| Student Feedback Interface | Allows students to submit ratings and comments |
| Express.js Server | Handles backend requests and application logic |
| Mongoose | Provides interaction between Node.js and MongoDB |
| MongoDB | Stores classroom sessions and feedback |
| Analytics Module | Processes collected feedback and displays statistics |
| Report Module | Presents feedback in a structured format |

---

## API Architecture

The Express.js server acts as the communication layer between the frontend and MongoDB.

```text
Frontend
   │
   │ HTTP Request
   ▼
Express.js Server
   │
   ├── Session Operations
   │
   ├── Feedback Operations
   │
   └── Analytics Operations
   │
   ▼
Mongoose
   │
   ▼
MongoDB
   │
   ▼
JSON Response
   │
   ▼
Frontend
```

The backend is responsible for:

- Creating feedback sessions
- Processing feedback submissions
- Storing feedback
- Retrieving feedback
- Providing data for analytics
- Supporting report generation

---

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML | Frontend structure |
| CSS | User interface styling |
| JavaScript | Frontend functionality |
| Node.js | Backend runtime |
| Express.js | Backend server and API handling |
| MongoDB | Persistent database |
| Mongoose | MongoDB object modeling |
| Chart.js | Feedback visualization |
| QR Code Library | QR code generation |

---

## Technology Selection

### Node.js

Node.js provides the backend runtime for building the web server and application logic.

### Express.js

Express.js is used for:

- HTTP request handling
- API routing
- Middleware
- Backend application logic
- Serving the application

### MongoDB

MongoDB stores classroom sessions and feedback responses using a document-oriented database structure.

### Mongoose

Mongoose provides the interface between the Node.js application and MongoDB, including schemas, models, queries, and database connections.

### QR Codes

QR codes provide a fast and convenient way for students to access the correct feedback session.

### Chart.js

Chart.js is used to visualize classroom feedback and make feedback statistics easier to understand.

---

## Analytics

The analytics component converts stored feedback into information that can be understood by teachers.

The system provides:

- Number of feedback responses
- Average rating
- Rating distribution
- Rating trend
- Student comments
- Session-level feedback

### Analytics Flow

```text
MongoDB Feedback
       ↓
Retrieve Session Responses
       ↓
Process Feedback
       ↓
Calculate Statistics
       ↓
Generate Visualization
       ↓
Display Analytics
```

---

## Report Generation

The report component provides a structured representation of the collected feedback.

```text
Feedback Responses
       ↓
Data Processing
       ↓
Feedback Statistics
       ↓
Student Comments
       ↓
Insights & Recommendations
       ↓
Report
```

The report provides teachers with a consolidated representation of classroom feedback.

---

## Key Engineering Decisions

### 1. Session-Based Feedback

A session-based approach was chosen instead of using a single permanent feedback form.

This provides:

- Separation between different classes
- Session-specific feedback
- Organized database records
- Easier analytics
- Better report generation

### 2. QR-Based Access

QR codes reduce the time required for students to access the feedback form.

Students can simply scan the displayed QR code instead of manually entering session information.

### 3. MongoDB

MongoDB was selected as the persistence layer because the application needs to store classroom sessions and feedback responses.

### 4. REST-Based Backend

The frontend communicates with the Express.js backend through HTTP requests, separating frontend presentation from backend processing and database operations.

### 5. Visual Analytics

Raw feedback records are converted into visual statistics so teachers can understand classroom feedback more efficiently.

---

## Challenges

### Frontend-Backend Integration

The frontend and backend need to communicate correctly while transferring session and feedback information.

### Session Management

Every feedback response must be associated with the correct classroom session.

### QR Code Workflow

The generated QR code must direct students to the appropriate feedback session.

### Database Integration

The application requires reliable communication between:

```text
Node.js
   ↓
Express.js
   ↓
Mongoose
   ↓
MongoDB
```

### Feedback Analytics

Raw feedback must be converted into meaningful information that can be quickly understood by teachers.

---

## Performance & Scalability

The current implementation is intended for classroom-scale usage.

For larger deployments, the system can be extended using multiple backend instances and database optimization.

```text
                  Load Balancer
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
      Node.js      Node.js      Node.js
      Server       Server       Server
          │            │            │
          └────────────┼────────────┘
                       ▼
                    MongoDB
```

### Possible Scaling Improvements

- Multiple Node.js backend instances
- Load balancing
- MongoDB indexing
- MongoDB replication
- Caching
- Rate limiting
- Centralized logging
- Cloud deployment
- Application monitoring

---

## Security Considerations

For production deployment, the system can be strengthened through:

- Secure teacher authentication
- Password hashing
- Environment variables for sensitive configuration
- Input validation
- Rate limiting
- HTTPS
- Secure HTTP headers
- Database access controls
- Session expiration
- Request logging

Sensitive configuration should not be committed to GitHub.

The project uses `.gitignore` to prevent files such as `.env` and `node_modules` from being committed.

---

## Project Structure

```text
Classroom_feedback_system/
│
├── Screenshots/
│   ├── analytics.png
│   ├── feedback-submitted.jpg.png
│   ├── mongodb-feedback.jpg.png
│   ├── mongodb-session.jpg.png
│   ├── mongodb-teacher.jpg.png
│   ├── qr-code1.jpg.png
│   ├── qr-code2.jpg.png
│   ├── qr-code3.jpg.png
│   ├── qr-code4.jpg.png
│   ├── report-page1.jpg.png
│   ├── report-page2.jpg.png
│   ├── student-feedback.jpg.png
│   ├── teacher-dashboard.jpg.png
│   └── teacher-login.jpg.png
│
├── feedback.html
├── index.html
├── logo.jpeg
├── script.js
├── server.js
├── styles.css
├── package.json
├── package-lock.json
├── .gitignore
└── README.md
```

---

## Setup & Usage

### Requirements

- Node.js
- npm
- MongoDB Community Server
- Modern web browser

### 1. Clone the Repository

```bash
git clone https://github.com/Manu200403/Classroom_feedback_system.git
```

### 2. Navigate to the Project

```bash
cd Classroom_feedback_system
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start MongoDB

Make sure MongoDB Community Server is running locally.

The application uses:

```text
mongodb://127.0.0.1:27017/classroom_feedback
```

### 5. Start the Server

```bash
node server.js
```

The application runs at:

```text
http://localhost:3000
```

Open the URL in a browser to access the application.

---

## Local Execution Flow

```text
MongoDB Running
      ↓
npm install
      ↓
node server.js
      ↓
Express Server Starts
      ↓
MongoDB Connection Established
      ↓
Open localhost:3000
      ↓
Teacher Creates Session
      ↓
QR Code Generated
      ↓
Students Submit Feedback
      ↓
Feedback Stored in MongoDB
      ↓
Teacher Views Analytics
      ↓
Report Generated
```

---

## Advantages

- Digital replacement for manual classroom feedback
- QR-based feedback collection
- Session-specific feedback organization
- Centralized MongoDB storage
- Faster student feedback submission
- Visual feedback analytics
- Structured classroom reports
- Simple teacher workflow
- Simple student workflow
- Easy local deployment

---

## Current Limitations

- The current setup uses a local MongoDB instance.
- The Node.js server must be running for the application to work.
- Cloud deployment is not included in the local setup.
- Analytics can be extended with more advanced statistical analysis.
- Authentication and authorization can be strengthened for production use.
- Session expiration can be added for better control of active sessions.
- Large-scale deployment would require additional infrastructure.

---

## Future Work

### 1. Cloud Deployment

Deploy the backend using a cloud platform and use MongoDB Atlas for cloud database hosting.

```text
Frontend
   ↓
Cloud Hosting
   ↓
Express.js Backend
   ↓
MongoDB Atlas
```

### 2. Stronger Authentication

Implement stronger teacher authentication and authorization mechanisms.

### 3. Anonymous Feedback

Allow students to submit feedback anonymously while maintaining session-level tracking.

### 4. Real-Time Analytics

Use WebSockets or Socket.IO to update the teacher dashboard whenever new feedback is received.

### 5. Session Expiration

Automatically close feedback sessions after a configurable duration.

### 6. Historical Analytics

Allow teachers to compare feedback across:

- Different sessions
- Subjects
- Classes
- Semesters

### 7. AI-Based Feedback Analysis

An AI-based module could be added in the future to identify:

- Common complaints
- Positive feedback
- Teaching strengths
- Areas for improvement
- Recurring student concerns

### 8. Advanced Reports

Add export options such as:

- PDF
- Excel
- CSV

---

# Project Screenshots

## Teacher Login

Teachers can access the Classroom Feedback System through the teacher login interface.

![Teacher Login](./Screenshots/teacher-login.jpg.png)

---

## Teacher Dashboard

The teacher dashboard is the central interface for creating feedback sessions, managing sessions, generating QR codes, and accessing analytics.

![Teacher Dashboard](./Screenshots/teacher-dashboard.jpg.png)

---

## QR Code Generation

After creating a feedback session, the system generates a unique QR code associated with that session.

Students can scan the QR code using their mobile devices to directly access the feedback form.

### QR Code 1

![QR Code 1](./Screenshots/qr-code1.jpg.png)

### QR Code 2

![QR Code 2](./Screenshots/qr-code2.jpg.png)

### QR Code 3

![QR Code 3](./Screenshots/qr-code3.jpg.png)

### QR Code 4

![QR Code 4](./Screenshots/qr-code4.jpg.png)

---

## Student Feedback Interface

Students can scan the generated QR code and access the feedback form for the active classroom session.

They can provide their understanding level and additional comments.

![Student Feedback](./Screenshots/student-feedback.jpg.png)

---

## Feedback Submission

After submitting the response, the student receives a confirmation indicating that the feedback has been successfully recorded.

![Feedback Submitted](./Screenshots/feedback-submitted.jpg.png)

---

## MongoDB Database

The submitted teacher, session, and feedback information is stored in MongoDB.

### Teacher Data

![MongoDB Teacher](./Screenshots/mongodb-teacher.jpg.png)

### Session Data

![MongoDB Session](./Screenshots/mongodb-session.jpg.png)

### Feedback Data

![MongoDB Feedback](./Screenshots/mongodb-feedback.jpg.png)

---

## Analytics Dashboard

The analytics dashboard provides an overview of collected responses, average rating, rating distribution, rating trends, and student comments.

![Analytics Dashboard](./Screenshots/analytics.png)

---

## Generated Feedback Report

The system generates a structured report containing session information, response statistics, visual analytics, feedback insights, recommendations, student comments, and a final summary.

### Report Page 1

![Report Page 1](./Screenshots/report-page1.jpg.png)

### Report Page 2

![Report Page 2](./Screenshots/report-page2.jpg.png)

---

## Example User Journey

```text
                     Teacher
                        │
                        ▼
                  Teacher Login
                        │
                        ▼
                Create Feedback Session
                        │
                        ▼
                 Generate QR Code
                        │
                        ▼
              Display QR to Students
                        │
                        ▼
                  Student Scan
                        │
                        ▼
                Feedback Form
                        │
                        ▼
              Rating + Comments
                        │
                        ▼
                Express.js API
                        │
                        ▼
                    MongoDB
                        │
                        ▼
                   Analytics
                        │
                        ▼
                     Report
```

---

## Learning Outcomes

This project provided hands-on experience with:

- Full-stack web application development
- Node.js backend development
- Express.js
- REST API development
- MongoDB
- Mongoose
- Database design
- Frontend-backend integration
- QR code generation
- Session-based application design
- Data visualization
- Feedback analytics
- Report generation
- Git and GitHub
- Local application deployment
- Debugging and troubleshooting

---

## Future Production Architecture

```text
                         Users
                           │
                           ▼
                    Load Balancer
                           │
             ┌─────────────┴─────────────┐
             ▼                           ▼
        Backend API                 Backend API
             │                           │
             └─────────────┬─────────────┘
                           ▼
                        MongoDB
                           │
                  ┌────────┴────────┐
                  ▼                 ▼
              Analytics          Reports
               Service           Service
```

This architecture could allow the application to support a larger number of teachers, students, classroom sessions, and feedback responses.

---

## Conclusion

The **Classroom Feedback System** provides a practical solution for digitizing classroom feedback collection.

By combining **QR-based session access, Node.js, Express.js, MongoDB, Mongoose, and visual analytics**, the system simplifies the complete feedback lifecycle from session creation and student submission to database storage, analysis, and report generation.

The modular architecture also provides a foundation for future improvements such as cloud deployment, real-time analytics, historical comparison, stronger authentication, advanced reporting, and AI-powered feedback analysis.

---

## Author

**Manu M**

Computer Science Student

GitHub: [Manu200403](https://github.com/Manu200403/Classroom_feedback_system)

---

## Project Highlights

- Full-stack classroom feedback platform
- QR-based feedback collection
- Session-based feedback management
- Node.js + Express.js backend
- MongoDB + Mongoose database
- Teacher dashboard
- Student feedback interface
- Feedback analytics
- Structured report generation
- Scalable architecture for future enhancements

---

**Tech Stack:** Node.js • Express.js • MongoDB • Mongoose • HTML • CSS • JavaScript • Chart.js • QR Code
