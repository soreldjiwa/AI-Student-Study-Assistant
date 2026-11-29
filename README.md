
# AI-Powered Student Study Assistant

## Project Information

- **Developer:** Brice Nyindie Djiwa
- **University:** Lamar University
- **Semester:** Fall 2026
- **Project:** AI-Assisted Software Development
- **Project Type:** Individual Project
- **Version:** 1.7

## 1. Project Overview

The AI-Powered Student Study Assistant is a desktop application designed to help computer science students understand academic concepts, generate study materials, and prepare for examinations.

The application uses Python, Tkinter, and the Ollama Llama 3.2 language model to provide AI-generated educational assistance through a user-friendly graphical interface.

The project demonstrates the practical use of artificial intelligence in software development, including requirements analysis, software design, implementation, testing, debugging, documentation, and version control.

## 2. Project Objectives

- Help students understand complex computer science concepts.
- Generate structured educational materials.
- Support independent learning and examination preparation.
- Provide personalized learning recommendations.
- Allow students to save generated study materials.
- Demonstrate responsible AI-assisted software development.
- Apply software testing and version control practices.

## 3. Application Features

| Feature | Description |
|---|---|
| Ask Question | Generates explanations of academic concepts. |
| Study Guide Generator | Creates structured study guides with definitions, examples, and review questions. |
| Quiz Generator | Generates five multiple-choice questions with answers and explanations. |
| Flashcard Generator | Generates ten educational flashcards. |
| Text Summarizer | Summarizes course materials and identifies important concepts. |
| Learning Recommendations | Creates personalized learning plans based on student goals and available study time. |
| Save Responses | Exports generated study materials to a text file. |
| Clear Chat | Clears the current conversation after confirmation. |
| Input Validation | Prevents empty requests from being submitted. |
| Error Handling | Handles AI connection failures and file-saving errors. |
| Background Processing | Uses threading to keep the graphical interface responsive during AI processing. |

## 4. Technologies Used

- Python
- Tkinter
- Ollama
- Llama 3.2 (3B)
- Python Threading
- Python Datetime
- Python File Handling
- Git
- GitHub
- ChatGPT
- Microsoft Word
- Python IDLE

## 5. System Architecture

The application uses a local AI architecture.

```text
Student
   |
   v
Tkinter Graphical User Interface
   |
   v
Python Application Logic
   |
   v
Input Validation and Prompt Generation
   |
   v
Ollama Local AI Service
   |
   v
Llama 3.2 Language Model
   |
   v
Generated Educational Response
   |
   v
Display or Export Study Materials
```

The graphical interface receives student input. Python processes the request and prepares a prompt based on the selected feature. Ollama communicates with the local language model, and the generated response is displayed in the application.

## 6. System Requirements

- Windows computer
- Python 3
- Tkinter
- Ollama installed and running
- Llama 3.2 (3B) model
- Sufficient memory and storage to run the local AI model
- Internet connection for initial software and model installation

The application was manually tested on Windows. Compatibility with other operating systems has not been verified.

## 7. Installation Instructions

### Step 1: Install Python

Download and install Python from:

https://www.python.org/downloads/

During installation, select the option to add Python to PATH if available.

### Step 2: Install Ollama

Download and install Ollama from:

https://ollama.com/download

### Step 3: Download the AI Model

Open Command Prompt or PowerShell and execute:

```bash
ollama pull llama3.2:3b
```

### Step 4: Install the Python Dependency

Execute:

```bash
python -m pip install ollama
```

### Step 5: Download the Project

Clone the repository using:

```bash
git clone https://github.com/soreldjiwa/AI-Student-Study-Assistant.git
```

Alternatively, select Code and Download ZIP from the GitHub repository.

### Step 6: Navigate to the Project Folder

```bash
cd AI-Student-Study-Assistant
```

### Step 7: Run the Application

Ensure Ollama is running and execute:

```bash
python study_assistant.py
```

Alternatively, open study_assistant.py in Python IDLE and press F5.

## 8. Usage Instructions

1. Launch the application.
2. Enter a question, study topic, or course material.
3. Select the desired feature.
4. Wait for the AI-generated response.
5. Review the generated information.
6. Use Save Responses to export study materials.
7. Use Clear Chat to begin a new study session.

Maximize the application window if some buttons are not visible.

## 9. Example Inputs

### Ask Question

What is the difference between TCP and UDP?

### Study Guide

Database Normalization

### Quiz Generator

Cybersecurity CIA Triad

### Flashcard Generator

