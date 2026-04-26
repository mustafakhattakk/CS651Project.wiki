## Overview
VisionForge AI is a web-based accessibility assistant designed to help visually impaired users understand their surroundings. The system allows a user to upload or capture an image, ask a question (via text or voice), and receive a clear, structured description focused on safety and navigation.

Unlike basic image captioning tools, this system prioritizes real-world usability by identifying obstacles, paths, and important environmental details and converting the response into audio for easier interaction.

---

## Live Application
Access the deployed application here:  
👉 https://friendly-eats-mustafa-492919.uc.r.appspot.com

---

## Repository
GitHub repository:  
👉 https://github.com/mustafakhattakk/CS651Project

---

## Key Features

- Image upload and **direct camera capture (mobile-friendly)**
- Voice input for asking real-world questions  
- AI-generated accessibility-focused descriptions using Gemini  
- Text-to-speech output for hands-free interaction  
- User authentication (sign up / sign in)  
- Personalized interaction history (logs page)  
- Cloud deployment using Google App Engine  

---

## How It Works

1. User signs in (optional but recommended)  
2. User uploads an image or captures one using the phone camera  
3. User asks a question (e.g., *“What is in front of me?”*)  
4. The backend sends the image + query to Gemini AI  
5. Gemini returns a structured accessibility description  
6. The system:
   - Displays the response  
   - Plays it as audio  
   - Saves it to the user’s logs  

---

## Purpose of the Application

The goal of this project is to move beyond generic AI demos and build something that has practical value. VisionForge AI focuses on accessibility by providing meaningful, actionable descriptions rather than simple labels.

It is designed to assist users in real-world situations, such as navigating streets, identifying obstacles, or understanding their surroundings more clearly.

---

## Notes

- The application is fully deployed and accessible online  
- All features (authentication, AI analysis, logs) are connected and functional  
- Designed with a mobile-first and accessibility-focused approach  

---

## Screenshots

- Home page
<img width="1440" height="778" alt="Screenshot 2026-04-26 at 1 12 34 PM" src="https://github.com/user-attachments/assets/fd72f03d-b26c-4324-8174-a78a5047c489" />

- Assistant (dashboard) page
<img width="1440" height="829" alt="Screenshot 2026-04-26 at 1 13 00 PM" src="https://github.com/user-attachments/assets/ae404cc1-8b51-4b6a-9a01-bcc0a21cabfd" />

- Image upload + response example
<img width="1440" height="829" alt="Screenshot 2026-04-26 at 1 13 59 PM" src="https://github.com/user-attachments/assets/f36ede7d-1a24-43f4-80d5-8fbc4987ca5f" />

- Logs page with saved results  
<img width="1440" height="825" alt="Screenshot 2026-04-26 at 1 14 28 PM" src="https://github.com/user-attachments/assets/a809d6d0-3bfe-4794-864e-9ec42e60330c" />

- Sign-in page 
<img width="1440" height="818" alt="Screenshot 2026-04-26 at 1 14 48 PM" src="https://github.com/user-attachments/assets/5e28a497-d2e8-4118-9634-0d29b55e572c" />
