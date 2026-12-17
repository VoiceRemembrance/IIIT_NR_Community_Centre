# IIIT NR Community Centre

IIIT NR Community Centre is a mobile application developed to bring students and campus activities together on one platform. It provides facilities to explore clubs, participate in events, access academic resources, read announcements and interact with other students.

The application has a separate backend and database to manage accounts and store information. It is designed for students and administrators.

---

## 1. Problem Statement

In many colleges, information about clubs, events, announcements and academic activities is scattered across different platforms and communication channels.

This creates several difficulties:

- Students may miss important announcements and campus updates.
- Finding clubs and extracurricular activities can be difficult.
- Information about upcoming events is not always easily accessible.
- Academic resources may be scattered across different sources.
- Students lack a centralized platform to interact and share information.
- Managing campus activities and student information can become complicated.

There is a need for a single platform where students can access important campus information and participate in community activities.

## 2. Solution & Features

Campus Community Centre aims to solve these problems by providing a centralized mobile application for campus-related activities.

### Main Features

**1. Student Registration and Login**
- Students can create accounts using their name, email and password.
- Existing users can log in and log out.
- Password recovery and reset functionality is provided through the application.
- Student accounts are assigned the STUDENT role by default.

**2. Campus Clubs**
- Browse available clubs.
- Search clubs by name.
- View club descriptions and membership information.
- Join and leave clubs.
- View the number of club members.

**3. Campus Events**
- Browse upcoming and past events.
- Search events.
- View event details, venue and schedule.
- Register for events.
- Cancel event registrations.
- View personal event registrations.

**4. Announcements**
- View campus announcements.
- Read complete announcement details.
- Search announcements.
- View published campus updates.

**5. Academic Resources**
- Browse academic resources.
- Search resources.
- Filter resources by category.
- Open available study materials and documents.

**6. Student Discussions**
- Create discussion posts.
- View discussions created by other students.
- Comment on discussions.
- Edit and delete personal discussions and comments.
- Search discussions.

**7. Bookmarks**
- Save clubs, events, announcements, resources and discussions.
- View saved items in one place.
- Filter bookmarks by category.
- Remove saved items.

**8. Notifications**
- View personal notifications.
- Identify read and unread notifications.
- Mark notifications as read.
- Mark all notifications as read.
- Delete notifications.

**9. Student Profile**
- View personal name and email.
- View account role.
- Sign out securely.

**10. Administrator Section**

An administrator dashboard screen exists, with an initial overview of students, clubs, events and announcements.

However, the current dashboard is a UI preview. Actual administrative management operations and live analytics are not implemented in the provided source code.

---

## 3. Technology Stack

The application uses the following technologies:

| Technology | Purpose | Why It Is Used |
|---|---|---|
| React Native | Mobile application development | Allows the application to run on Android and iOS. |
| Expo | Mobile development platform | Simplifies application development, testing and building. |
| TypeScript | Programming language | Helps identify coding errors and makes the application easier to maintain. |
| Node.js | Backend runtime | Runs the application server. |
| Express.js | Backend framework | Handles requests and provides API endpoints. |
| PostgreSQL | Database | Stores student accounts and campus information. |
| Prisma ORM | Database management | Makes communication between the backend and database easier. |
| Neon | Cloud database hosting | Provides an online PostgreSQL database. |
| JWT | Authentication | Helps verify users when they access protected features. |
| bcryptjs | Password security | Hashes passwords before storing them. |
| Zod | Data validation | Checks whether submitted information is valid. |
| Expo SecureStore | Secure local storage | Stores authentication tokens on the mobile device. |
| Render | Backend hosting | Makes the backend API accessible online. |
| EAS Build | Android application building | Generates installable Android application packages. |
| Git and GitHub | Version control | Maintain and store the project's source code. |

---

## 4. Frontend

The frontend is the part of the application that students interact with on their mobile phones.

It contains the screens, forms, buttons, navigation and other interactive elements.

The frontend is developed using React Native and Expo, with TypeScript for programming.

### Main Application Sections

**Authentication**
- Login screen.
- Registration screen.
- Forgot-password and password-reset screen.

**Student Section**
- Home dashboard.
- Clubs.
- Events.
- Announcements.
- Academic resources.
- Discussions.
- Bookmarks.
- Search.
- Profile.

**Administrator Section**
- Administrator dashboard preview.

### How the Frontend Works

When a student performs an action, such as logging in or joining a club, the mobile application sends a request to the backend.