Python Object-Oriented Programming

### Text Summarizer

Paste course notes or academic material into the input box and select Summarize Text.

### Learning Recommendations

I am a beginner computer science student. I want to learn SQL and database management. I have two weeks to prepare for my exam and can study one hour per day.

## 10. Application Screenshots

### Final Application Interface

![Final Application Interface](final_application_interface.png)

### Question and Answer

![Question and Answer](improved_response_test.png)

### Study Guide Generator

![Study Guide Generator](study_guide_test.png)

### Quiz Generator

![Quiz Generator](quiz_generator_test.png)

### Flashcard Generator

![Flashcard Generator](flashcard_generator_test.png)

### Text Summarizer

![Text Summarizer](text_summarizer_test.png)

### Learning Recommendations

![Learning Recommendations](learning_recommendations_test.png)

### Save Responses

![Save Responses](save_responses_test.png)

### Error Handling and Recovery

![Error Handling and Recovery](error_handling_recovery_test.png)

## 11. Software Testing

Manual functional testing was conducted throughout the development process.

| Test | Result |
|---|---|
| Question and Answer | Passed |
| Study Guide Generation | Passed |
| Quiz Generation | Passed |
| Flashcard Generation | Passed |
| Text Summarization | Passed |
| Learning Recommendations | Passed |
| Save Responses | Passed |
| Empty Input Validation | Passed |
| Saving Without Responses | Passed |
| Clear Chat Cancellation | Passed |
| Clear Chat Confirmation | Passed |
| Clearing Stored Responses | Passed |
| AI Connection Error Handling | Passed |
| AI Connection Recovery | Passed |

### Testing Summary

- Total functional tests: 14
- Tests passed: 14
- Functional test pass rate: 100%

The functional test results indicate that the tested features performed their expected operations. They do not guarantee that every AI-generated statement is accurate or that the application is free of defects.

Additional testing information is available in the Software Testing Report.

## 12. AI-Assisted Development

ChatGPT was used as an AI-assisted software development tool throughout the project.

AI assistance supported:

- Project planning
- Requirements development
- Software design
- Python code generation
- Prompt engineering
- Feature implementation
- Debugging
- Error handling
- Software testing
- Technical documentation

The developer implemented the generated code, executed the application, tested its features, reviewed the generated outputs, identified limitations, and maintained the GitHub repository.

Ollama and Llama 3.2 provide the educational AI functionality within the completed application.

## 13. Security and Privacy

The application uses a locally installed language model through Ollama.

- No external AI API key is required.
- Study requests are processed using the local AI service.
- Generated responses are stored temporarily during the current session.
- Students can manually export responses to local text files.
- Input validation and exception handling improve application reliability.

Users should avoid entering confidential or sensitive information into study materials.

## 14. Known Limitations

- AI-generated information may contain factual or technical inaccuracies.
- AI-generated references may be outdated or unverified.
- Summaries may occasionally introduce information beyond the original material.
- The application requires Ollama to be running.
- Response speed depends on computer hardware.
- Smaller windows may hide some interface controls.
- Study materials must be manually saved before closing the application.
- Automated software testing has not been performed.
- Cross-platform compatibility has not been verified.

Students should verify important academic information using reliable educational sources.

## 15. Future Enhancements

- Interactive quizzes with automatic scoring
- Interactive flashcards
- PDF and Word document export
- Course document uploads
- Persistent study history
- Automatic window resizing
- Integration with verified academic resources
- Improved AI accuracy
- Automated software testing
- Cross-platform compatibility
- Dark mode

## 16. Project Documentation

| File | Description |
|---|---|
| study_assistant.py | Main application source code |
| Project_Planning_Document.docx | Project planning and development objectives |
| requirements.md | Functional and non-functional requirements |
| README.md | Project documentation and installation guide |
| Software_Testing_Report.docx | Testing results and identified limitations |
| saved_study_materials_test.txt | Sample exported study materials |
| PNG screenshot files | Application and testing evidence |

## 17. GitHub Repository

https://github.com/soreldjiwa/AI-Student-Study-Assistant

## 18. Conclusion

The AI-Powered Student Study Assistant demonstrates how artificial intelligence can be integrated into a practical educational software application.

The project combines Python programming, graphical user interface development, local AI integration, software testing, documentation, and version control to provide students with a useful academic study tool.

The application successfully performs its primary functions while acknowledging the limitations of AI-generated educational content.

## Developer

**Brice Nyindie Djiwa**

Lamar University

Fall 2026

AI-Assisted Software Development Project
