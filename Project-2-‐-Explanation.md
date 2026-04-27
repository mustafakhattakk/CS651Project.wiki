## Overview
VisionForge AI is a full-stack web application that combines frontend user interaction, backend processing, cloud deployment, and AI integration to provide accessibility-focused image analysis.

The system allows users to upload images, ask questions, and receive structured, spoken descriptions that help in real-world navigation scenarios.

---

## System Architecture

The application is built using a client-server architecture:

- **Frontend:** HTML, CSS, Bootstrap, JavaScript (React used in key pages)
- **Backend:** Node.js with Express
- **AI Integration:** Google Gemini API
- **Database:** Google Datastore (Firestore in Datastore Mode)
- **Deployment:** Google App Engine

---

## Frontend Implementation

The frontend consists of multiple pages:

- `index.html` – Landing page  
- `about.html` – Project description  
- `contact.html` – Contact information  
- `signin.html` – User authentication (sign up / login)  
- `dashboard.html` – Main assistant interface  
- `logs.html` – User interaction history  

### Key Features

- Mobile-friendly design  
- Direct camera capture using file input (`capture="environment"`)  
- Voice input using browser speech recognition  
- Text-to-speech playback for AI responses  
- Consistent UI and navigation across all pages  

---

## Backend Implementation

The backend is built using Express.js and handles all core functionality.

### Main Routes

- `/api/auth/register` – Create new user  
- `/api/auth/login` – User login  
- `/api/auth/logout` – End session  
- `/api/auth/me` – Check current user  
- `/api/analyze` – Process image + question  
- `/api/logs` – Retrieve saved interaction logs  
- `/api/health` – System health check  

### Image Handling

- Uses `multer` to handle image uploads  
- Converts image to base64 format  
- Sends image + user query to Gemini API  

---

## AI Integration (Gemini)

The system uses Google Gemini to analyze images and generate accessibility-focused responses.

### Prompt Design

Instead of basic captioning, the prompt is structured to produce:

- Safety summaries  
- Object and environment awareness  
- Navigation guidance  
- Caution or hazard alerts  

This ensures the output is useful for visually impaired users.

---

## Database (Google Datastore)

The application uses Datastore mode for storing data.

### Main Entities

- **VisionForgeUser** – stores user accounts  
- **VisionForgeSession** – stores login sessions  
- **VisionForgeAnalysisLog** – stores user interactions  

### Stored Data Includes

- User login / name  
- Image query  
- AI-generated description  
- Tags  
- Timestamp  

---

## Authentication System

- Users can create accounts and log in  
- Session tokens are stored in local storage  
- Backend validates sessions for protected routes  
- Logs are tied to individual users  

---

## Logging System

Each interaction is automatically saved after analysis.

Users can:
- View previous logs  
- Filter and search logs  
- Replay audio responses  

This creates a persistent history of interactions.

---

## Deployment

The application is deployed using Google App Engine.

### Deployment Details

- Runtime: Node.js  
- Backend hosted on App Engine  
- Static frontend served via Express  
- Environment variables used for API keys  

The application is accessible online and fully functional.

---
## Major Code Files

### index.html
This is the main landing page of the application. It introduces VisionForge AI, explains the purpose of the system, and provides navigation to other sections of the website.

### about.html
This page explains the motivation behind the project, focusing on accessibility and how the system is designed to help visually impaired users.

### contact.html
Provides contact details and basic information about the project. It also demonstrates additional UI design and layout consistency.

### signin.html
Handles user authentication, including account creation and login. It communicates with backend authentication routes and stores session information locally.

### dashboard.html
This is the core of the application. Users can upload or capture images, ask questions (text or voice), and receive AI-generated accessibility descriptions. It also handles audio playback and interaction with the backend API.

### logs.html
Displays previously saved interactions. It retrieves data from the backend and shows user-specific logs, including queries, descriptions, and timestamps.

### server.js
This is the main backend file. It handles routing, authentication, image processing, Gemini API calls, and database interactions.

### app.yaml
Configuration file used for deploying the application to Google App Engine. It defines runtime settings and environment variables.

---

## Version Control and Development Process

The project was developed incrementally using Git and GitHub. Multiple commits were made throughout development to track progress and changes over time.

The commit history reflects the evolution of the project, including:

- Initial static website (Project 1)
- Dashboard and UI improvements
- Backend setup and API routes
- Gemini AI integration
- Authentication system implementation
- Final deployment and bug fixes

These commits demonstrate a structured development approach and continuous improvement of the system.
<img width="1440" height="816" alt="Screenshot 2026-04-26 at 1 40 46 PM" src="https://github.com/user-attachments/assets/d6d162ea-cfaa-4f42-8f64-2a8ae2f8b6d0" />
<img width="1440" height="820" alt="Screenshot 2026-04-26 at 1 40 56 PM" src="https://github.com/user-attachments/assets/a98992f2-236e-4f58-8d19-2f4356ce826f" />
<img width="1440" height="900" alt="Screenshot 2026-04-26 at 1 40 17 PM" src="https://github.com/user-attachments/assets/4eb60e11-d746-434c-8e1b-9035a35f1605" />
<img width="1440" height="900" alt="Screenshot 2026-04-26 at 1 40 23 PM" src="https://github.com/user-attachments/assets/7caf4a42-8121-46f9-8aaf-47a40a97b084" />



## Key Challenges and Solutions

### 1. Gemini API Errors
- Issue: Model errors and API key restrictions  
- Solution: Updated model version and regenerated API keys  

### 2. Deployment Issues
- Issue: Backend working locally but failing on cloud  
- Solution: Proper configuration in `app.yaml` and environment variables  

### 3. Authentication Integration
- Issue: Connecting frontend login with backend sessions  
- Solution: Implemented session tokens and validation routes  

---
Due to API access constraints, direct integration with a social network was simulated through user image upload. This approach allowed the system to maintain flexibility while still demonstrating the intended image processing workflow.

For analytics, while full Google Analytics integration was not implemented, application-level analytics are captured through Google Cloud Logging and Datastore logs. These provide insight into API usage, user interactions, and system behavior.

Additionally, instead of using the traditional Google Vision API, the system utilizes Google Gemini’s multimodal capabilities to perform advanced image understanding and generate structured accessibility-focused responses.

## Conclusion

VisionForge AI successfully integrates modern web development with AI capabilities to create a practical accessibility tool.

The system is fully deployed, functional, and demonstrates:

- End-to-end full-stack development  
- Real-world AI application  
- Cloud deployment and database integration  
- User authentication and persistent logging  

This project goes beyond a simple demo and focuses on usability and real-world impact.