The backend processes the request and returns the result. The frontend then displays the appropriate information.

The application also uses Expo SecureStore to store authentication tokens securely on the device.

---

## 5. Backend

The backend is the part of the application responsible for processing requests, managing information and applying application rules.

It is developed using Node.js, Express.js and TypeScript.

The backend provides REST APIs that connect the mobile application with the database.

### Main Backend Responsibilities

- Registering new students.
- Authenticating users.
- Managing login sessions and tokens.
- Retrieving club information.
- Handling club membership.
- Managing event registrations.
- Retrieving announcements.
- Providing academic resources.
- Managing discussions and comments.
- Managing bookmarks.
- Managing in-app notifications.
- Handling file uploads where supported.

### Authentication and Security

The backend uses JWT-based authentication to verify users.

Passwords are hashed using bcryptjs before being stored in the database.

Protected API routes ensure that users must be authenticated before accessing restricted information.

The application also uses validation, security headers, CORS configuration and request rate limiting.

### Important Limitation

Although several student-facing backend APIs are implemented, the complete administrator management system is not present in the provided source code.

---

## 6. Database

The application uses PostgreSQL as its database and Prisma as its database management tool.

The database is designed to store information permanently, rather than keeping it only on the mobile device.

Neon is configured as the cloud PostgreSQL database provider.

### Main Database Models

| Model | Purpose |
|---|---|
| User | Stores student and administrator account information. |
| Club | Stores campus club information. |
| ClubMembership | Connects students with the clubs they join. |
| Event | Stores campus event information. |
| EventRegistration | Stores student event registrations. |
| Announcement | Stores campus announcements. |
| Resource | Stores academic resource information and file links. |
| Discussion | Stores student discussion posts. |
| Comment | Stores comments and replies. |
| Bookmark | Stores students' saved items. |
| Notification | Stores user notifications. |
| RefreshToken | Manages persistent authentication sessions. |
| PasswordResetToken | Stores password recovery tokens. |
| DeviceToken | Stores registered device notification tokens. |

### How the Database Works

For example, when a student joins a club:

1. The student selects a club.
2. The mobile application sends the request to the backend.
3. The backend checks the student's identity.
4. The backend records the membership in the ClubMembership table.
5. The updated membership information is returned to the application.

This allows information to remain available even after the student closes and reopens the application.

---

## 7. Integration

The application uses several external services to support its operation.

- **Neon:** Stores application data in an online database.
- **Render:** Hosts the backend so the mobile application can communicate with it over the internet.
- **Expo EAS:** Builds the Android application into an installable APK.
- **Cloudinary:** Stores uploaded images and documents.
- **Resend:** Sends password-recovery emails.
- **Expo Push Notifications:** Supports sending notifications to mobile devices.

These services extend the application's capabilities beyond the mobile application itself.

### How the Application Works

The application works through four main parts: the frontend, backend, database and mobile application.

1. **Frontend:** Provides the screens and features through which students interact with the application, such as login, clubs, events and announcements.

2. **Backend:** Receives requests from the application, processes them and applies the required rules. For example, it verifies login details or processes an event registration.

3. **Database:** Stores important information, including student accounts, club details, events, announcements and registrations.

4. **Mobile Application:** Runs on the student's phone and provides access to all the application features.

### How They Communicate

For example, when a student registers for an event:

1. The student selects an event in the mobile application.
2. The frontend sends the registration request to the backend through an API.
3. The backend checks the request and communicates with the database.
4. The database stores the registration information.
5. The backend sends the result back to the mobile application.
6. The application displays the registration result to the student.

### Overall Workflow

**Student → Mobile Application → Backend → Database → Backend → Mobile Application**

This communication process allows students to access and manage information through a single application while keeping the data stored centrally online.

## 8. APK Installation

1. **Expo Setup:** Executed Expo and EAS commands in the VS Code terminal to configure the project for Android builds.
2. **QR Code Scanning:** Scanned the QR code generated during the Expo setup to open and test the application on the mobile device.
3. **GitHub Integration:** Connected the project to GitHub and used GitHub Actions to build the Android application.
4. **APK Generation:** The build process generated the installable Android application package (APK).
5. **Download:** Downloaded the generated build artifact as a ZIP file from GitHub Actions.
6. **Transfer:** Extracted the ZIP file and transferred the APK to the mobile phone.
7. **Installation and Testing:** Opened the APK on the phone, completed installation and successfully launched Campus Community Centre.
