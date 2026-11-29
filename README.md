# AI-Powered Student Study Assistant

## Project Information

- **Developer:** Brice Nyindie Djiwa
- **University:** Lamar University
- **Semester:** Fall 2026
- **Project:** AI-Assisted Software Development
- **Project Type:** Individual Project
- **Final Application Version:** 1.7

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
| Clear Chat | Clears the current conversation after confirmation when responses exist. |
| Input Validation | Prevents empty requests from being submitted. |
| Error Handling | Handles AI connection failures and file-saving errors. |
| Background Processing | Uses threading to keep the graphical interface responsive during AI processing. |

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Tkinter | Graphical user interface |
| Ollama | Local AI model integration |
| Llama 3.2 (3B) | Educational content generation |
| Python Threading | Background request processing |
| Python Datetime | Response and export timestamps |
| Python File Handling | Exporting study materials |
| Git and GitHub | Version control and project hosting |
| ChatGPT | AI-assisted software development |
| Microsoft Word | Project documentation |
| Python IDLE | Code implementation and execution |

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

Students can review the generated information and export successful responses to a local text file.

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

Clone the repository using Git:

```bash
git clone https://github.com/soreldjiwa/AI-Student-Study-Assistant.git
```

Alternatively, select Code and Download ZIP from the GitHub repository, then extract the downloaded folder.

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
5. Review and verify the generated information.
6. Use Save Responses to export study materials.
7. Use Clear Chat to begin a new study session.

Maximize the application window if some buttons are not visible.

### Saving Study Materials

1. Generate at least one successful AI response.
2. Click Save Responses.
3. Select a destination folder.
4. Enter a filename.
5. Click Save.
6. Open the exported text file to review the saved materials.

The exported file contains the original student input, AI response, feature name, timestamp, and AI accuracy disclaimer.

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

Manual functional testing was conducted throughout the development process to evaluate application functionality, reliability, usability, input validation, and error handling.

| Test ID | Test Description | Result |
|---|---|---|
| TC-01 | Question and Answer | Passed |
| TC-02 | Study Guide Generation | Passed |
| TC-03 | Quiz Generation | Passed |
| TC-04 | Flashcard Generation | Passed |
| TC-05 | Text Summarization | Passed |
| TC-06 | Learning Recommendations | Passed |
| TC-07 | Save Responses | Passed |
| TC-08 | Empty Input Validation | Passed |
| TC-09 | Saving Without Responses | Passed |
| TC-10 | Clear Chat Cancellation | Passed |
| TC-11 | Clear Chat Confirmation | Passed |
| TC-12 | Clearing Stored Responses | Passed |
| TC-13 | AI Connection Error Handling | Passed |
| TC-14 | AI Connection Recovery | Passed |

### Testing Summary

- Total manual functional tests: 14
- Tests passed: 14
- Tests failed: 0
- Functional test pass rate: 100%

The functional test results indicate that the tested features performed their expected operations. They do not guarantee that every AI-generated statement is accurate or that the application is free of defects.

### Error Handling and Recovery

During testing, the Ollama service was temporarily stopped while the Study Assistant remained open.

The application successfully detected the connection failure and displayed an appropriate error message without crashing.

After restarting Ollama, the application successfully generated another response without requiring a restart of the Study Assistant.

### User Interface Testing

All eight main application buttons were verified.

During testing, some buttons were initially hidden because the application window extended beyond the available screen area.

Maximizing the window resolved the immediate issue. Automatic window resizing remains a recommended future improvement.

Additional testing information is available in the [Software Testing Report](Software_Testing_Report.docx).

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

ChatGPT generated substantial portions of the application code and documentation. The developer's contributions focused on project direction, implementation, execution, testing, evaluation, and version control.

Ollama and Llama 3.2 provide the educational AI functionality within the completed application.

### AI Usage Log

The AI Usage Log documents 15 AI-assisted development activities.

| Interaction | Development Activity |
|---|---|
| 1 | Project planning |
| 2 | Requirements analysis |
| 3 | Improving AI response accuracy |
| 4 | Study Guide Generator |
| 5 | Quiz Generator |
| 6 | Flashcard Generator |
| 7 | Text Summarizer and multiline input |
| 8 | Personalized Learning Recommendations |
| 9 | Save Responses feature |
| 10 | Input validation |
| 11 | Clear Chat testing |
| 12 | AI connection failure and recovery |
| 13 | User interface evaluation |
| 14 | Software testing documentation |
| 15 | README documentation |

The log contains summarized descriptions of AI interactions, generated solutions, student implementation, testing results, and identified limitations.

