Resume Analyzer – GenAI Project

1. Project Purpose

Resume Analyzer is a Generative AI-based application that analyzes resumes against a given job description.

It extracts candidate information, identifies technical skills, evaluates relevant experience, and generates a structured analysis with a matching score.

Main Features

- Resume file upload.
- Resume text extraction.
- AI-based skill extraction.
- Structured JSON output.
- Resume and job description matching.
- Candidate matching score.
- Input validation and error handling.
- Retry mechanism for invalid LLM responses.
- Automated testing using Pytest.

2. Architecture

The application uses Python, FastAPI, Pydantic and Google Gemini.

Architecture Flow

1. User uploads a resume.
2. FastAPI receives and validates the file.
3. Analyzer extracts resume content.
4. Gemini processes the extracted information.
5. Pydantic validates the structured response.
6. The application returns the extracted information and score.

Project Files

File| Purpose
main.py| FastAPI application
analyzer.py| Resume analysis logic
schemas.py| Pydantic data validation
requirements.txt| Project dependencies
.env| API key configuration
.env.example| Environment variable template
README.md| Project documentation

3. Technologies Used

- Python
- FastAPI
- Google Gemini API
- Pydantic
- PyMuPDF
- Pytest
- Git and GitHub

4. Setup Instructions

Step 1: Clone the repository

git clone YOUR_GITHUB_REPOSITORY_URL
cd YOUR_PROJECT_FOLDER

Step 2: Create virtual environment

python -m venv .venv

Activate it on Windows:

.venv\Scripts\activate

Step 3: Install dependencies

pip install -r requirements.txt

Step 4: Configure environment variables

Create a ".env" file in the project root.

Use the following template:

GEMINI_API_KEY=your_gemini_api_key

Never upload your actual API key to GitHub.

5. Environment Example

Create ".env.example":

GEMINI_API_KEY=your_api_key_here

Users should copy this file to ".env" and add their own API key.

6. Run the Application

Start the FastAPI server:

uvicorn main:app --reload

Open the API documentation:

http://127.0.0.1:8000/docs

Use Swagger UI to upload a resume and test the API.

7. Example API Request

Endpoint:

POST /analyze

Example using curl:

curl -X POST "http://127.0.0.1:8000/analyze" \
  -F "file=@resume.pdf" \
  -F "job_description=Python developer with SQL experience"

Note: Adjust the multipart field names to match the actual FastAPI endpoint parameters.

8. Example Structured Output

The response may contain:

{
  "candidate_name": "John",
  "skills": [
    "Python",
    "SQL",
    "FastAPI"
  ],
  "years_of_experience": 2,
  "score": 85
}

This is an illustrative example, not an actual evaluation result.

9. Testing

Run automated tests:

pytest -v

Check test coverage:

pytest --cov --cov-report=term-missing

Test scenarios include:

- Successful extraction.
- Invalid JSON followed by successful retry.
- Empty file validation.
- Unsupported file type validation.

The current standalone test suite has 4 passing tests and measured coverage of 48%.

10. Limitations

- AI extraction may miss important skills.
- Incorrect or incomplete resume content can affect results.
- Different resume formats may produce different extraction results.
- Matching scores are estimates, not guarantees.
- LLM responses may occasionally contain incorrect information.
- Human verification is recommended before making recruitment decisions.

11. Fairness and Responsible AI

The application is designed to evaluate job-related information rather than personal identity.

Fairness considerations:

- Avoid using sensitive personal attributes in scoring.
- Apply consistent job-related evaluation criteria.
- Do not invent missing candidate information.
- Evaluate different resume formats.
- Keep human review in the decision-making process.

The application supports recruitment analysis but should not independently make hiring decisions.

12. Future Improvements

- Improve skill extraction accuracy.
- Expand the golden evaluation dataset.
- Improve test coverage.
- Add additional resume formats.
- Improve explainability of matching scores.
- Add human feedback and review.

13. Conclusion

Resume Analyzer demonstrates how Generative AI can support resume analysis through structured information extraction, validation, skill matching and automated testing.

The project focuses on reliable extraction, transparent limitations and responsible AI usage.
## project Status
documentation completed.
Automated tests executed successfully
