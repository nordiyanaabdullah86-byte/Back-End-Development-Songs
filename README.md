# Back-End-Development-Songs

A Flask-based RESTful microservice backed by MongoDB for managing song records, built as part of the Back-End Development Capstone project. It provides health monitoring, record counts, and full CRUD endpoints, and is designed for container deployment on OpenShift.

## Features

* **Health & Status Monitoring:** Verify service availability and retrieve total song counts.
* **MongoDB Persistence:** Stores and queries song records using PyMongo.
* **CRUD REST API:** List all songs, fetch a single song by ID, create new songs, update existing entries, and delete songs.
* **Cloud-Ready:** Configured for deployment on Red Hat OpenShift alongside a MongoDB instance.

## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Returns the service health status (`{"status": "OK"}`). |
| `GET` | `/count` | Returns the total number of songs in MongoDB. |
| `GET` | `/song` | Retrieves a list of all songs. |
| `GET` | `/song/<int:id>` | Retrieves a specific song by its ID. |
| `POST` | `/song` | Creates a new song record. |
| `PUT` | `/song/<int:id>` | Updates an existing song record by ID. |
| `DELETE` | `/song/<int:id>` | Deletes a song record by ID. |

## Project Structure

```text
Back-End-Development-Songs/
├── backend/
│   ├── __init__.py
│   ├── routes.py          # API route definitions and MongoDB queries
│   └── data/              # Initial seed data for songs
├── app.py                 # Application entry point
├── requirements.txt       # Python dependencies (Flask, PyMongo, etc.)
└── README.md
