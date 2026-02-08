# BharatSevak AI - Design Document

## 1. Design Overview

### High-Level System Design

BharatSevak AI is designed as a three-tier conversational AI platform that bridges the gap between citizens and government welfare schemes. The system follows a modular architecture with clear separation between user interface, business logic, and data layers.

**Core Design Philosophy**:
- **Simplicity First**: Minimize complexity to enable rapid development and easy maintenance
- **Accessibility Driven**: Design for users with varying technical literacy and language preferences
- **Scalability Ready**: Build with patterns that allow future growth without major refactoring
- **Privacy Conscious**: Minimize data collection and ensure user information protection

### Design Goals

1. **Simplicity**: Create an intuitive interface that requires no training or technical knowledge
2. **Accessibility**: Support multiple languages and interaction modes (text, voice)
3. **Scalability**: Design components that can handle growing user base and scheme database
4. **Maintainability**: Use modular design for easy updates and feature additions
5. **Cost-Effectiveness**: Leverage free and open-source technologies throughout

### Architecture Pattern

The system follows a **microservices-inspired architecture** with loosely coupled components:
- Frontend handles user interaction and presentation
- Backend orchestrates business logic and API management
- AI/NLP service processes natural language and generates responses
- Database stores scheme information and optional user data

---

## 2. User Experience Design

### 2.1 Interaction Flow

**Primary User Journey**:

1. **Entry**: User lands on simple, welcoming interface
2. **Greeting**: System presents friendly welcome message with example queries
3. **Query Input**: User asks question via text or voice in their preferred language
4. **Processing**: System analyzes query, extracts intent and entities
5. **Clarification** (if needed): System asks follow-up questions to gather missing information
6. **Recommendation**: System presents relevant schemes with explanations
7. **Details**: User can explore scheme details, eligibility, and application process
8. **Continuation**: User can ask follow-up questions or explore more schemes

**Conversation Design Principles**:
- Keep responses concise (2-3 sentences for summaries)
- Use simple, jargon-free language
- Provide clear next steps and options
- Maintain conversation context across multiple turns
- Allow users to restart or change topics easily

### 2.2 Text-Based Interaction

**Chat Interface Design**:
- Clean, messaging-app-style interface (familiar to most users)
- User messages aligned right, system responses aligned left
- Typing indicators to show system is processing
- Quick reply buttons for common follow-up actions
- Clear visual distinction between user and system messages

**Input Design**:
- Large, accessible text input field
- Placeholder text with example queries
- Character counter (optional, for long queries)
- Send button with clear icon
- Support for Enter key to send

### 2.3 Voice-Based Interaction

**Voice Interface Design**:
- Prominent microphone button with visual feedback
- Recording indicator (pulsing animation)
- Real-time transcription display (user sees what system heard)
- Option to edit transcribed text before sending
- Automatic playback of system responses (with option to disable)

**Voice Flow**:
1. User taps/clicks microphone button
2. System starts recording (visual indicator active)
3. User speaks their query
4. User taps button again or system auto-detects speech end
5. System transcribes and displays text
6. User confirms or edits transcription
7. System processes and responds (text + optional audio)

### 2.4 Multilingual Accessibility

**Language Selection**:
- Language selector prominently displayed on first visit
- Persistent language preference (stored in browser/session)
- Easy language switching without losing conversation context
- Support for Hindi, English, and one regional language initially

**Language Handling**:
- Automatic language detection from user input
- Consistent language use throughout conversation
- Scheme names displayed in both English and selected language
- Official terms preserved with translations in parentheses

### 2.5 Accessibility Considerations

**For Non-Technical Users**:
- No login required for basic functionality
- Minimal UI elements to reduce cognitive load
- Large, touch-friendly buttons (minimum 44x44px)
- High contrast color scheme for readability
- Simple navigation with clear back/home options

**For Users with Disabilities**:
- Screen reader compatible markup
- Keyboard navigation support
- Alt text for all images and icons
- Adjustable text size
- Voice as alternative to text input

**For Low-Literacy Users**:
- Icon-based navigation where possible
- Voice-first design option
- Visual cues and illustrations
- Minimal text in UI elements

---

## 3. System Components Design

### 3.1 Frontend Design

**Technology Choice**: React.js or Vue.js for dynamic, responsive interface

**Component Structure**:

