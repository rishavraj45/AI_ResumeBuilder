# AI Resume Builder & ATS Score Checker

An AI-powered full-stack web application that helps users create professional, customizable, and ATS-friendly resumes. The platform integrates Generative AI to enhance resume content and provides an ATS scoring system to evaluate resumes and suggest improvements.

## Tech Stack

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Gemini](https://img.shields.io/badge/Google_Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

## Features

### AI-Powered Resume Builder

- Generate professional summaries using Generative AI.
- Enhance work experience and project descriptions.
- Create and manage multiple resumes.
- Choose from multiple professional resume templates.
- Customize resume layouts and accent colors.
- Preview resume changes in real time.
- Export resumes in PDF format.

### ATS Score Checker

- Upload existing resumes in PDF format.
- Evaluate resumes using a scoring system out of 100.
- Compare resume content against a target job description.
- Identify missing skills and keywords.
- Receive category-wise scores and actionable suggestions.
- Improve resume structure, readability, and content quality.

### Authentication & Security

- User registration and login.
- JWT-based authentication.
- Protected API endpoints.
- User-specific resume management.

### Image Management

- Profile image upload using ImageKit.
- AI-powered background removal.
- Cloud-based image storage.

## ATS Scoring System

The ATS Score Checker evaluates resumes across seven categories.

| Category | Maximum Score |
|---|---:|
| Contact Information | 10 |
| Resume Sections | 20 |
| Content Quality | 15 |
| Achievements | 15 |
| Skills | 15 |
| Job Description Match | 15 |
| Readability | 10 |
| **Total** | **100** |

The application provides a detailed score breakdown along with personalized recommendations to improve resume quality and job relevance.

The score is an application-specific estimate and does not guarantee selection by an employer's ATS.

## System Architecture

```mermaid
flowchart TD
    A[User] --> B[React Frontend]
    B --> C[Express REST API]
    C --> D[JWT Authentication]
    C --> E[Resume Management]
    C --> F[AI Content Generation]
    C --> G[Image Management]
    E --> H[(MongoDB)]
    F --> I[Gemini API]
    G --> J[ImageKit]
    B --> K[ATS Score Checker]
    B --> L[Resume Preview and PDF Export]
```

## Technologies Used

| Component | Technology |
|---|---|
| Frontend | React.js, Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Programming Language | JavaScript |
| AI Integration | Google Gemini API |
| Authentication | JSON Web Token |
| Image Storage | ImageKit |
| Icons | Lucide React |
| Frontend Deployment | Vercel |
| Backend Deployment | Render |

## Getting Started

### Prerequisites

- Node.js
- npm
- MongoDB or MongoDB Atlas account
- Gemini API key
- ImageKit account

### 1. Clone the Repository

```bash
git clone https://github.com/rishavraj45/AI_ResumeBuilder.git
cd AI_ResumeBuilder
```

### 2. Install Frontend Dependencies

```bash
cd client
npm install
```

### 3. Install Backend Dependencies

```bash
cd ../server
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the backend directory and configure the required credentials.

```env
PORT=3000

MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

GEMINI_API_KEY=your_gemini_api_key

IMAGEKIT_PUBLIC_KEY=your_imagekit_public_key
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
IMAGEKIT_URL_ENDPOINT=your_imagekit_url_endpoint
```


### 5. Start the Backend

```bash
cd server
npm run server
```

### 6. Start the Frontend

Open another terminal and run:

```bash
cd client
npm run dev
```

Open the local development URL displayed in the terminal.

## REST API Endpoints

### User Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/users/register` | Register a new user |
| POST | `/api/users/login` | Authenticate a user |
| GET | `/api/users/data` | Retrieve user information |

### Resume Management

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/resumes/create` | Create a new resume |
| PUT | `/api/resumes/update/:id` | Update an existing resume |
| DELETE | `/api/resumes/delete/:id` | Delete a resume |

## Application Workflow

1. Register or log in to the application.
2. Create a new resume from the dashboard.
3. Enter personal details, education, skills, experience, and projects.
4. Generate or enhance resume content using AI.
5. Select a resume template and customize its appearance.
6. Preview and download the resume as a PDF.
7. Upload the resume to the ATS Score Checker.
8. Analyze the score and implement recommended improvements.

## Key Technical Highlights

- Full-stack MERN architecture with separation of frontend and backend.
- RESTful API design for user authentication and resume management.
- Generative AI integration for intelligent content enhancement.
- JWT-based authentication and protected routes.
- MongoDB-based persistent data storage.
- Dynamic resume rendering with customizable templates.
- Category-based resume evaluation and job description matching.
- Cloud-based image processing and storage.

## Future Enhancements

- Docker-based containerization.
- Automated CI/CD pipelines using GitHub Actions.
- Redis caching for improved performance.
- Background job processing using message queues.
- Advanced AI-based job description matching.
- Resume version history.
- AI-powered cover letter generation.
- Application monitoring and centralized logging.
- Multi-language resume support.
- Automated testing and performance optimization.

## Contributing

Contributions, issues, and feature requests are welcome.

1. Fork the repository.
2. Create a feature branch.

```bash
git checkout -b feature/new-feature
```

3. Commit your changes.

```bash
git commit -m "Add new feature"
```

4. Push your branch.

```bash
git push origin feature/new-feature
```

5. Open a pull request.

## Author

**Rishav Raj**

Final-year undergraduate at IIT (BHU), Varanasi.

- GitHub: [rishavraj45](https://github.com/rishavraj45)
- LinkedIn: [Rishav Raj](https://www.linkedin.com/in/rishavraj1003/)
- Portfolio: [rishavraj.tech](https://rishavraj.tech)

---

If you found this project useful, consider giving the repository a star!
