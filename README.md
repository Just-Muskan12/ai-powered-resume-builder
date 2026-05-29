# 🚀 AI-Powered Resume Builder

An intelligent full-stack web application that helps users create professional, ATS-friendly resumes using Artificial Intelligence. The platform allows users to choose resume templates, enter their information, generate AI-powered professional summaries, receive resume improvement suggestions, preview resumes, and manage multiple resumes from a single dashboard.

Built using **React.js**, **Spring Boot**, **MySQL**, **Spring Security**, and **Google Gemini AI**, this project demonstrates full-stack development, REST API integration, authentication, AI integration, and modern resume-building capabilities.

---

## 🌟 Features

### 🤖 AI Professional Summary Generator
Generate professional and ATS-optimized summaries automatically using Google Gemini AI based on the user's profile, skills, education, projects, and experience.

### 💡 AI Resume Improvement Suggestions
Analyze resume content and receive intelligent suggestions for:
- ATS optimization
- Missing skills identification
- Better keyword usage
- Resume quality improvements
- Professional formatting recommendations

### 🎨 Multiple Resume Templates
Choose from professionally designed templates:

- Classic Template
- Modern Template
- Professional Template

### 📄 Resume Management
- Create Resume
- Edit Resume
- Preview Resume
- Save Resume
- View All Resumes
- Manage Multiple Resumes

### 🖼 Profile Image Upload
Upload profile pictures and include them in resume templates.

### 📋 Dynamic Resume Sections
Users can dynamically add multiple entries for:

- Programming Languages
- Backend Technologies
- Frontend Technologies
- Databases
- Tools & Platforms
- Education
- Experience
- Projects
- Certifications
- Achievements
- Additional Skills

### 🔐 Authentication & Security
- User Registration
- User Login
- Protected Routes
- Session Management
- Spring Security Integration

### 🎯 ATS-Friendly Resume Design
All templates and generated content are designed to improve Applicant Tracking System (ATS) compatibility.

### 📱 Responsive UI
Responsive design supporting desktop, tablet, and mobile devices.

---

# 🏗 System Architecture

```text
                    ┌─────────────────────┐
                    │      React.js       │
                    │      Frontend       │
                    └──────────┬──────────┘
                               │
                               │ REST APIs
                               │
                    ┌──────────▼──────────┐
                    │    Spring Boot      │
                    │      Backend        │
                    └──────────┬──────────┘
                               │
              ┌────────────────┼────────────────┐
              │                                │
              ▼                                ▼
     ┌─────────────────┐             ┌─────────────────┐
     │     MySQL       │             │   Gemini AI     │
     │    Database     │             │      API        │
     └─────────────────┘             └─────────────────┘
```

---

# 🔄 Application Workflow

1. User registers or logs into the application.
2. User selects a resume template.
3. User fills personal, educational, and professional details.
4. User uploads a profile image.
5. AI generates a professional summary.
6. AI provides resume improvement suggestions.
7. User previews the generated resume.
8. User saves or edits the resume.
9. Resume data is stored securely in the database.
10. User can access all saved resumes anytime.

---

# 🛠 Tech Stack

## Frontend
- React.js
- JavaScript (ES6+)
- HTML5
- CSS3
- Axios
- React Router DOM

## Backend
- Java 17
- Spring Boot
- Spring MVC
- Spring Data JPA
- Spring Security
- REST APIs

## Database
- MySQL

## AI Integration
- Google Gemini API

## Build Tools
- Maven
- npm

## Development Tools
- VS Code
- IntelliJ IDEA
- Postman
- Git
- GitHub

---

# 📂 Project Structure

