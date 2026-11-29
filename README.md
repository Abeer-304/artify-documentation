<div align="center">

# ✿ ARTIFY

**Where care meets creativity.**

*A web-based information system for child art therapy documentation.*

![Status](https://img.shields.io/badge/status-in%20development-8661A0?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.13+-5A796E?style=flat-square)
![Flask](https://img.shields.io/badge/Flask-3.1-5A796E?style=flat-square)
![Database](https://img.shields.io/badge/SQLite-local-DF9B87?style=flat-square)

</div>

---

## About the project

**ARTIFY** is an academic information systems project designed to help art therapists organize patient records and document therapy sessions. The long-term vision is to connect each session with the child's artwork and provide a clearer view of their progress over time.

The application is being developed **incrementally**, with working database-backed features added alongside systems analysis and documentation.

> **Development note:** This is an educational prototype. It does not yet include user authentication, role-based access, audit logging, or production-grade privacy safeguards. **Use fictional patient information only.**

## At a glance

| Area | What works today | Status |
|:--|:--|:--|
| Patient records | Register, list, update, and delete patients without sessions | **Implemented** |
| Therapy sessions | Create sessions, record observations, list a patient's sessions, and delete an individual session | **Implemented** |
| Data integrity | Patient–session foreign key; patient deletion blocked while sessions exist | **Implemented** |
| Interface | Responsive patient and session screens with a shared visual design | **Implemented** |
| Artwork | Upload drawings and link them to sessions | Planned |
| Therapist accounts | Authentication and therapist ownership | Planned |
| Progress tracking | Trends, timelines, and reports | Planned |
| AI assistance | Optional, therapist-reviewed analytical assistance | Deferred |

### Current workflow

```text
Home → Patient directory → Add or edit patient
                         ↓
                   View patient sessions
                         ↓
               Add session and observations
                         ↓
                Review session history
```

Deletion uses dedicated confirmation pages. To protect recorded history, a patient with therapy sessions **cannot be deleted** until those sessions are removed individually.

## Screenshots

These screenshots were captured from an **earlier version of the interface** and document the existing workflows. Updated screenshots of the refreshed design will be added after review.

| Patient directory | Add patient |
|:--:|:--:|
| ![ARTIFY patient directory](screenshots/patient_list.jpg) | ![ARTIFY add patient form](screenshots/add_patient.jpg) |

| Create a therapy session | Session history |
|:--:|:--:|
| ![ARTIFY session creation form](screenshots/add_session.jpg) | ![ARTIFY patient's session history](screenshots/session_history.jpg) |

## System analysis and design

### Proposed full-system ERD

This diagram describes the **planned overall architecture**. Only the `patients` and `sessions` tables have been implemented in SQLite so far.

![ARTIFY proposed full system entity relationship diagram](diagrams/ARTIFY_Complete_System_ERD.png)

### Sequence diagram — creating a therapy session

The sequence diagram illustrates the request flow through the browser, Flask route, database functions, and SQLite.

![ARTIFY session creation sequence diagram](diagrams/ARTIFY_Sequence.png)

### Current database relationships

- One **patient** may have zero or many **sessions**.
- Every **session** belongs to exactly one patient (`sessions.patient_id` → `patients.id`).
- Removing a patient with existing sessions is restricted to protect related records.

## Technology stack

| Layer | Technology |
|:--|:--|
| Frontend | HTML, Bootstrap 5, custom CSS |
| Backend | Python, Flask |
| Database | SQLite |
| Version control | Git and GitHub |

**Architecture:** browser → Flask routes (`app.py`) → database access functions (`database.py`) → SQLite (`artify.db`). The user interface is rendered with HTML templates from `templates/`.

## Run locally

The following instructions assume **Windows PowerShell** and Python are installed.

1. Open the repository folder in VS Code.
2. Create and activate a virtual environment, if you don't already have one:

   ```powershell
   py -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

3. Install the dependencies:

   ```powershell
   pip install -r requirements.txt
   ```

4. Start the Flask application:

   ```powershell
   python app.py
   ```

5. Open **http://127.0.0.1:5000** in a web browser (not in PowerShell).

The SQLite tables are created automatically on first run. If an existing `artify.db` is present, the application reuses it and **does not erase your records**.

If PowerShell blocks activation, you can instead launch the environment's Python directly:

```powershell
.\.venv\Scripts\python.exe app.py
```

### Useful routes

| Page | URL |
|:--|:--|
| Overview | `/` |
| Patient directory | `/patients` |
| New patient | `/patients/add` |
| Patient's sessions | `/patients/<patient_id>/sessions` |
| New session | `/patients/<patient_id>/sessions/add` |

## Project structure

```text
artify/
├── app.py                   Flask routes and form handling
├── database.py              SQLite tables and queries
├── requirements.txt         Python dependencies
├── templates/               Shared HTML pages and forms
├── static/css/style.css     ARTIFY interface styling
├── diagrams/                ERD and sequence diagram
├── screenshots/             UI screenshots (JPG)
├── tests/                   Automated workflow tests
└── README.md                Project overview
```

The local `artify.db`, `.venv/`, and other machine-specific files are excluded from version control using `.gitignore`.

## Testing

Run the automated workflow checks from the project folder:

```powershell
python -m unittest discover -s tests -v
```

The tests use a **temporary SQLite database**, not your local `artify.db`. They cover patient and session workflows, deletion restrictions, form validation, and CSRF protection. Manual browser testing is still recommended after changes.

## Development roadmap

- [x] Patient registration, listing, and editing
- [x] Patient–session relationship in SQLite
- [x] Session creation and history
- [x] Confirmation-based patient/session deletion
- [x] Shared responsive UI
- [ ] Session editing and richer patient profiles
- [ ] Artwork uploads and artwork–session links
- [ ] Therapist authentication and access control
- [ ] Progress visualization and report generation
- [ ] Review and expand requirements, ERD, and workflow diagrams
- [ ] Optional AI-assisted analysis (subject to therapist review)

---

<div align="center">
  
## System Screenshots

### Homepage
![ARTIFY Homepage](screenshots/home.png)

### Patient Management
![Patient List](screenshots/patients.png)

### Add Patient
![Add Patient](screenshots/add_patient.png)

### Edit Patient
![Edit Patient](screenshots/edit_patient.png)

### Add Therapy Session
![Add Session](screenshots/add_session.png)

### Session History
![Session History](screenshots/session_history.png)

### Delete Confirmation
![Delete Confirmation](screenshots/delete_confirmation.png)

---

## System Design Diagrams

### Complete System ERD — Proposed Design
![ARTIFY ERD](diagrams/ARTIFY_Complete_System_ERD.png)

### Sequence Diagram — Adding a Therapy Session
![ARTIFY Sequence Diagram](diagrams/ARTIFY_Sequence.png)

</div>
# artify-documentation
