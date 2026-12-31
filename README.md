# ResumeLens — AI Resume Analyzer (Java)

A portfolio-ready resume analysis web application built with **Java 17, Spring Boot, Thymeleaf, and Apache PDFBox**. Upload a searchable PDF resume, paste a job description, and receive an explainable skills-overlap score, matched skills, gaps to review, and actionable suggestions.

> **Honest project description:** The starter uses deterministic text/skill matching, not a generative AI model. “AI Resume Analyzer” is the product concept; the current engine is transparent and runs locally without an API key. This is useful for a dependable first release. You can later add an LLM provider behind a service interface for grounded rewriting suggestions.

## Features

- Upload and extract text from PDF resumes using Apache PDFBox.
- Compare resume content against a pasted job description.
- Calculate a percentage based on recognized skill overlap.
- Show matched skills and skills not found in the resume.
- Provide improvement suggestions and basic word counts.
- Responsive interface with validation and clear error states.
- No database or API key required; uploaded files are not persisted by the application.
- Unit tests for the analysis engine and Docker support.

## Tech stack

| Layer | Technology |
|---|---|
| Language | Java 17 |
| Backend | Spring Boot 3.4 |
| Web UI | Thymeleaf, HTML, CSS, JavaScript |
| PDF extraction | Apache PDFBox 3 |
| Build | Maven |
| Tests | JUnit 5 |
| Deployment | Docker |

## Project structure

```text
ai-resume-analyzer/
├── src/
│   ├── main/
│   │   ├── java/com/portfolio/resumeanalyzer/
│   │   │   ├── ResumeAnalyzerApplication.java
│   │   │   ├── controller/
│   │   │   │   └── ResumeController.java
│   │   │   ├── model/
│   │   │   │   └── AnalysisResult.java
│   │   │   └── service/
│   │   │       ├── PdfTextExtractor.java
│   │   │       └── ResumeAnalysisService.java
│   │   └── resources/
│   │       ├── static/css/styles.css
│   │       ├── templates/index.html
│   │       └── application.properties
│   └── test/java/com/portfolio/resumeanalyzer/service/
│       └── ResumeAnalysisServiceTest.java
├── .gitignore
├── Dockerfile
├── pom.xml
└── README.md
```

## 🚀 Project Preview

<img width="1552" height="797" alt="Screenshot 2026-12-31 234140" src="https://github.com/user-attachments/assets/49b70c52-7911-44ef-a11d-761ded24d708" />





## Requirements

- JDK 17 or later
- Maven 3.6+ (or use an IDE with Maven support)
- Git (for publishing)

Check your installation:

```bash
java -version
mvn -version
```

## Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/ai-resume-analyzer.git
   cd ai-resume-analyzer
   ```

2. Start the application:

   ```bash
   mvn spring-boot:run
   ```

3. Open [http://localhost:8080](http://localhost:8080).

4. Upload a searchable PDF, paste a job description, and select **Analyze resume**.

Build an executable JAR:

```bash
mvn clean package
java -jar target/ai-resume-analyzer-1.0.0.jar
```

Run tests:

```bash
mvn test
```

## How the score works

1. PDFBox extracts text from the uploaded PDF.
2. The analyzer normalizes resume and job-description text.
3. It searches both texts for phrases in a built-in skill catalogue.
4. It calculates:

   `match score = matched recognized skills / recognized job-description skills × 100`

5. It displays matched skills, missing catalogue skills, and general suggestions.

The score is a simple indicator of recognized skill overlap. It does **not** measure seniority, quality of experience, communication, or the truth of resume claims. A skill not found in the document is not proof that the applicant lacks it.

## Add or customize skills

Edit the `SKILLS` list in:

`src/main/java/com/portfolio/resumeanalyzer/service/ResumeAnalysisService.java`

Add relevant role-specific terms, frameworks, tools, and certifications. Use consistent names (for example, `spring boot`, `postgresql`, `data analysis`).

## Deploy with Docker

Build the image:

```bash
docker build -t resumelens .
```

Run it:

```bash
docker run --rm -p 8080:8080 resumelens
```

Open [http://localhost:8080](http://localhost:8080).

The app reads the port from the `PORT` environment variable, defaulting to `8080`, so it can also run on many container hosting platforms. For a hosted deployment, create a new web service from this GitHub repository, choose Docker as the runtime, and expose the platform-provided port. Exact dashboard labels differ by provider.

## Publish to GitHub

Create an empty GitHub repository named `ai-resume-analyzer`, then run:

```bash
git init
git add .
git commit -m "Build ResumeLens Java resume analyzer"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/ai-resume-analyzer.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username.

## Suggested portfolio upgrades

These are good next milestones after the starter runs:

- [ ] Add OCR support for scanned PDFs (for example, Tesseract).
- [ ] Add DOCX resume support.
- [ ] Add role-specific skill dictionaries and synonym matching.
- [ ] Add downloadable PDF analysis reports.
- [ ] Add persistent accounts and analysis history with PostgreSQL.
- [ ] Add an optional LLM-powered suggestion service with user consent, strict privacy controls, and API keys stored as environment secrets.
- [ ] Add integration tests and a GitHub Actions CI workflow.
- [ ] Add screenshots and a short demo GIF to this README.

## Security and privacy notes

- The app limits upload size to 5 MB and accepts PDF files only.
- Files are read for extraction and are not written to disk by the application.
- Do not upload confidential resumes to a public demo without explicit consent.
- Before public production use, add rate limiting, stronger content validation, malware scanning, and operational monitoring.
- Never commit API keys, personal resumes, or secrets to GitHub.

## License

This project is provided under the MIT License. Add a `LICENSE` file with the standard MIT text before presenting it as an MIT-licensed public repository.
