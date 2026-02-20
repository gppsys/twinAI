python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

cp .env.example .env
# edit .env with your values

uvicorn app:app --host 127.0.0.1 --port 8000