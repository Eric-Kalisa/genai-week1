# GenAI Week 1

A simple Python project that prints "Hello, world!".

## Setup

1. Create a virtual environment:
   ```bash
   python3 -m venv .venv
   ```

2. Activate the virtual environment:
   ```bash
   source .venv/bin/activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Running

Run the hello script:
```bash
python hello.py
```

## Testing

Run the test suite using pytest:
```bash
pytest
```

To run tests with verbose output:
```bash
pytest -v
```

## Backend API

The project includes a FastAPI backend server.

### Setup

Install backend dependencies:
```bash
pip install -r backend/requirements.txt
```

### Running

Start the FastAPI server:
```bash
uvicorn app.main:app --reload --port 8000 --app-dir backend/app
```

The API will be available at `http://localhost:8000`

### Endpoints

- `GET /v1/health` - Health check endpoint returning `{"status":"ok"}`
- `POST /v1/echo` - Echo endpoint that accepts `{"text": str, "count": int}` and returns the text repeated count times
