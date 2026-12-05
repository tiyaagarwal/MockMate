# MockMate

MockMate is an AI-powered interview platform with separate `backend` and `frontend` services, designed to help candidates practice interviews and/or help recruiters run AI-assisted interview sessions.

## Features

- AI-driven interview question generation powered by Gemini
- Candidate response evaluation
- REST API for interview session management
- Responsive frontend for conducting/practicing interviews

## Project Structure

```
MockMate/
├── backend/    # FastAPI application (API, business logic, AI integration)
├── frontend/   # React application (user interface)
└── .gitignore
```

## Tech Stack

| Frontend | Backend | AI & Storage |
|---|---|---|
| React.js | FastAPI | Google Vertex AI |
| Ant Design (UI library) | Uvicorn (ASGI server) | Gemini-2.0-flash |
| Axios (API calls) | Python 3.12+ | MongoDB Atlas |
| React Toastify | Pydantic | AWS S3 |

## Getting Started

### Prerequisites

- Git
- Python 3.12+
- Node.js and npm
- A MongoDB Atlas cluster
- A Google Cloud project with Vertex AI enabled (for Gemini-2.0-flash access)
- An AWS S3 bucket (for storing uploaded interview videos)

### Installation

1. Clone the repository
   ```bash
   git clone https://github.com/tiyaagarwal/MockMate.git
   cd MockMate
   ```

2. Set up the backend
   ```bash
   cd backend
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. Set up the frontend
   ```bash
   cd ../frontend
   npm install
   cp .env.example .env
   ```

### Environment Variables

Create a `.env` file in the `backend` directory with the required keys, for example:

```
MONGODB_URI=your_mongodb_atlas_connection_string
SECRET_KEY=your_jwt_signing_secret
GEMINI_API_KEY=your_gemini_api_key
GOOGLE_APPLICATION_CREDENTIALS=path_to_your_service_account_json
GOOGLE_CLOUD_PROJECT=your_gcp_project_id
AWS_ACCESS_KEY_ID=your_aws_access_key_id
AWS_SECRET_ACCESS_KEY=your_aws_secret_access_key
S3_BUCKET_NAME=your_s3_bucket_name
```

`SECRET_KEY` and `GEMINI_API_KEY` are required: the backend raises `RuntimeError("Missing SECRET_KEY")` on startup if `SECRET_KEY` is unset, and question generation calls the Gemini API using `GEMINI_API_KEY` (the model name is hardcoded, not read from an env var). `GOOGLE_CLOUD_PROJECT` is the variable the Vertex AI video-analysis service actually reads (not `GCP_PROJECT_ID`). `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and `S3_BUCKET_NAME` are required for the video-upload endpoint (`s3_service.py`), which otherwise fails with a 500 error.

The frontend needs its own `.env` in the `frontend` directory (see `frontend/.env.example`):

```
REACT_APP_API_URL=http://localhost:8000
```

Every API call in `frontend/src` (`Login.js`, `Register.js`, `Dashboard.js`, `Interview.js`) is built from `process.env.REACT_APP_API_URL`, and Create React App only inlines `REACT_APP_*` variables that exist at build/start time — without this file, requests are sent to a literal `undefined/...` path and every page fails.

### Running the App

1. Start the backend
   ```bash
   cd backend
   uvicorn app.main:app --reload --port 8000
   ```

2. Start the frontend
   ```bash
   cd frontend
   npm start
   ```

3. Open your browser at `http://localhost:3000` (frontend) — the API will be available at `http://localhost:8000`

## Usage

Once both servers are running, open the frontend in your browser, start an interview session, and interact with the AI interviewer in real time. Responses are evaluated and stored via the backend, with session data persisted in MongoDB Atlas.

## Contributing

Contributions are welcome. Please open an issue to discuss what you'd like to change, then submit a pull request.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes
4. Push to the branch and open a pull request

## License

This project is licensed under the MIT License.