```text
ai-powered-resume-builder/
│
├── .github/
│
├── AI_based_resume_generator/
│   │
│   ├── .mvn/
│   ├── .settings/
│   │
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │
│   │   │   │   └── com.ai_based_resume_generator/
│   │   │   │
│   │   │   │       ├── config/
│   │   │   │       ├── controller/
│   │   │   │       ├── dto/
│   │   │   │       ├── model/
│   │   │   │       ├── repository/
│   │   │   │       ├── security/
│   │   │   │       ├── service/
│   │   │   │       └── AiBasedResumeGeneratorApplication.java
│   │   │
│   │   │   └── resources/
│   │   │       ├── application.properties
│   │   │       └── static/
│   │   │
│   │   └── test/
│   │
│   ├── pom.xml
│   ├── mvnw
│   ├── mvnw.cmd
│   └── LICENSE
│
├── resume-generator-frontend/
│   │
│   ├── public/
│   │
│   ├── src/
│   │   │
│   │   ├── components/
│   │   │   ├── Navbar.js
│   │   │   ├── Footer.js
│   │   │   ├── ResumeCard.js
│   │   │   └── ProtectedRoute.js
│   │   │
│   │   ├── pages/
│   │   │   ├── Home.js
│   │   │   ├── Login.js
│   │   │   ├── Register.js
│   │   │   ├── ResumeForm.js
│   │   │   ├── ResumePreview.js
│   │   │   ├── EditResume.js
│   │   │   ├── AllResumes.js
│   │   │   └── Templates.js
│   │   │
│   │   ├── services/
│   │   │   └── ResumeService.js
│   │   │
│   │   ├── styles/
│   │   │   └── style.css
│   │   │
│   │   ├── App.js
│   │   └── index.js
│   │
│   ├── .env
│   ├── package.json
│   └── .gitignore
│
├── screenshots/
│
├── README.md
└── .gitignore
```

---

# 📸 Application Screenshots

## 🏠 Home Page

![Web UI](screenshots/web-ui.png)

## 🏠 Choose Templete Secition 

![Web UI](screenshots/choose-templete.png)

## 🏠 Fill Data Section

![Web UI](screenshots/fill-data1.png)

![Web UI](screenshots/fill-data2.png)

![Web UI](screenshots/fill-data3.png)

![Web UI](screenshots/fill-data4.png)

![Web UI](screenshots/fill-data5.png)

![Web UI](screenshots/fill-data6.png)

![Web UI](screenshots/fill-data7.png)

![Web UI](screenshots/MuskanResume.png)

---

# ⚙ Installation & Setup

## 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/ai-powered-resume-builder.git

cd ai-powered-resume-builder
```

---

## 2️⃣ Backend Setup

Navigate to backend directory:

```bash
cd AI_based_resume_generator
```

Configure database and Gemini API in:

```properties
src/main/resources/application.properties
```

Example:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/resume_builder
spring.datasource.username=root
spring.datasource.password=your_password

gemini.api.key=YOUR_GEMINI_API_KEY
```

Install dependencies and run:

```bash
mvn clean install

mvn spring-boot:run
```

Backend Server:

```text
http://localhost:8080
```

---

## 3️⃣ Frontend Setup

Navigate to frontend directory:

```bash
cd resume-generator-frontend
```

Install dependencies:

```bash
npm install
```

Run React application:

```bash
npm start
```

Frontend Server:

```text
http://localhost:3000
```

---

# 🔑 Environment Variables

Frontend (.env)

```env
REACT_APP_API_URL=http://localhost:8080
```

Backend (application.properties)

```properties
gemini.api.key=YOUR_GEMINI_API_KEY
```

---

# 📡 API Modules

## Authentication APIs

- Register User
- Login User

## Resume APIs

- Create Resume
- Update Resume
- Delete Resume
- View Resume
- View All Resumes

## AI APIs

- Generate Professional Summary
- Generate Resume Suggestions

---

# 🎯 Key Learning Outcomes

This project demonstrates:

- Full Stack Development
- REST API Development
- Spring Boot Architecture
- Spring Security
- React Component Architecture
- State Management
- AI Integration with Gemini API
- Database Design
- Authentication & Authorization
- CRUD Operations
- Responsive Web Design
- ATS Resume Optimization

---

# 🚀 Future Enhancements

- Resume PDF Download
- Resume Sharing Link
- ATS Score Prediction
- Job Description Matching
- Cover Letter Generator
- LinkedIn Profile Import
- Dark Mode Support
- Multi-Language Resume Generation
- Resume Analytics Dashboard
- Role-Based Resume Customization

---

# 🤝 Contributing

Contributions are welcome.

### Fork Repository

```bash
git fork
```

### Create Feature Branch

```bash
git checkout -b feature/new-feature
```

### Commit Changes

```bash
git commit -m "Added new feature"
```

### Push Changes

```bash
git push origin feature/new-feature
```

### Open Pull Request

---

# 👩‍💻 Author

**Muskan Sharma**

Java Full Stack Developer

### Skills

- Java
- Spring Boot
- Spring Security
- React.js
- REST APIs
- MySQL
- Git & GitHub
- AI Integration
- Full Stack Development

---

## ⭐ Support

If you found this project helpful, please consider giving it a ⭐ on GitHub.

Your support motivates further development and improvements.

---

### Made with ❤️ using React, Spring Boot, MySQL & Google Gemini AI