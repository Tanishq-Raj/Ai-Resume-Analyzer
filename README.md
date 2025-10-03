# AI-Powered Resume Analyzer  

**AI-Powered Resume Analyzer**, a cutting-edge application designed to mimic the expertise of an HR professional! This tool leverages the power of **Google Generative AI** to analyze resumes, evaluate job compatibility, and offer actionable insights for career enhancement.  

---

## 📋 **Project Overview**  

The **AI-Powered Resume Analyzer** serves as a virtual HR assistant, providing:  
- Detailed resume evaluation, including strengths and weaknesses.  
- Suggestions for skill improvement and recommended courses.  
- Job-specific resume analysis to measure compatibility and alignment with job descriptions.  

Whether you're a job seeker or a recruiter, this tool simplifies resume assessment and improvement.  

---

## 🔑 **Features**  

### 1️⃣ **General Resume Analysis**  
- Summarizes the resume in one line.  
- Highlights existing skill sets.  
- Identifies skill gaps and suggests improvements.  
- Recommends popular courses to enhance the resume.  
- Provides a thorough evaluation of strengths and weaknesses.  

### 2️⃣ **Resume Matching with Job Description**  
- Analyzes resume compatibility with a specific job description.  
- Provides a match score in percentage.  
- Highlights missing skills and areas needing improvement.  
- Suggests whether the resume is ready for the job or requires further enhancements.  

---

## 🛠️ **Tech Stack**  

| **Component**       | **Technology**                  |  
|----------------------|----------------------------------|  
| **Frontend**         | [Streamlit](https://streamlit.io/) |  
| **Backend**          | Python                          |  
| **AI Model**         | [Google Generative AI (Gemini)](https://developers.generativeai.google/) |  
| **PDF Parsing**      | `pdfplumber`                    |  
| **OCR Fallback**     | `pytesseract`                   |  
| **Environment Config** | `.env` for API key security    |  
| **Containerization** | Docker                          |

---

## 📊 **How It Works**

1. **Resume Parsing**  
   - Extracts text from PDF files using `pdfplumber` or OCR as a fallback.

2. **AI Analysis**  
   - Utilizes Google Generative AI to summarize and analyze resume content.  
   - Matches skills with job descriptions for compatibility scoring.

3. **Insightful Feedback**  
   - Provides actionable suggestions for skill enhancement, including course recommendations.  
   - Highlights strengths and weaknesses to refine resumes for better opportunities.

---

## 🚀 **Getting Started**

### Prerequisites
- Python 3.8 or higher
- Google Gemini API key (get it from [Google AI Studio](https://ai.google.dev/))

### Standard Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/ai-resume-analyzer.git
   cd ai-resume-analyzer
   ```

2. Install required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Create a `.env` file in the project root and add your Google API key:
   ```
   GOOGLE_API_KEY=your_google_api_key_here
   ```

4. Run the application:
   ```bash
   streamlit run app.py
   ```

### 🐳 Docker Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/ai-resume-analyzer.git
   cd ai-resume-analyzer
   ```

2. Create a `.env` file in the project root and add your Google API key:
   ```
   GOOGLE_API_KEY=your_google_api_key_here
   ```

3. Build and run using Docker Compose:
   ```bash
   docker-compose up -d
   ```

4. Access the application at `http://localhost:8501`

To stop the container:
```bash
docker-compose down
```

---

![image](https://github.com/user-attachments/assets/418e54ef-82d0-474b-a6bc-9a30d72f27f5)

## 🙌 **Contributing**

Welcome contributions to make this tool better!

1. **Fork** the repository.  
2. **Create a new branch** for your feature or bug fix.  
3. **Submit a pull request** with detailed information about your changes.

## 📝 **License**

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 🔐 **Security Note**

This application requires a Google API key. Never commit your API key to version control systems.
Always use environment variables or `.env` files (which should be in your `.gitignore`).