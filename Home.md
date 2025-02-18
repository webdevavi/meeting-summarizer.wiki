## 1. Project Overview

**Project Name:** EchoNotes  
**Purpose:**  
This project is a personal portfolio project that demonstrates the integration of open source speech-to-text transcription, speaker diarization, natural language processing (NLP) for summarization and action item extraction, and task management—all built using the MERN stack with Next.js, GraphQL, and TypeScript.

**Target Audience:**  
- **Personal Portfolio:** Showcase technical expertise in building real-time AI-driven applications.  
- **Employers/Recruiters:** Demonstrate proficiency with modern web technologies, open source tools, and complex integrations.

## 2. Project Scope and Features

### 2.1 Core Features

#### Real-Time Transcription
- **Description:**  
  Convert meeting audio into text in real time using open source transcription tools (e.g., [Vosk](https://github.com/alphacep/vosk-api)).
- **User Story:**  
  *"As a meeting participant, I want the application to transcribe my meeting audio in real time so that I can refer back to important details during and after the meeting."*
- **Acceptance Criteria:**
  - Transcription updates live with a delay of no more than 3 seconds.
  - The text output is clear and accurate for typical meeting audio.

#### Speaker Diarization (Speaker Identification)
- **Description:**  
  Identify and label different speakers during a meeting using open source diarization tools (e.g., [Pyannote-Audio](https://github.com/pyannote/pyannote-audio) or [Kaldi](https://github.com/kaldi-asr/kaldi)).
- **User Story:**  
  *"As a meeting participant, I want the system to distinguish between speakers so that I can attribute comments and action items to the correct individuals."*
- **Acceptance Criteria:**
  - Speaker labels are appended to transcribed text.
  - The diarization solution correctly distinguishes at least 80% of speakers in test sessions.

#### Meeting Summarization
- **Description:**  
  Generate concise meeting summaries using open source NLP models (e.g., Hugging Face Transformers like BART or T5).
- **User Story:**  
  *"As a busy professional, I want a summary of the meeting to quickly review key points and decisions so I can focus on the most important details."*
- **Acceptance Criteria:**
  - A summary is generated once the meeting ends.
  - The summary accurately captures the main discussion points and decisions.

#### Action Item Extraction & Task Management
- **Description:**  
  Analyze the transcript to extract actionable items using NLP (e.g., spaCy or Hugging Face models) and integrate these into a built-in task management system.
- **User Story:**  
  *"As a team member, I want the system to extract and list actionable items from the meeting transcript so that I can easily track follow-up tasks."*
- **Acceptance Criteria:**
  - Action items are correctly identified and attributed to the relevant speaker.
  - Users can view, assign, and update the status of these tasks within the application.

#### User Authentication and Calendar Integration
- **Description:**  
  Use Google OAuth for user authentication and to fetch meeting schedules via the Google Calendar API.
- **User Story:**  
  *"As a user, I want to securely log in with my Google account and have my calendar meetings imported so that I can quickly access relevant meeting details."*
- **Acceptance Criteria:**
  - Secure OAuth flow is implemented.
  - Meetings from the user's calendar are fetched and displayed.

#### Real-Time Data Streaming
- **Description:**  
  Use WebSockets to stream real-time transcription and speaker data to the frontend.
- **User Story:**  
  *"As a user, I want to see live updates of the transcription and speaker labels on my dashboard during a meeting."*
- **Acceptance Criteria:**
  - The system pushes updates to the client with minimal latency.
  - The UI reflects changes in real time without requiring a refresh.

## 3. Technology Stack

- **Backend:** Node.js, Express, GraphQL (Apollo Server)
- **Frontend:** Next.js, React, TypeScript, Apollo Client
- **Database:** MongoDB (using MongoDB Atlas free tier)
- **Transcription:** Vosk (open source)
- **Speaker Diarization:** Pyannote-Audio or Kaldi (open source)
- **NLP Summarization:** Hugging Face Transformers (open source models like BART or T5)
- **Task Management:** Custom solution built with MongoDB and React
- **User Authentication:** Google OAuth (via open source libraries)
- **Real-Time Communication:** WebSockets

## 4. Architecture Overview

- **API Layer:** GraphQL endpoints for transcription, summarization, task management, and calendar integration.
- **Data Flow:** 
  1. **Audio Input:** Captured either from a recorded meeting or a live audio stream.
  2. **Transcription & Diarization:** Processed using Vosk and Pyannote-Audio/Kaldi; results sent to the backend.
  3. **NLP Processing:** The transcript is passed through summarization and action item extraction modules.
  4. **Data Storage:** All data is persisted in MongoDB.
  5. **Real-Time Updates:** WebSocket server streams live updates to the frontend.
  6. **User Interface:** Next.js renders the meeting dashboard, live transcription, summaries, and task management interface.

## 5. Detailed User Stories & Acceptance Criteria

### User Story 1: Real-Time Transcription
- **Description:**  
  *"As a meeting participant, I want to see live transcription of meeting audio so that I can follow along in real time."*
- **Acceptance Criteria:**
  - Audio is transcribed with a maximum delay of 3 seconds.
  - Transcription is updated continuously on the UI.

### User Story 2: Speaker Diarization
- **Description:**  
  *"As a meeting participant, I want the system to distinguish between speakers so that I can see who said what."*
- **Acceptance Criteria:**
  - Each segment of transcription includes a speaker label.
  - The diarization system achieves at least 80% accuracy in labeling speakers.

### User Story 3: Meeting Summarization
- **Description:**  
  *"As a busy professional, I want a concise summary of the meeting so that I can quickly review key points."*
- **Acceptance Criteria:**
  - A summary is generated at the end of each meeting.
  - The summary includes the main discussion points and decisions.

### User Story 4: Action Item Extraction
- **Description:**  
  *"As a team member, I want action items extracted from the transcript to help track follow-up tasks."*
- **Acceptance Criteria:**
  - Action items are clearly identified and attributed to specific speakers.
  - Users can mark action items as complete or update their status.

### User Story 5: Authentication & Calendar Integration
- **Description:**  
  *"As a user, I want to securely log in with my Google account and have my calendar meetings imported."*
- **Acceptance Criteria:**
  - OAuth authentication is implemented securely.
  - Upcoming meetings are fetched from Google Calendar and displayed.

## 6. Database Schema Overview

### Users Collection
- **Fields:**  
  - `userId` (String, unique)
  - `email` (String)
  - `name` (String)
  - `oauthToken` (String)
  - `createdAt` (Date)

### Meetings Collection
- **Fields:**  
  - `meetingId` (String, unique)
  - `userId` (String, foreign key to Users)
  - `title` (String)
  - `scheduledAt` (Date)
  - `transcript` (Array of objects containing text, speaker labels, and timestamps)
  - `summary` (String)
  - `actionItems` (Array of objects with description, speaker, status, deadlines)
  - `createdAt` (Date)

## 7. Next Steps

1. **Prototype:**  
   Build a simple prototype focusing on real-time transcription using Vosk and display the output on a basic Next.js page.

2. **Incremental Development:**  
   Gradually integrate speaker diarization, then add NLP summarization and action item extraction. Test each module independently.

3. **Integrate Task Management:**  
   Develop the UI for creating and tracking tasks, and connect this with the action items generated from the meeting summary.

4. **Final Integration:**  
   Ensure all modules communicate correctly using GraphQL endpoints and real-time WebSocket streams. Test the end-to-end workflow.

5. **Documentation & Portfolio:**  
   Update the documentation regularly as you build the project. Prepare a final presentation that outlines your challenges, solutions, and technical achievements.

---

*End of Documentation*
