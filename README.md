# Email Intent Processor

An automated system for processing emails: reading via IMAP, extracting content, analyzing intent using LLM (via Groq API), validating attachments/documents, routing based on intent, and sending auto-responses via SMTP. Includes a Streamlit dashboard for monitoring and history.

## Features
- Connects to IMAP/SMTP servers (e.g., Gmail) to fetch and respond to emails.
- Extracts email body, attachments (PDF, DOCX, TXT), and metadata.
- Uses LLM for intent analysis (e.g., "claim", "expense", "invoice").
- Validates required attachments based on predefined rules.
- Tracks email threads and persists data in JSON.
- Routes emails to handlers (e.g., claims, expenses).
- Auto-responds for missing requirements or success notifications.
- Streamlit UI for connection management, email processing, and history viewing.
- Deployment support for Windows/IIS via batch scripts.

## Tech Stack
- Python 3.x
- Libraries: imaplib, smtplib, PyPDF2, python-docx, html2text, langchain, requests, streamlit, pandas
- LLM: Groq API (for intent and document analysis)
- Deployment: Streamlit, Batch scripts for IIS

## Folder Structure
email-intent-processor/
├── src/                  # Core Python modules for email processing  
├── app/                  # Streamlit application  
├── config/               # Configuration files (TOML, web.config)  
├── data/                 # Persistent data (e.g., thread_data.json)  
├── notebooks/            # Jupyter notebooks for testing  
├── deployment/           # Scripts for launching/deploying the app  
├── requirements.txt      # Python dependencies  
├── README.md             # This file  
├── .gitignore            # Git ignore rules  
└── LICENSE               # License file  
text## Setup    
1. Clone the repo:  
git clone https://github.com/yourusername/email-intent-processor.git  
cd email-intent-processor  

2. Install dependencies:  
pip install -r requirements.txt
text  
3. Set up environment variables (in a `.env` file or system env):  
- `IMAP_SERVER`: e.g., "imap.gmail.com"
- `USERNAME`: Your email (e.g., "your.email@gmail.com")
- `PASSWORD`: App password (for Gmail, enable 2FA and generate app password)
- `GROQ_API_KEY`: Your Groq API key for LLM
- `SMTP_SERVER`: e.g., "smtp.gmail.com"
- `SMTP_PORT`: e.g., 587

4. (Optional) For Gmail: Enable IMAP/SMTP in settings and use app passwords.

## Running the Project
### CLI Mode (Process Emails)
Run the main script to process unread emails:
python src/main.py
text- It connects to IMAP, processes "UNSEEN" emails, analyzes intent, validates docs, routes, and responds if needed.

### Streamlit Dashboard
Run the UI:
streamlit run app/app.py
text- Features: Connect/disconnect to server, process emails, view history/metrics, filter results.

### Deployment (Windows/IIS)
- Use `deployment/start_app.bat` to launch via batch (configured for Miniconda env).
- Configure IIS with `config/web.config` for reverse proxy to Streamlit.

## Usage
1. In CLI: Processes emails automatically.
2. In Streamlit:
   - Enter credentials and connect.
   - Click "Process Emails" to handle unread ones.
   - View metrics (total/success/failed) and history table.
   - Filter by status/intent and export to CSV.

## Testing
- Use `notebooks/test.ipynb` for experiments (e.g., IMAP connection tests).
- Sample data: `data/thread_data.json` for thread tracking.

## Contributing
Fork the repo, create a branch, and submit a PR. Issues welcome!

## License
MIT License (see LICENSE file).

## Acknowledgments
- Built with Groq LLM for intent analysis.
- Inspired by email automation needs in claims/expenses handling.
