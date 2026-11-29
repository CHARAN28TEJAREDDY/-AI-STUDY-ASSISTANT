# StudyBuddy — AI Study Assistant

StudyBuddy is a Streamlit application that helps students turn their own class notes and study materials into explanations, revision notes, and practice quizzes. It uses Google Gemini to respond to questions and generate learning content based on the material the student provides. Conversation, notes, activity, and quiz records are stored locally in SQLite so they can be revisited later.

## What the application does

### Home dashboard

The home page brings the study tools together in one place. It shows a learning overview and recent study progress, including tracked activities such as generating notes and completing quizzes.

### AI Study Chat

Ask questions about a topic, request explanations, or follow up to clarify an answer. Replies are streamed from Gemini as they are produced. Chats are saved as conversations, and the sidebar lets you switch between conversations, rename them, clear their messages, or delete them.

### Notes Summarizer

Paste study material or upload a PDF or text file. Choose a notes style—simple explanations, exam-oriented notes, or quick revision notes—and generate a summary with Gemini. Generated notes are saved in the app and can be downloaded as PDF or plain text. PDF text extraction works with selectable text; scanned image-only PDFs may not contain extractable text.

### MCQ Generator

Create a multiple-choice practice test from pasted material or an uploaded PDF or text file. Choose 5, 10, 15, or 20 questions and an easy, medium, or hard difficulty. Each question has four options and an explanation. Answer questions in the app, see your score, and review your answers when you finish. Quiz attempts are saved and can be retaken from history.

### Interactive Quiz

Build a quiz from pasted material or an uploaded file, with configurable question count, difficulty, exam mode, and question formats. Supported formats include fill-in-the-blank, true or false, matching, ordering, assertion and reason, multiple select, numerical, scenario, and short answer. The app gives feedback and an explanation as you work, then shows your results and answer review. Attempts are saved for later review and retakes.

### Query History

Search saved conversations and quiz attempts. Reopen chat transcripts, inspect saved quiz questions and scores, and retake a saved quiz.

## How it works

- **Interface:** Streamlit provides the interactive web application.
- **AI:** The Google GenAI Python SDK sends prompts and study material to Gemini for chat responses, notes, and quiz questions. An API key is required.
- **Storage:** SQLite stores conversations and messages, generated notes, study activity, and quiz attempts in `study_assistant_recovered.db` beside the application files. The database is created and initialized by the application when it starts. The folder also contains `study_assistant.db`, but the current code does not use that file. Both database files are local data and are excluded from Git by `.gitignore`; keep a backup before moving or removing either one.
- **Files:** `pypdf` extracts text from PDFs, and `reportlab` creates downloadable PDF notes.

## Run locally

1. Install Python and open a terminal in the project directory.
2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Create `.streamlit/secrets.toml` and add your Gemini API key:

   ```toml
   GEMINI_API_KEY = "your-gemini-api-key"
   ```

4. Start the application:

   ```bash
   streamlit run app.py
   ```

Streamlit will print a local address to open in your browser. Keep the API key private; do not commit `secrets.toml` to a public repository.

## Project files

- `app.py` — Streamlit pages, navigation, and application flow
- `ai_engine.py` — Gemini chat and AI response handling
- `notes_summarizer.py` — note generation, PDF text extraction, and PDF export
- `mcq_generator.py` — multiple-choice question generation
- `interactive_quiz.py` — interactive quiz generation and answer checking
- `quiz_render.py` — renders interactive quiz questions
- `database.py` — SQLite setup and persistence helpers
- `requirements.txt` — pinned Python dependencies
- `.gitignore` — excludes local secrets, databases, and generated files from new Git commits

## Requirements

Python, a Gemini API key, and the packages listed in `requirements.txt` are needed to run the application. AI-powered features require an internet connection to reach Gemini.
