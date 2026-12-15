# 👻 Ghost Hands
### AI-Powered Accessibility Companion for the Web

**Don't explain the interface. Illuminate it.**

Ghost Hands is an AI-assisted browser guidance system designed to make digital interfaces easier to navigate for everyone, especially people who face physical, visual, language, or digital-literacy barriers.

Instead of simply explaining what users need to do, Ghost Hands visually guides them through unfamiliar digital tasks using step-by-step instructions and on-screen assistance.

## 🌟 Problem Statement

Many people struggle to navigate websites and complete online tasks because of complex interfaces, unclear instructions, and accessibility barriers.

Traditional tutorials explain the process but often fail to provide guidance directly within the interface.

Ghost Hands addresses this gap by bringing contextual, AI-powered assistance directly to the user's browser.

## 💡 Our Solution

Ghost Hands combines AI-based task planning with browser-level visual guidance.

The system analyzes relevant webpage elements, understands the user's intended task, and generates a structured sequence of steps. These steps are presented through visual guidance, allowing users to interact with the actual webpage while remaining in control.

## ✨ Key Features

- **AI-Powered Task Planning:** Generates step-by-step guidance based on the user's intent and webpage context.
- **Visual Guidance:** Uses highlights, pointers, and on-screen cues to guide users through interface elements.
- **Accessibility-Focused Design:** Aims to support users with different accessibility and digital-literacy needs.
- **Human-in-the-Loop Interaction:** Users remain in control and perform actions themselves.
- **Safety Validation:** Validates AI-generated instructions and rejects unsafe or unsuitable guidance.
- **Fallback Planning:** Provides rule-based guidance when AI-generated plans are unavailable or fail validation.
- **Session Management:** Tracks guidance sessions and their progress.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend development |
| FastAPI | Backend API framework |
| Google Gemini API | AI-powered task planning |
| HTML5 | Webpage structure |
| CSS3 | Interface styling |
| JavaScript | Browser interaction and frontend logic |
| Chrome Extension APIs | Browser integration |
| Pydantic | Data validation |
| Pytest | Testing |

## ⚙️ System Architecture

1. **User Intent:** The user describes the task they want to complete.
2. **Page Snapshot:** The browser extension collects relevant webpage information.
3. **AI Planning:** The backend sends the task and sanitized page context to the AI planner.
4. **Safety Validation:** The generated plan is checked against validation and safety rules.
5. **Visual Guidance:** Validated instructions are communicated to the browser interface.
6. **User Interaction:** The user follows the guidance and completes the task.

## 📁 Project Structure

```text
ghost/
│
├── extension/              # Chrome extension
├── demo-page.html           # Scholarship application demo
├── index.html               # Frontend interface
├── main.py                  # FastAPI application
├── gemini_client.py         # Gemini integration
├── policy.py                # Safety and validation logic
├── schemas.py               # Request/response schemas
├── sessions.py              # Session management
├── plan_cache.py            # Plan caching
├── script.js                # Frontend interactions
├── styles.css               # UI styling
├── requirements.txt         # Python dependencies
├── test_api.py              # API tests
├── test_policy.py           # Policy tests
└── smoke_check.py           # Smoke testing
```

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or above
- Google Gemini API key
- Google Chrome browser

### 1. Clone the Repository

```bash
git clone https://github.com/gitanshiverma/ghost.git
cd ghost
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**macOS/Linux:**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file and add your Gemini API key:

```env
GEMINI_API_KEY=your_api_key_here
```

Keep your API key private. Never commit `.env` files or credentials to GitHub.

### 5. Run the Backend

Run the FastAPI application using the appropriate package import path for your local project structure.

### 6. Load the Chrome Extension

1. Open Chrome.
2. Navigate to `chrome://extensions/`.
3. Enable Developer Mode.
4. Select **Load unpacked**.
5. Select the project's `extension` folder.

## 🧪 Testing

The project includes tests for API functionality and safety policies.

Run the test suite:

```bash
pytest
```

## 🎯 Project Vision

Our vision is to make technology more inclusive by reducing the complexity of digital interactions.

Ghost Hands aims to transform digital assistance from passive instructions into interactive, contextual guidance — helping users navigate technology with greater confidence and independence.

## 🔐 Privacy & Safety

- Uses permission-scoped browser interaction.
- Sanitizes webpage information before planning.
- Validates AI-generated instructions.
- Keeps users in control of their actions.
- The scholarship demo simulates form submission locally and does not submit real applications.

## 👩‍💻 Contributors

Developed as an accessibility-focused AI project.

**GitHub Repository:**  
https://github.com/gitanshiverma/ghost

---

*Ghost Hands — Making the digital world more accessible, one step at a time.*
