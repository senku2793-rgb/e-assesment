# E-Assessment (demo)

Simple demo web app for an e-assessment system. Students can upload an image of an exam/OMR sheet; the server simulates grading by analysing image brightness and returns a score. Teachers can set the total number of questions and observe student submissions.

## Features
- Flask backend with simple image processing (Pillow)
- Student login (enter name + select `student`) and upload images
- Teacher login (enter name + select `teacher`) and set total questions and view submissions
- Submissions persisted to `data.json`

## Files
- `app.py` — Flask application
- `requirements.txt` — Python dependencies
- `data.json` — answer key and submissions store (created/updated at runtime)
- `uploads/` — folder where uploaded images are stored
- `templates/` — Jinja2 HTML templates
- `static/style.css` — basic styles

## Quick start
1. Create a virtual environment and activate it:
```bash
python -m venv .venv
source .venv/bin/activate
```
2. Install dependencies:
```bash
pip install -r requirements.txt
```
3. Run the app:
```bash
python app.py
```
4. Open your browser at:

```
http://127.0.0.1:5000
```

## Usage notes
- On the login page choose role `student` or `teacher`.
- Students: upload an image (phone photo / scan) of the exam sheet. The app simulates a score and stores the submission.
- Teachers: set the `Total Questions` (answer key) and view all submissions.

## Development notes
- The image scoring is a simple heuristic (darker image -> more marked answers). Replace `simulate_score` in `app.py` with a real OMR algorithm for production.
- The Flask `secret_key` is set to a development value in `app.py`. Change it before deploying.
- For production use, run behind a WSGI server (Gunicorn/uwsgi) and replace `data.json` with a proper database (SQLite/Postgres).

## License
This is a demo project — use and adapt as you like.
# e-assesment
online assesment web
