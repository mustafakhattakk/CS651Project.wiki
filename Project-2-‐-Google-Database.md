# Project 2 – Google Database

## Overview

VisionForge AI uses **Google Cloud Datastore (Firestore in Datastore Mode)** as its primary database for storing user data, sessions, and interaction logs.

Datastore was chosen because it integrates directly with Google App Engine and provides scalable, structured storage for application data.

---

## Database Setup

The database is configured using **Google Cloud Datastore Mode**, which is optimized for backend services and server-side applications.

### Key Configuration

- Platform: Google Cloud Platform  
- Service: Firestore (Datastore Mode)  
- Integration: Connected with App Engine backend  
- Access: Managed through Google Cloud Console  

The backend connects to the database using the official Google Cloud Datastore client library in Node.js.

---

## Data Structure

The application stores data in three main entity kinds:

### 1. VisionForgeUser
Stores user account information.

**Fields:**
- name  
- email  
- login  
- password (hashed)  

---

### 2. VisionForgeSession
Stores active user sessions.

**Fields:**
- sessionToken  
- userLogin  
- createdAt  

---

### 3. VisionForgeAnalysisLog
Stores interaction history from the assistant.

**Fields:**
- userLogin  
- query  
- description  
- inputType (Image / Voice / Image + Voice)  
- tags (array)  
- timestamp  

---

## Data Operations

### Adding Data

Data is added to the database during:

- User registration → new **VisionForgeUser**
- User login → new **VisionForgeSession**
- Image analysis → new **VisionForgeAnalysisLog**

Example:
When a user uploads an image and asks a question, the system:
1. Sends data to Gemini AI  
2. Receives a response  
3. Stores the result as a new log entry  

---

### Retrieving Data

Data is retrieved when:

- The logs page is opened  
- The system fetches user-specific interaction history  

Example query:
- Fetch logs where `userLogin = current user`  
- Sort results by timestamp  

---

### Updating Data

Limited updates are used in this system.

Examples:
- Session refresh or replacement on login  
- Overwriting temporary frontend state  

Most stored records (logs) are treated as **immutable**.

---

### Deleting Data

Data removal occurs when:

- User logs out → session is removed  
- Old sessions can be replaced  

Log records are not deleted during normal use to preserve history.

---

## Integration with the Application

The backend (`server.js`) handles all database operations.

Main interactions include:

- Saving logs after `/api/analyze`  
- Retrieving logs from `/api/logs`  
- Managing sessions via `/api/auth` routes  

The database is fully connected to the deployed application and updates in real time as users interact with the system.

---

## Screenshots

1. Datastore main dashboard (Google Cloud Console)
<img width="1440" height="817" alt="Screenshot 2026-04-26 at 1 53 27 PM" src="https://github.com/user-attachments/assets/2dffbfc5-58c4-468a-a513-2a310f93e1ee" />
  
2. Entity list showing:
   - VisionForgeUser  
   - VisionForgeSession  
   - VisionForgeAnalysisLog
<img width="1440" height="831" alt="Screenshot 2026-04-26 at 1 54 46 PM" src="https://github.com/user-attachments/assets/ce66c8a3-d3ce-41b4-85b6-a6dcb09039ca" />

  
3. Example VisionForgeUser record
<img width="1440" height="816" alt="Screenshot 2026-04-26 at 2 03 16 PM" src="https://github.com/user-attachments/assets/16d0a8bc-5f77-4ef1-aa3d-2fed6f3b4057" />

  
4. Example VisionForgeSession record
<img width="1440" height="820" alt="Screenshot 2026-04-26 at 2 03 00 PM" src="https://github.com/user-attachments/assets/632f9e79-1113-4e43-82a3-7dc534f82008" />

  
5. Example VisionForgeAnalysisLog record
<img width="1440" height="828" alt="Screenshot 2026-04-26 at 2 02 28 PM" src="https://github.com/user-attachments/assets/4eb309a9-06c0-474a-a767-30982cf98a1e" />

 
6. Logs page in the app showing same stored data
<img width="1440" height="829" alt="Screenshot 2026-04-26 at 2 08 21 PM" src="https://github.com/user-attachments/assets/41de0784-f0d9-47e6-9913-1f92843cb98d" />


---

## Summary

The Google Datastore integration ensures that:

- User accounts are securely stored  
- Sessions are properly managed  
- Interaction logs are saved and retrieved efficiently  

This allows the application to maintain persistent data and provide a personalized user experience.