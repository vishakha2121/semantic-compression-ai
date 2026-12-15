# AI Semantic Compression System

### Intelligent Meaning-Preserving Text Compression Powered by Generative AI

\<p align="center">   \<strong>Transform Complex Information into Compact, Structured, and Meaningful Representations\</strong> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.10%2B-blue?logo=python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)" />   \<img src="[https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi)" />   \<img src="[https://img.shields.io/badge/React-Frontend-61DAFB?logo=react](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react)" />   \<img src="[https://img.shields.io/badge/Google-Gemini%20AI-4285F4?logo=google](https://img.shields.io/badge/Google-Gemini%20AI-4285F4?logo=google)" />   \<img src="[https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite](https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite)" />   \<img src="[https://img.shields.io/badge/Status-Development-orange](https://img.shields.io/badge/Status-Development-orange)" />   \<img src="[https://img.shields.io/badge/License-MIT-green](https://img.shields.io/badge/License-MIT-green)" /> \</p>

---

## 1. Project Overview

The **AI Semantic Compression System** is an intelligent text compression application that reduces lengthy and complex information into compact representations while preserving its essential meaning, important concepts, factual details, and relationships.

Traditional compression algorithms such as ZIP and RAR operate at the byte or file level. They reduce storage requirements without understanding the meaning of the underlying information.

This project introduces a semantic-level approach to compression using Generative AI.

Instead of simply removing characters or applying conventional compression algorithms, the system analyzes the input text, identifies its important semantic components, extracts entities and relationships, and generates a concise representation.

The application uses Google's Gemini API as its AI reasoning engine, FastAPI for backend processing, React for the interactive frontend, and SQLite for persistent storage.

### Core Objective

Build an intelligent compression platform that can:

- Understand lengthy natural-language content.
- Identify important information and key concepts.
- Remove redundant and repetitive information.
- Preserve important facts, entities, and relationships.
- Generate concise semantic representations.
- Estimate compression efficiency.
- Evaluate meaning preservation.
- Visualize relationships between extracted entities.
- Reconstruct expanded explanations from compressed representations.
- Maintain a searchable history of previous compressions.

The system is designed as a practical demonstration of Generative AI, prompt engineering, semantic analysis, API integration, full-stack development, and database engineering.

---

## 2. The Problem Statement

Modern applications generate and consume enormous amounts of textual information.

Examples include:

- Technical documentation.
- Research papers.
- Business reports.
- Meeting transcripts.
- Customer conversations.
- Knowledge bases.
- Financial reports.
- Enterprise documents.
- Software engineering logs.
- Educational content.

Processing and storing large volumes of text can introduce unnecessary redundancy.

Traditional compression algorithms can reduce file size, but they do not understand which information is important.

For example, consider the following input:

**Original Text**

"The company was founded in 2010 by two engineers. Initially, the organization focused on cloud storage solutions. In 2015, the company successfully raised $10 million in Series A funding. By 2018, it had expanded its operations to five countries. Its major competitors included Company X and Company Y. The CEO believes artificial intelligence will significantly transform the technology industry."

**Semantic Compression Output**

```text
Company:
- Founded: 2010
- Founders: 2 engineers
- Initial Focus: Cloud Storage
- Funding: $10M Series A (2015)
- Expansion: 5 countries (2018)
- Competitors: Company X, Company Y
- Strategic Belief: AI will transform the technology industry
```

The compressed representation preserves the key information while removing unnecessary wording.

**Important:** Semantic compression is a meaning-oriented transformation, not necessarily a lossless compression algorithm. Some original wording, nuance, and contextual details may be lost. The system therefore evaluates preservation and makes the compressed representation available for inspection.

---

## 3. Key Features

### 3.1 AI-Powered Semantic Compression

Uses Google's Gemini API to analyze and transform lengthy text into concise, structured representations.

Features include:

- Context-aware compression.
- Redundancy identification.
- Key information extraction.
- Preservation of important facts.
- Structured output generation.
- Configurable compression instructions.

### 3.2 Compression Ratio Analysis

Measures the reduction in word count between original and compressed text.

Formula:

```text
Compression Ratio =
Compressed Word Count / Original Word Count
```

Percentage Reduction:

```text
Reduction Percentage =
(1 - Compression Ratio) * 100
```

Example:

```text
Original Words:       1,000
Compressed Words:       250

Compression Ratio:     0.25
Reduction:              75%
```

### 3.3 Meaning Preservation Evaluation

The system evaluates how effectively the compressed representation preserves important information.

Potential evaluation signals include:

- Semantic similarity.
- Keyword overlap.
- Important entity retention.
- Factual information preservation.

A combined evaluation score can be represented as:

```text
Meaning Preservation Score =
(w1 * Semantic Similarity) +
(w2 * Keyword Retention) +
(w3 * Entity Retention)
```

Where:

- `w1`, `w2`, and `w3` represent configurable weights.
- The weights should sum to 1.
- Individual metrics are normalized between 0 and 1.

The resulting score is displayed as a percentage.

**Note:** This score is an evaluation estimate, not a mathematical guarantee that every original fact has been preserved.

### 3.4 Entity Extraction

Identifies important entities from the original text.

Supported entity categories can include:

| Entity Type  | Description                 |
| ------------ | --------------------------- |
| PERSON       | Individual names            |
| ORGANIZATION | Companies and institutions  |
| LOCATION     | Geographic locations        |
| DATE         | Dates and time references   |
| CONCEPT      | Important ideas             |
| TECHNOLOGY   | Technical tools and systems |
| PRODUCT      | Products and services       |
| FINANCIAL    | Funding and monetary values |

### 3.5 Relationship Extraction

Extracts relationships between identified entities.

Example:

```text
Company A --FOUNDED_BY--> John Smith
Company A --RAISED_FUNDING--> Series A
Company A --OPERATES_IN--> United States
Company A --COMPETES_WITH--> Company B
```

The extracted relationships can be visualized using an interactive relationship graph.

### 3.6 Semantic Decompression

Provides an optional reconstruction feature.

The system uses the compressed representation as context and generates an expanded explanation.

This is semantic reconstruction rather than exact recovery of the original text.

### 3.7 Compression History

Stores previously processed documents and their results.

Users can:

- View previous compressions.
- Inspect original and compressed text.
- Review compression statistics.
- View extracted entities.
- Inspect relationships.
- Delete historical records.

### 3.8 Side-by-Side Comparison

Displays original and compressed content together.

This makes it easier to understand what information was retained, shortened, or potentially lost.

### 3.9 Data Export

Supports exporting compression results into:

- JSON
- TXT
- Markdown

### 3.10 Dashboard and Analytics

Provides an overview of system usage.

Potential dashboard metrics:

- Total compression operations.
- Average compression ratio.
- Average reduction percentage.
- Average meaning preservation score.
- Total words processed.
- Recent compression activity.

---

## 4. Technology Stack

### Backend

| Technology        | Purpose                         |
| ----------------- | ------------------------------- |
| Python            | Core backend programming        |
| FastAPI           | REST API framework              |
| Pydantic          | Request and response validation |
| SQLAlchemy        | ORM and database interaction    |
| SQLite            | Relational database             |
| Google Gemini API | Generative AI processing        |
| HTTPX             | HTTP communication              |
| Python-dotenv     | Environment configuration       |
| Uvicorn           | ASGI application server         |
| Pytest            | Backend testing                 |

### Frontend

| Technology    | Purpose                    |
| ------------- | -------------------------- |
| React.js      | Component-based UI         |
| Vite          | Frontend build tooling     |
| JavaScript    | Application logic          |
| Tailwind CSS  | Styling                    |
| Axios         | Backend API communication  |
| React Router  | Navigation                 |
| React Flow    | Relationship visualization |
| Framer Motion | UI animations              |
| Lucide React  | Icons                      |

### AI and Semantic Processing

- Google Gemini API.
- Prompt engineering.
- Semantic information extraction.
- Entity recognition.
- Relationship extraction.
- Semantic similarity evaluation.
- Structured AI responses.

### Database

SQLite provides lightweight relational storage for:

- Compression records.
- Extracted entities.
- Entity relationships.
- Compression statistics.
- Creation timestamps.

### Development Environment

- Visual Studio Code.
- Git.
- GitHub.
- Python 3.10+.
- Node.js 18+.
- npm.

---

## 5. System Architecture

The application follows a modular full-stack architecture.

```text
                 USER
                  |
                  v
       +----------------------+
       |    React Frontend    |
       |                      |
       |  Compression UI      |
       |  Results Dashboard   |
       |  History             |
       |  Relationship Graph  |
       +----------------------+
                  |
                  v
       +----------------------+
       |     Axios Client     |
       +----------------------+
                  |
                  v
       +----------------------+
       |    FastAPI Backend   |
       |                      |
       |  REST API Routers    |
       |  Request Validation  |
       |  Business Logic      |
       +----------------------+
                  |
          +-------+-------+
          |               |
          v               v
 +----------------+  +----------------+
 | Gemini Service |  | SQLite Database|
 |                |  |                |
 | AI Compression|  | Compressions   |
 | Entity Extract |  | Entities       |
 | Relationships |  | Relationships  |
 | Reconstruction|  | History        |
 +----------------+  +----------------+
          |
          v
 +----------------------+
 | Compression Results  |
 |                      |
 | Compressed Text      |
 | Meaning Score        |
 | Compression Ratio    |
 | Entities             |
 | Relationships        |
 +----------------------+
          |
          v
       FRONTEND
```

### Processing Workflow

1. The user enters lengthy text into the React application.
2. The frontend validates the input.
3. Axios sends the request to the FastAPI backend.
4. The backend validates the request using Pydantic.
5. The compression service invokes the Gemini API.
6. Gemini analyzes the content and generates a concise representation.
7. The relationship service extracts entities and connections.
8. The evaluation service calculates compression statistics and preservation indicators.
9. SQLAlchemy stores the results in SQLite.
10. FastAPI returns a structured response.
11. React displays the compressed content, statistics, and relationship graph.
12. The user can inspect, export, reconstruct, or revisit the result.

---

## 6. Project Structure

```text
ai-semantic-compression-system/
│
├── README.md
├── .gitignore
├── .env.example
├── docker-compose.yml
│
├── backend/
│   ├── requirements.txt
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   │
│   ├── models/
│   │   ├── __init__.py
│   │   ├── compression.py
│   │   ├── entity.py
│   │   └── relationship.py
│   │
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── compression.py
│   │   ├── entity.py
│   │   ├── relationship.py
│   │   └── stats.py
│   │
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── compression.py
│   │   ├── decompression.py
│   │   ├── history.py
│   │   ├── stats.py
│   │   └── health.py
│   │
│   ├── services/
│   │   ├── __init__.py
│   │   ├── gemini_service.py
│   │   ├── compression_service.py
│   │   ├── relationship_service.py
│   │   ├── meaning_score_service.py
│   │   ├── decompression_service.py
│   │   └── export_service.py
│   │
│   ├── prompts/
│   │   ├── compression_prompt.py
│   │   ├── relationship_prompt.py
│   │   └── decompression_prompt.py
│   │
│   ├── utils/
│   │   ├── __init__.py
│   │   ├── text_utils.py
│   │   ├── logger.py
│   │   └── exceptions.py
│   │
│   ├── db/
│   │   └── semantic_compression.db
│   │
│   └── tests/
│       ├── __init__.py
│       ├── test_compression.py
│       ├── test_relationships.py
│       └── test_api.py
│
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   ├── index.html
│   │
│   ├── public/
│   │   └── favicon.svg
│   │
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── index.css
│       │
│       ├── api/
│       │   ├── axiosClient.js
│       │   ├── compressionApi.js
│       │   ├── historyApi.js
│       │   └── statsApi.js
│       │
│       ├── components/
│       │   ├── layout/
│       │   │   ├── Navbar.jsx
│       │   │   ├── Sidebar.jsx
│       │   │   └── Footer.jsx
│       │   │
│       │   ├── common/
│       │   │   ├── Button.jsx
│       │   │   ├── Card.jsx
│       │   │   ├── Loader.jsx
│       │   │   ├── Toast.jsx
│       │   │   ├── Modal.jsx
│       │   │   └── Badge.jsx
│       │   │
│       │   ├── compressor/
│       │   │   ├── TextInputPanel.jsx
│       │   │   ├── CompressButton.jsx
│       │   │   ├── ResultPanel.jsx
│       │   │   ├── ComparisonView.jsx
│       │   │   ├── StatsCards.jsx
│       │   │   ├── RelationshipGraph.jsx
│       │   │   ├── EntityList.jsx
│       │   │   └── ExportMenu.jsx
│       │   │
│       │   ├── history/
│       │   │   ├── HistoryTable.jsx
│       │   │   ├── HistoryCard.jsx
│       │   │   └── HistoryDetailModal.jsx
│       │   │
│       │   └── dashboard/
│       │       ├── OverviewStats.jsx
│       │       └── RecentActivity.jsx
│       │
│       ├── pages/
│       │   ├── HomePage.jsx
│       │   ├── CompressPage.jsx
│       │   ├── HistoryPage.jsx
│       │   ├── DashboardPage.jsx
│       │   └── NotFoundPage.jsx
│       │
│       ├── hooks/
│       │   ├── useCompression.js
│       │   ├── useHistory.js
│       │   ├── useStats.js
│       │   └── useToast.js
│       │
│       ├── context/
│       │   └── ThemeContext.jsx
│       │
│       ├── utils/
│       │   ├── formatters.js
│       │   ├── download.js
│       │   └── constants.js
│       │
│       └── assets/
│           ├── images/
│           │   ├── hero-bg.svg
│           │   └── logo.svg
│           └── icons/
│
├── docs/
│   ├── ARCHITECTURE.md
│   ├── API_DOCS.md
│   ├── SETUP_GUIDE.md
│   ├── DEMO_SCRIPT.md
│   └── SCREENSHOTS/
│       ├── home.png
│       ├── compress.png
│       ├── history.png
│       └── dashboard.png
│
└── scripts/
    ├── seed_db.py
    └── test_gemini.py
```

---

## 7. Backend Architecture

The backend is developed using FastAPI and follows a modular service-oriented structure.

### 7.1 API Layer

The API layer handles:

- HTTP requests.
- Request validation.
- Response serialization.
- Error handling.
- Routing.
- Cross-origin resource sharing.

### 7.2 Service Layer

The service layer contains the main business logic.

**Gemini Service**

Responsible for communicating with Google's Gemini API.

Responsibilities:

- API initialization.
- Prompt submission.
- AI response processing.
- Response validation.
- Error and timeout handling.

**Compression Service**

Responsible for orchestrating the semantic compression workflow.

Responsibilities:

- Input processing.
- AI compression.
- Output validation.
- Compression statistics.
- Database persistence.

**Relationship Service**

Responsible for extracting entities and their relationships.

Responsibilities:

- Entity identification.
- Entity classification.
- Relationship extraction.
- Structured relationship generation.

**Meaning Score Service**

Responsible for evaluating information preservation.

Responsibilities:

- Similarity evaluation.
- Keyword retention.
- Entity retention.
- Combined preservation score.

**Decompression Service**

Responsible for generating expanded semantic explanations.

**Export Service**

Responsible for preparing JSON, TXT, and Markdown exports.

---

## 8. AI Integration – Google Gemini API

Google Gemini is used as the primary Generative AI engine.

The application does not require a locally hosted GPU model.

All AI inference requests are sent to the cloud-based Gemini API.

This makes the application suitable for CPU-only development environments.

### AI Processing Responsibilities

1. Analyze the original content.
2. Understand the contextual meaning.
3. Identify key information.
4. Remove unnecessary repetition.
5. Preserve important relationships.
6. Generate structured compressed output.
7. Extract entities and relationships.
8. Support semantic reconstruction.

### Example Compression Prompt

```text
You are an advanced semantic compression engine.

Your task is to compress the provided text while
preserving its essential meaning and information.

Instructions:

1. Understand the complete input.
2. Identify the main ideas and key facts.
3. Extract important entities.
4. Identify relationships between entities.
5. Remove redundant information.
6. Preserve names, dates, numbers, and important facts.
7. Maintain the original context.
8. Generate a concise structured representation.
9. Do not invent missing information.
10. Return valid structured JSON.

The compressed representation should be
significantly shorter than the original text
without unnecessarily sacrificing meaning.

Input:
{original_text}
```

### Example Structured Response

```json
{
  "compressed_text": "Company founded in 2010 by two engineers; cloud storage focus; raised $10M Series A in 2015; expanded to five countries by 2018.",
  "key_concepts": [
    "Company Foundation",
    "Cloud Storage",
    "Funding",
    "International Expansion"
  ],
  "entities": [
    {
      "name": "Company",
      "type": "ORGANIZATION"
    },
    {
      "name": "Cloud Storage",
      "type": "CONCEPT"
    }
  ],
  "relationships": [
    {
      "source": "Company",
      "target": "Cloud Storage",
      "relation": "FOCUSED_ON"
    }
  ]
}
```

---

## 9. Database Design

The project uses SQLite with SQLAlchemy ORM.

### Table 1: Compressions

Stores the primary compression records.

| Column                | Type     | Description                  |
| --------------------- | -------- | ---------------------------- |
| id                    | Integer  | Primary key                  |
| original_text         | Text     | Original input               |
| compressed_text       | Text     | Compressed output            |
| original_word_count   | Integer  | Original word count          |
| compressed_word_count | Integer  | Compressed word count        |
| compression_ratio     | Float    | Compression ratio            |
| meaning_score         | Float    | Estimated preservation score |
| created_at            | DateTime | Creation timestamp           |

### Table 2: Entities

Stores entities extracted from text.

| Column         | Type    | Description     |
| -------------- | ------- | --------------- |
| id             | Integer | Primary key     |
| compression_id | Integer | Foreign key     |
| name           | Text    | Entity name     |
| entity_type    | Text    | Entity category |

### Table 3: Relationships

Stores relationships between extracted entities.

| Column         | Type    | Description           |
| -------------- | ------- | --------------------- |
| id             | Integer | Primary key           |
| compression_id | Integer | Foreign key           |
| source_entity  | Text    | Source entity         |
| target_entity  | Text    | Target entity         |
| relation_type  | Text    | Relationship category |

### Database Relationships

```text
Compressions
    |
    | One-to-Many
    |
    +-------- Entities
    |
    +-------- Relationships
```

---

## 10. REST API Documentation

The FastAPI backend exposes REST endpoints for compression, reconstruction, history, statistics, and health monitoring.

Base URL:

```text
http://localhost:8000
```

### Health Check

**GET /api/health**

Checks whether the backend is running.

### Semantic Compression

**POST /api/compress**

Accepts original text and returns the semantic compression result.

Example request:

```json
{
  "text": "Enter your lengthy document here."
}
```

Expected response structure:

```json
{
  "id": 1,
  "original_text": "Original document content",
  "compressed_text": "Concise semantic representation",
  "original_word_count": 500,
  "compressed_word_count": 125,
  "compression_ratio": 0.25,
  "reduction_percentage": 75.0,
  "meaning_score": 0.92,
  "entities": [],
  "relationships": [],
  "created_at": "2026-12-15T12:00:00"
}
```

The values above illustrate the response format and are not measured project results.

### Semantic Decompression

**POST /api/decompress**

Generates an expanded explanation from compressed semantic content.

### Retrieve Compressions

**GET /api/compressions**

Returns stored compression records.

### Retrieve Single Compression

**GET /api/compressions/{id}**

Returns the details of a specific compression.

### Delete Compression

**DELETE /api/compressions/{id}**

Deletes a stored compression record.

### Compression History

**GET /api/history**

Returns historical compression activity.

### Dashboard Statistics

**GET /api/stats/overview**

Returns aggregate statistics.

### Export Results

**GET /api/export/{id}?format=json**

Exports a compression record.

Supported formats:

- json
- txt
- md

Interactive API documentation is available through FastAPI Swagger UI:

```text
http://localhost:8000/docs
```

---

## 11. Frontend Architecture and UI

The frontend is developed using React and Vite.

The interface follows a modern dark glassmorphism design with gradient accents.

### Design Direction

- Dark background.
- Purple, cyan, and pink gradients.
- Glass-effect cards.
- Responsive layouts.
- Animated statistics.
- Interactive entity graphs.
- Smooth transitions.
- Clean typography.

### Main Application Pages

**Home Page**

- Project introduction.
- Hero section.
- Feature overview.
- Navigation.
- Start compression CTA.

**Compression Workspace**

- Text input panel.
- Character and word counter.
- Compression action.
- Original and compressed comparison.
- Compression statistics.
- Meaning preservation indicator.
- Entity extraction results.
- Relationship graph.
- Export functionality.

**History Page**

- Previous compression records.
- Search and filtering.
- Compression details.
- Delete functionality.

**Dashboard Page**

- Total compression count.
- Average reduction percentage.
- Average meaning score.
- Recent activity.

### Relationship Visualization

React Flow is used to represent entities and their relationships as an interactive graph.

Example:

```text
       Company
          |
          | FOUNDED_BY
          |
        Founder

       Company
          |
          | RAISED_FUNDING
          |
       Series A

       Company
          |
          | COMPETES_WITH
          |
      Competitor
```

---

## 12. Installation and Setup

Follow these instructions to run the project locally.

### Prerequisites

Install the following:

- Python 3.10 or higher.
- Node.js 18 or higher.
- npm.
- Git.
- Visual Studio Code.
- Google Gemini API key.

Check installed versions:

```bash
python --version
node --version
npm --version
git --version
```

### Step 1: Clone the Repository

```bash
git clone https://github.com/vishakha2121/semantic-compression-ai.git
```

Navigate to the project:

```bash
cd semantic-compression-ai
```

### Step 2: Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment on Windows CMD:

```cmd
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Step 3: Configure Environment Variables

Create a `.env` file inside the backend directory.

```env
GEMINI_API_KEY=your_gemini_api_key

DATABASE_URL=sqlite:///./db/semantic_compression.db

APP_ENV=development

DEBUG=True
```

Obtain an API key from:

[https://aistudio.google.com/apikey](https://aistudio.google.com/apikey)

Never commit your actual API key to GitHub.

### Step 4: Start the Backend

From the backend directory:

```bash
uvicorn main:app --reload
```

Backend URL:

```text
http://localhost:8000
```

Swagger documentation:

```text
http://localhost:8000/docs
```

### Step 5: Frontend Setup

Open a second terminal.

Navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Create a frontend `.env` file if required:

```env
VITE_API_BASE_URL=http://localhost:8000
```

Start the development server:

```bash
npm run dev
```

Frontend URL:

```text
http://localhost:5173
```

### Step 6: Access the Application

Open the frontend URL in your browser.

```text
http://localhost:5173
```

The backend and frontend should both be running.

---

## 13. Environment Configuration

The application uses environment variables to separate configuration from source code.

| Variable          | Description                  |
| ----------------- | ---------------------------- |
| GEMINI_API_KEY    | Google Gemini API credential |
| DATABASE_URL      | SQLite database connection   |
| APP_ENV           | Application environment      |
| DEBUG             | Debugging configuration      |
| VITE_API_BASE_URL | Backend URL for frontend     |

Example `.env.example`:

```env
GEMINI_API_KEY=your_api_key_here
DATABASE_URL=sqlite:///./db/semantic_compression.db
APP_ENV=development
DEBUG=True
```

The frontend must never contain the Gemini API key. All Gemini requests should be made through the backend.

---

## 14. Testing Strategy

The project includes a backend testing structure using Pytest.

### Compression Tests

Validate:

- Empty input handling.
- Valid text processing.
- Compression response structure.
- Word count calculations.
- Compression ratio calculations.
- Error handling.

### Relationship Tests

Validate:

- Entity extraction.
- Entity classification.
- Relationship structure.
- Missing entity handling.

### API Tests

Validate:

- Health endpoint.
- Compression endpoint.
- History endpoint.
- Statistics endpoint.
- Decompression endpoint.

Run tests:

```bash
pytest
```

For more detailed output:

```bash
pytest -v
```

---

## 15. Security and Error Handling

Security and reliability are important considerations.

The application should implement:

- Environment-based API key management.
- Input validation.
- API request timeouts.
- Gemini API error handling.
- Database transaction management.
- CORS configuration.
- Safe JSON parsing.
- Request size limits.
- Logging and exception handling.
- Protection against accidental secret exposure.

Since original documents may contain sensitive information, users should avoid submitting confidential data unless appropriate privacy and security controls are in place.

---

## 16. Performance Considerations

The application is designed to run on CPU-only development systems.

The computationally intensive AI inference is handled by the cloud-based Gemini API.

Local processing primarily involves:

- Text validation.
- Word counting.
- JSON parsing.
- Database operations.
- Response formatting.
- Frontend rendering.

Performance improvements can include:

- Limiting maximum input size.
- Reducing unnecessary Gemini requests.
- Reusing validated results.
- Implementing request timeouts.
- Paginating history records.
- Optimizing database queries.
- Separating AI processing from API response handling for larger workloads.

Actual performance depends on the Gemini model, API availability, input size, network latency, and rate limits.

---

## 17. Important Evaluation Metrics

The system uses several indicators to evaluate compression quality.

| Metric                 | Purpose                              |
| ---------------------- | ------------------------------------ |
| Original Word Count    | Measures input size                  |
| Compressed Word Count  | Measures output size                 |
| Compression Ratio      | Measures relative output size        |
| Reduction Percentage   | Measures word reduction              |
| Semantic Similarity    | Estimates meaning similarity         |
| Keyword Retention      | Measures important keyword retention |
| Entity Retention       | Measures entity preservation         |
| Relationship Retention | Measures connection preservation     |

A shorter output is not automatically a better output.

The goal is to balance compression efficiency with information preservation.

---

## 18. Limitations

The current project has several important limitations.

1. Semantic compression may lose subtle context or nuance.
2. Semantic decompression cannot guarantee exact original text recovery.
3. Meaning preservation scores are estimates.
4. Gemini API usage depends on internet connectivity.
5. API quotas and rate limits may affect processing.
6. Large documents may require chunking and hierarchical compression.
7. Relationship extraction may produce incomplete or ambiguous results.
8. AI-generated outputs require validation.
9. SQLite is intended for lightweight local usage rather than high-concurrency enterprise workloads.

These limitations are important when interpreting compression quality.

---

## 19. Future Enhancements

The project can be extended in several directions.

### Advanced AI Capabilities

- Multi-document semantic compression.
- Hierarchical document compression.
- Context-aware adaptive compression.
- Domain-specific compression prompts.
- Multi-language semantic compression.
- Improved factual consistency evaluation.
- Retrieval-augmented semantic compression.

### Document Processing

- PDF upload support.
- DOCX support.
- TXT document processing.
- CSV content summarization.
- Research paper compression.
- Batch document processing.

### Advanced Evaluation

- Dedicated semantic similarity models.
- Benchmark datasets.
- Human evaluation workflows.
- Fact-level preservation analysis.
- Hallucination detection.
- Compression quality benchmarking.

### Infrastructure Improvements

- PostgreSQL database support.
- Redis caching.
- Background processing.
- Docker deployment.
- Cloud hosting.
- Authentication and authorization.
- Monitoring and analytics.

### Enterprise Applications

Potential applications include:

- Enterprise knowledge management.
- Technical documentation optimization.
- Research paper analysis.
- Business intelligence.
- Meeting transcript compression.
- Customer support knowledge systems.
- AI-powered information retrieval.

---

## 20. Learning Outcomes

This project demonstrates practical experience in:

- Generative AI application development.
- Google Gemini API integration.
- Prompt engineering.
- Semantic information processing.
- Entity and relationship extraction.
- Python backend engineering.
- FastAPI REST API development.
- React frontend development.
- SQL database design.
- SQLAlchemy ORM.
- Full-stack application integration.
- API testing.
- Error handling.
- Git and GitHub workflows.
- Software architecture and modular development.

---

## 21. Project Demonstration

For project evaluation, demonstrate the following workflow:

1. Open the application.
2. Enter a lengthy document.
3. Execute semantic compression.
4. Review the generated compressed representation.
5. Compare the original and compressed text.
6. Inspect the compression ratio.
7. Examine the meaning preservation score.
8. Explore extracted entities.
9. View the relationship graph.
10. Reconstruct an expanded explanation.
11. Export the results.
12. Open the history page and review saved records.

### Recommended Screenshots

Add screenshots to:

```text
docs/SCREENSHOTS/
```

Suggested images:

- `home.png`
- `compress.png`
- `comparison.png`
- `relationship-graph.png`
- `history.png`
- `dashboard.png`

---

## 22. Interview Explanation

**Question: What is your project about?**

The AI Semantic Compression System is a Generative AI-powered application that compresses lengthy textual information while preserving its essential meaning, facts, entities, and relationships.

Unlike traditional compression algorithms that operate at the byte level, this application works at the semantic level. It uses Google's Gemini API to understand the content, identify important information, remove redundancy, and generate a compact representation.

The backend is developed using FastAPI and Python, while React provides an interactive frontend. SQLite stores compression records, entities, and relationships.

The application also calculates compression statistics, evaluates meaning preservation, visualizes entity relationships, and supports semantic reconstruction.

**Question: How is this different from ZIP compression?**

ZIP compression reduces file size through algorithms that identify redundant byte patterns.

My application uses Generative AI to understand textual meaning and generate a shorter representation of the information.

ZIP aims at lossless data recovery, whereas semantic compression prioritizes preserving important meaning. Therefore, semantic compression is not a replacement for lossless file compression.

**Question: How do you measure compression efficiency?**

I compare the original and compressed word counts and calculate the compression ratio and reduction percentage.

I also evaluate preservation using semantic similarity, keyword retention, and entity retention.

**Question: Why did you choose Gemini API?**

Gemini provides cloud-based Generative AI capabilities, which allows the application to perform AI inference without requiring a locally available GPU.

It also supports structured output generation and complex natural-language processing tasks.

**Question: Can you recover the exact original document?**

No. Semantic decompression generates an expanded explanation based on the compressed representation. It cannot guarantee exact recovery because some original wording and details may have been discarded.

---

## 23. Repository Information

**Project Name:** AI Semantic Compression System

**Repository:** [semantic-compression-ai](https://github.com/vishakha2121/semantic-compression-ai)

**Developer:** Vishakha Katmore

**Primary Language:** Python and JavaScript

**Project Category:** Generative AI / Full-Stack AI Application

**AI Provider:** Google Gemini API

**Backend:** FastAPI

**Frontend:** React + Vite

**Database:** SQLite

**Development Environment:** CPU-only compatible

---

## 24. License

This project is licensed under the MIT License.

You are free to use, modify, and distribute this software under the terms of the license.

See the `LICENSE` file for details.

---

## 25. Acknowledgements

- Google for Gemini API and Generative AI capabilities.
- FastAPI for the backend framework.
- React for frontend development.
- Vite for frontend tooling.
- SQLite for lightweight relational storage.
- SQLAlchemy for database management.
- React Flow for interactive relationship visualization.
- Open-source developer community.

---

\<p align="center">
&#x20; \<strong>AI Semantic Compression System\</strong>
&#x20; \<br/>
&#x20; Making Information Smaller Without Losing What Matters.
&#x20; \<br/>\<br/>
&#x20; Built with Python, FastAPI, React, SQLite, and Google Gemini AI.
\</p>