- **ChatContainer**: Main conversation display area
- **MessageList**: Scrollable list of conversation messages
- **InputPanel**: Text input and voice button
- **SchemeCard**: Reusable component for displaying scheme information
- **LanguageSelector**: Dropdown for language selection
- **LoadingIndicator**: Shows processing state

**State Management**:
- Conversation history (messages array)
- User profile (extracted entities)
- Current language preference
- Loading/processing states
- Error states

**Responsive Design**:
- Mobile-first approach (most users on smartphones)
- Single-column layout for simplicity
- Collapsible scheme details on small screens
- Bottom-fixed input panel for easy thumb access

### 3.2 Backend Services Design

**Technology Choice**: Node.js with Express or Python with FastAPI

**API Endpoints**:
- `POST /api/chat`: Process user message and return response
- `POST /api/voice/transcribe`: Convert speech to text
- `POST /api/voice/synthesize`: Convert text to speech
- `GET /api/schemes`: Retrieve scheme information
- `GET /api/schemes/:id`: Get detailed scheme information
- `POST /api/recommend`: Get personalized scheme recommendations

**Service Responsibilities**:
- Request validation and sanitization
- Session management (conversation context)
- API orchestration (coordinate between NLP and database)
- Response formatting and error handling
- Rate limiting and basic security

**Session Management**:
- Stateless design using JWT or session tokens
- Conversation context stored temporarily (in-memory or Redis)
- Context expires after 30 minutes of inactivity
- No persistent storage of conversation history (privacy)

### 3.3 AI & NLP Processing Layer

**Design Approach**: Separate microservice or module for NLP tasks

**Core Components**:

1. **Language Detector**: Identifies input language
2. **Intent Classifier**: Determines user's goal (search, eligibility check, details)
3. **Entity Extractor**: Pulls out key information (age, location, occupation, etc.)
4. **Context Manager**: Maintains conversation state and resolves references
5. **Response Generator**: Creates natural language responses

**Processing Pipeline**:
```
User Input → Language Detection → Intent Classification → Entity Extraction 
→ Context Update → Query Processing → Response Generation → User Output
```

**Model Selection**:
- Use pre-trained models (BERT, mBERT, or IndicBERT)
- Fine-tune on custom dataset if time permits
- Fallback to rule-based systems for critical paths
- Hybrid approach: ML for understanding, rules for reliability

### 3.4 Eligibility & Recommendation Logic

**Matching Algorithm Design**:

1. **Profile Building**: Aggregate user information from conversation
2. **Scheme Filtering**: Filter schemes by hard eligibility criteria
3. **Relevance Scoring**: Rank schemes by match quality
4. **Explanation Generation**: Create human-readable reasons for recommendations

**Scoring Factors**:
- Exact match on required criteria (age, category, location): High weight
- Partial match on optional criteria: Medium weight
- Scheme popularity and success rate: Low weight
- Recency of scheme launch: Tie-breaker

**Eligibility Rules Engine**:
- Define schemes with structured eligibility criteria
- Support complex conditions (AND, OR, range checks)
- Handle missing information gracefully
- Suggest schemes with "likely eligible" vs "definitely eligible"

### 3.5 Scheme Knowledge Base

**Data Structure Design**:

Each scheme stored with:
- **Basic Info**: Name, description, department, launch date
- **Eligibility**: Structured criteria (age range, income limit, category, gender, occupation)
- **Benefits**: What the scheme provides
- **Application**: Process, documents required, deadlines
- **Metadata**: Tags, keywords, popularity score
- **Multilingual**: Translations for name and description

**Storage Design**:
- Relational database (PostgreSQL) for structured scheme data
- JSON fields for flexible eligibility criteria
- Full-text search indexes for keyword matching
- Optional: Vector embeddings for semantic search

**Data Organization**:
```
schemes/
  ├── central_schemes/
  ├── state_schemes/ (future)
  └── categories/
      ├── agriculture
      ├── education
      ├── health
      ├── women_welfare
      └── senior_citizens
```

---

## 4. Data Design

### 4.1 Data Types

**User Input Data** (Temporary):
- Query text/transcription
- Extracted entities (age, occupation, income, location, category)
- Conversation context
- Language preference
- Session ID

**Scheme Data** (Persistent):
- Scheme metadata and details
- Eligibility criteria
- Application information
- Multilingual content

**Analytics Data** (Optional):
- Query patterns (anonymized)
- Popular schemes
- System performance metrics

### 4.2 Data Flow

**Query Processing Flow**:
