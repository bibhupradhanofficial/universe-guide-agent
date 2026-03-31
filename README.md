# Universe Guide Agent 🌌

A specialized AI exploration assistant built using the Google Agent Development Kit (ADK). This agent serves as an "Interstellar Exploration Bureau" guide, helping users explore celestial bodies, mission data, and general astronomical knowledge.

## 🚀 Overview

The Universe Guide Agent uses a multi-agent orchestration pattern to provide comprehensive answers about the solar system. It leverages both internal state management and external knowledge bases (Wikipedia) to deliver detailed mission briefings.

### 🤖 Agent Architecture

- **Mission Control Greeter**: The entry point agent that welcomes users and initiates the exploration workflow.
- **Universe Researcher**: An astrophysicist agent that uses the Wikipedia tool to gather scientific data and planetary facts.
- **Mission Briefing Formatter**: A specialized agent that synthesizes research data into a professional and inspiring mission control report.

## 🛠️ Tech Stack

- **Core Framework**: [Google ADK](https://github.com/google/adk) (Agent Development Kit)
- **Language**: Python
- **Tools**: LangChain Wikipedia Query Run
- **Logging**: Google Cloud Logging
- **Configuration**: `python-dotenv`

## ⚙️ Setup & Installation

### Prerequisites

- Python 3.9+
- A Google Cloud project with appropriate access (for logging and potentially model access)
- `pip` installed

### Environment Configuration

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd universe-guide-agent
   ```

2. **Set up a virtual environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**:
   Create a `.env` file in the root directory (refer to [.env.example](.env.example)):
   ```bash
   MODEL=gemini-1.5-pro  # or your preferred model
   ```

## 📖 Usage

Run the agent script:

```bash
python agent.py
```

Upon execution, the agent will greet you and ask for a destination (a planet, moon, or mission). It will then perform research and provide a formatted mission briefing.

## 🛡️ License

[MIT License](LICENSE) (or specify your license)
