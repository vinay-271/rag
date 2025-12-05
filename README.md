# Gemini RAG System: Contextual Q&A Application

A Retrieval-Augmented Generation (RAG) system built with Streamlit and Google's Gemini AI that enables users to ask questions about their documents and receive answers grounded solely in the provided content.

## 📋 Description

This application demonstrates the core concept of RAG by forcing the Large Language Model (Gemini 2.5 Flash Lite) to answer questions exclusively based on the document you provide. It prevents the AI from using external knowledge and ensures all responses are derived directly from your uploaded files.

### Key Features

- **Multi-format Document Support**: Upload TXT, MD, PDF, or DOCX files
- **Grounded Responses**: AI answers are strictly based on document content
- **Document Preview**: Review extracted text before querying
- **User-friendly Interface**: Clean Streamlit UI for easy interaction
- **Error Handling**: Comprehensive validation and error messages

### Supported File Types

- `.txt` - Plain text files
- `.md` - Markdown files
- `.pdf` - PDF documents (requires pypdf)
- `.docx` - Microsoft Word documents (requires python-docx)

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- Google API Key (for Gemini access)

### Installation Steps

#### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd <repository-folder>
```

#### 2. Create and Activate Virtual Environment

**On Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**On macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

#### 3. Install Required Dependencies

```bash
pip install -r requirements.txt
```

**Note**: Your `requirements.txt` should include:
```
streamlit
google-genai
python-dotenv
pypdf
python-docx
```

#### 4. Obtain Google API Key

1. Go to [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Sign in with your Google account
3. Click on "Get API Key" or "Create API Key"
4. Copy the generated API key

**Alternative Method:**
1. Visit [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing one
3. Enable the "Generative Language API"
4. Go to "Credentials" and create an API key
5. Copy the API key for use

#### 5. Configure Environment Variables

Create a `.env` file in the project root directory:

```bash
touch .env
```

Add your API key to the `.env` file:

```
GOOGLE_API_KEY=your_api_key_here
```

**Important**: Never commit your `.env` file to version control. Add it to `.gitignore`:

```bash
echo ".env" >> .gitignore
```

#### 6. Run the Application

```bash
streamlit run rag.py
```

The application will open in your default browser at `http://localhost:8501`

## 💡 How to Use

1. **Upload Document**: Click "Browse files" and select a supported document (TXT, MD, PDF, or DOCX)
2. **Review Content**: Optionally expand "Review Extracted Document Text" to verify the extracted content
3. **Ask Question**: Enter your question in the text area (e.g., "What is the main topic discussed?")
4. **Get Answer**: Click "Get Grounded Answer" to receive a response based solely on the document

## 🛠️ Troubleshooting

### Common Issues

**PDF files not working:**
```bash
pip install pypdf
```

**DOCX files not working:**
```bash
pip install python-docx
```

**API Key errors:**
- Verify your API key is correctly set in the `.env` file
- Ensure there are no extra spaces or quotes around the key
- Check that the Generative Language API is enabled in your Google Cloud project

**Module not found errors:**
- Ensure your virtual environment is activated
- Reinstall dependencies: `pip install -r requirements.txt`

## 📝 Project Structure

```
.
├── rag.py              # Main application file
├── requirements.txt    # Python dependencies
├── .env               # Environment variables (create this)
├── .gitignore         # Git ignore file
└── README.md          # This file
```

## 🔒 Security Notes

- Keep your `.env` file secure and never share it publicly
- Never commit API keys to version control
- Rotate your API keys periodically for security

## 🎓 Workshop Takeaway

This RAG system demonstrates how to construct powerful prompts that combine external context (your document) with user queries, effectively forcing the LLM to act as a specialized document reader rather than a general knowledge assistant.


## 📧 Contact

Email - ()[vinay.official271b@gmail.com]
