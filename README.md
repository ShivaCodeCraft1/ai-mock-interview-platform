# 🤖  Gen AI Mock Interview Platform

A cutting-edge, AI-powered web application for mock interviews, enabling users to practice job interviews with AI-generated questions and receive detailed video analysis. Built using Google Vertex AI (Gemini-2.0-flash) and FastAPI, it offers realistic question generation, speech-to-text transcription, and performance feedback—ideal for job seekers and interview prep.

---

## 🚀 Features

- Upload job description to generate **tailored interview questions**
- Record video responses with **question overlays** on canvas
- AI-driven **video analysis** with transcription, scoring, and feedback
- Analyzes **body language**, **communication**, and **response clarity**
- Responsive UI with **dark/light mode** support
- View **session history** and analytics in dashboard
- Secure storage with **MongoDB Atlas**

---

## 🖼️ Screenshots

![Screenshots](./screenshots/s1.png)
![Screenshots](./screenshots/s2.png)
![Screenshots](./screenshots/s3.png)
![Screenshots](./screenshots/s4.png)
![Screenshots](./screenshots/s5.png)
![Screenshots](./screenshots/s6.png)

---

## 🛠️ Tech Stack

| 🖥️ Frontend           | ⚙️ Backend       | 🤖 AI & Storage          |
|------------------------|------------------|--------------------------|
| React.js               | FastAPI          | Google Vertex AI         |
| Ant Design (UI Library)| Uvicorn (ASGI)   | Gemini-2.0-flash         |
| Axios (API Calls)      | Python 3.12+     | MongoDB Atlas            |
| React Toastify         | Pydantic         |                          |

---

## ## ⚙️ Setup Instructions

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd ai-mock-interview
```

Replace `<your-repository-url>` with the URL of your own repository.

### 2. Setup Backend

```bash
cd backend
pip install -r requirements.txt
```

Create a `.env` file inside the `backend` directory and add the required environment variables:

```env
MONGODB_URI=
SECRET_KEY=
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=
S3_BUCKET_NAME=
GEMINI_API_KEY=
GOOGLE_CLOUD_PROJECT=
```

Create a `credentials` folder inside `backend/app/services` and add your Google Cloud credentials JSON file.

Run the backend server:

```bash
uvicorn app.main:app --reload
```

### 3. Setup Frontend

Create a `.env` file inside the `frontend` directory:

```env
REACT_APP_API_URL=http://localhost:8000
```

Install dependencies and start the frontend:

```bash
cd frontend
npm install
npm start
```

The frontend will be available at:

```text
http://localhost:3000
```

---

## 📦 API Endpoints

### `POST /interview/generate-questions`

Generates interview questions based on the provided job description and difficulty.

**Input:**

```text
job_description
difficulty
num_questions
```

**Output:**

```text
List of generated questions
Session ID
```

### `POST /interview/upload-video`

Uploads the recorded interview video for analysis.

**Input:**

```text
file
session_id
```

**Output:**

```text
Interview analysis results
```

---

## 📁 Project Structure

```text
/frontend       # React + Ant Design UI
/backend        # FastAPI + Vertex AI + MongoDB
/screenshots    # UI screenshots
```

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue to discuss the proposed changes.

Please ensure that contributions follow the existing project structure and coding style.

---

## 📄 License

This project is licensed under the Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License.

---

## 👤 Project

This project is maintained as an independent AI/GenAI application.

For questions, suggestions, or contributions, please use the repository's issue tracker.
