# Code, Logging, and System Integration

## Overview

This project integrates a complete full-stack system combining frontend interaction, backend processing, AI-based image understanding, and persistent data storage.

The application allows users to upload images, ask questions, receive accessibility-focused descriptions, and store those results for future reference.

---

## System Architecture

The system is composed of three main components:

### 1. Frontend (Client Side)
- Built using HTML, CSS, and JavaScript  
- Uses React for dynamic UI updates  
- Handles user interaction:
  - Image upload
  - Voice or text input
  - Displaying results
  - Playing audio output  

---

### 2. Backend (Server Side)
- Built using Node.js and Express  
- Handles:
  - API requests from frontend  
  - Authentication (login, register, session handling)  
  - Image processing  
  - Communication with Gemini API  
  - Logging results into database  

---

### 3. AI Integration (Gemini API)
- Google Gemini is used for:
  - Image understanding  
  - Generating accessibility-focused descriptions  
- The backend sends image + user query to Gemini  
- Gemini returns structured, human-readable guidance  

---

### 4. Database (Google Datastore / Firestore in Datastore Mode)
- Stores all persistent data:
  - Users (`VisionForgeUser`)
  - Sessions (`VisionForgeSession`)
  - Analysis logs (`VisionForgeAnalysisLog`)

---

## Request Flow

The flow of data in the system is as follows:

1. User uploads an image or asks a question  
2. Frontend sends a request to `/api/analyze`  
3. Backend receives image + query  
4. Backend sends request to Gemini API  
5. Gemini generates response  
6. Backend:
   - Sends response back to frontend  
   - Saves result in database  
7. Frontend:
   - Displays description  
   - Plays audio output  
   - Shows status update  

---

## Logging System

Every analysis request is stored in the database.

### Stored fields include:
- `description` → Gemini-generated response  
- `imageName` → uploaded image name  
- `imageMimeType` → image format  
- `inputType` → image + voice or text  
- `timestamp` → time of request  
- `userId` → associated user (if signed in)  

---

## Authentication System

The application includes a full authentication system:

### Features:
- User registration  
- User login  
- Session management  
- Logout functionality  

### How it works:
- When a user logs in:
  - A session token is created  
  - Stored in localStorage  
- This token is:
  - Sent with API requests  
  - Used to link logs to a specific user  

---

## API Endpoints

### Authentication
- `POST /api/auth/register` → Create new user  
- `POST /api/auth/login` → Authenticate user  
- `POST /api/auth/logout` → End session  
- `GET /api/auth/me` → Get current user  

---

### Analysis
- `POST /api/analyze`
  - Accepts image + question  
  - Sends request to Gemini  
  - Returns accessibility description  

---

### Logs
- `GET /api/logs`
  - Returns stored analysis logs  
  - Can be filtered per user  

---

## Deployment

The application is deployed using Google App Engine.

### Deployment steps:
1. Backend configured using `app.yaml`  
2. Environment variable `GEMINI_API_KEY` set securely  
3. Application deployed using: gcloud app deploy


### Live application:
[Live application](https://friendly-eats-mustafa-492919.uc.r.appspot.com/index.html) - 
https://friendly-eats-mustafa-492919.uc.r.appspot.com/index.html

---

## Error Handling

The system includes error handling for:

- Missing input (image or question)  
- API failures (Gemini errors)  
- Authentication errors  
- Network issues  

Frontend displays clear messages such as:
- “Something went wrong while analyzing the scene”  
- “Please upload an image or ask a question first”  

---

## Key Features

- Accessibility-focused AI responses  
- Voice + image interaction  
- Real-time analysis  
- Persistent logs  
- User-based personalization  
- Cloud deployment  

---

## Screenshots

1. Dashboard showing image upload + response  
2. Logs page showing stored results  
3. Datastore Studio showing saved records  
4. Code screenshot showing API route (`/api/analyze`)  
5. Authentication flow (sign-in page or code)  

---

## Summary

This project demonstrates a complete AI-powered web application with real-world usability. It integrates frontend interaction, backend logic, cloud deployment, and AI processing into a single cohesive system designed to assist visually impaired users.