**Total documented AI-assisted activities: 15**

[View the complete AI Usage Log](AI_Usage_Log.docx)

## 13. Security and Privacy

The application uses a locally installed language model through Ollama.

- No external AI API key is required.
- Study requests are processed using the local AI service.
- Generated responses are stored temporarily during the current session.
- Students can manually export responses to local text files.
- Input validation and exception handling improve application reliability.
- Confirmation messages help prevent accidental clearing of generated responses.

Users should avoid entering confidential or sensitive information into study materials.

Exported text files are not encrypted by the application and should be stored appropriately.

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
- File-saving error handling is implemented, but not all possible file system failures have been tested.

Students should verify important academic information using reliable educational sources.

## 15. Future Enhancements

Future versions of the application could include:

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
- Improved accessibility
- Additional educational subjects

## 16. Project Documentation

| File | Description |
|---|---|
| study_assistant.py | Main application source code |
| Project_Planning_Document.docx | Project planning, objectives, and development timeline |
| requirements.md | Functional and non-functional requirements |
| README.md | Project documentation and installation guide |
| Software_Testing_Report.docx | Results of 14 manual functional tests and identified limitations |
| AI_Usage_Log.docx | Documentation of 15 AI-assisted development activities and student contributions |
| saved_study_materials_test.txt | Sample exported study materials |
| improved_response_test.png | Improved AI response testing |
| study_guide_test.png | Study Guide Generator testing |
| quiz_generator_test.png | Quiz Generator testing |
| flashcard_generator_test.png | Flashcard Generator testing |
| text_summarizer_test.png | Text Summarizer testing |
| learning_recommendations_test.png | Learning Recommendations testing |
| save_responses_test.png | File export testing |
| error_handling_recovery_test.png | AI connection failure and recovery testing |
| final_application_interface.png | Final graphical user interface |

### Documentation Links

- [Main Application Source Code](study_assistant.py)
- [Project Planning Document](Project_Planning_Document.docx)
- [Requirements Specification](requirements.md)
- [Software Testing Report](Software_Testing_Report.docx)
- [AI Usage Log](AI_Usage_Log.docx)
- [Sample Exported Study Materials](saved_study_materials_test.txt)

## 17. Development and Version Control

The application was developed incrementally using GitHub version control.

| Version | Development Milestone |
|---|---|
| Initial Version | Existing AI Study Assistant application |
| 1.1 | Improved AI system prompt |
| 1.2 | Study Guide Generator |
| 1.3 | Quiz Generator |
| 1.4 | Flashcard Generator |
| 1.5 | Text Summarizer and multiline input |
| 1.6 | Personalized Learning Recommendations |
| 1.7 | Save Responses and improved error handling |

The GitHub commit history documents the progression of the project from the original application to the completed software.

Development activities include source code updates, feature implementation, testing evidence, requirements documentation, project planning, and final documentation.

## 18. Student Contributions

The developer's responsibilities throughout the project included:

- Selecting and maintaining the original project idea.
- Establishing project objectives.
- Creating the project directory.
- Implementing AI-generated Python code.
- Executing and testing the application.
- Providing practical test inputs.
- Reviewing AI-generated responses.
- Identifying technical limitations.
- Testing connection failure and recovery.
- Capturing application screenshots.
- Maintaining the GitHub repository.
- Creating meaningful GitHub commits.
- Preparing and organizing project documentation.

## 19. Responsible AI Usage

Artificial intelligence was used as a software development assistance tool rather than as a substitute for implementation and testing.

AI-generated code was executed and tested before being accepted into the project.

Identified inaccuracies and limitations were documented rather than ignored.

The completed application includes an accuracy disclaimer informing students that AI-generated educational information may contain errors and should be verified using reliable academic sources.

## 20. GitHub Repository

https://github.com/soreldjiwa/AI-Student-Study-Assistant

## 21. Conclusion

The AI-Powered Student Study Assistant demonstrates how artificial intelligence can be integrated into a practical educational software application.

The project combines Python programming, graphical user interface development, local AI integration, software testing, documentation, and version control to provide students with a useful academic study tool.

The completed application provides six AI-powered educational features, file export functionality, input validation, conversation management, and connection error handling.

The project successfully completed fourteen manual functional tests and documented fifteen AI-assisted development activities.

The development process demonstrates the importance of combining artificial intelligence with human implementation, evaluation, testing, and responsible software development practices.

## Developer

**Brice Nyindie Djiwa**

Lamar University

Fall 2026

AI-Assisted Software Development Project
