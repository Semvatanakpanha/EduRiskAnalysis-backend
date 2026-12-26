# EduRisk Analytics Backend API

## Description

This FastAPI backend provides student records, dashboard summaries, risk checks and SQLite storage for Labs 08–10.

## Tools

- Python
- FastAPI
- Uvicorn
- Swagger UI
- SQLAlchemy and SQLite

## How to Run

From the project folder in PowerShell, use the project's virtual environment. If the `.venv` folder is missing, first run `py -m venv .venv`.

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn main:app --reload --port 8001
```

This command uses port 8001 so another app can keep using port 8000. Press Ctrl+C to stop the server.

## Local API URL

```text
http://127.0.0.1:8001
```

## Swagger Documentation

```text
http://127.0.0.1:8001/docs
```

## Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | API home information |
| GET | `/students` | Get all students |
| GET | `/summary` | Get dashboard summary |
| GET | `/students/{student_id}` | Get one student by ID |
| GET | `/courses/{course_name}` | Get students by course |
| GET | `/filter-students` | Filter students using query parameters |

## Example Query URLs

```text
/filter-students?course=Python
/filter-students?risk_level=High%20Risk
/filter-students?course=Web%20App&risk_level=High%20Risk
```

## Lab 09 — Pydantic schemas and validation

In Lab 09, this backend was extended with a validated POST endpoint.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/risk-check` | Validate risk-check input and return a risk result |

## Request Body Example

```json
{
  "student_name": "Sok Dara",
  "course": "Web App",
  "score": 85,
  "attendance": 90,
  "study_hours": 12,
  "notes": "Optional note"
}
```

## Validation Rules

| Field | Type | Rule |
|---|---|---|
| `student_name` | string | required, not empty |
| `course` | string | required, not empty |
| `score` | integer | 0 to 100 |
| `attendance` | integer | 0 to 100 |
| `study_hours` | integer | 0 or greater |
| `notes` | string or null | optional |

## Risk Rules

```text
High Risk:
score < 60 OR attendance < 70

Medium Risk:
score < 75 OR attendance < 80

Low Risk:
otherwise
```

## Lab 10 — Database integration

SQLAlchemy creates the students table in `edurisk.db` and adds five sample students when the table is empty. The earlier `/students` and `/summary` routes still use the original sample list.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/db/students` | List saved students |
| GET | `/db/students/{student_id}` | Find a saved student by ID |
| POST | `/db/students` | Save a new student |

In [Swagger UI](http://127.0.0.1:8001/docs), try `POST /db/students` with this request body.

```json
{
  "student_id": "S006",
  "student_name": "Srey Neang",
  "course": "Web App",
  "score": 78,
  "attendance": 82,
  "study_hours": 9,
  "risk_level": "Low Risk"
}
```

All seven fields are required. Text fields must be nonempty and each student ID must be unique. Score and attendance must be integers from 0 to 100. Study hours must be a nonnegative integer.

Restart the server and open [the saved student](http://127.0.0.1:8001/db/students/S006) to verify persistence.
