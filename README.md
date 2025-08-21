text
# File Parser CRUD API with Progress Tracking

A backend application for uploading, storing, parsing, and retrieving files (CSV, Excel, PDF), with real-time progress tracking for large uploads.

## Features

- File Upload API supporting large files, with progress tracking
- Asynchronous parsing for CSV, Excel (.xlsx/.xls), and PDF
- CRUD operations (upload, list, fetch parsed content, delete)
- In-memory progress tracking for uploads and parsing
- All progress/status stored in MongoDB

---

## Tech Stack

- **Node.js** + **Express.js** (backend)
- **MongoDB** + **Mongoose** (database)
- **Multer** (file uploads)
- **csv-parser**, **xlsx**, **pdf-parse** (file parsing libraries)

---

## Setup Instructions

### 1. Clone and Install

git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd YOUR_REPO
npm install

text

### 2. Configure Environment

Create a `.env` file in root:

PORT=3000
MONGODB_URI=mongodb://localhost:27017/fileparser
NODE_ENV=development

text

### 3. Start MongoDB

Ensure MongoDB is running locally:
mongod

text
Or via Docker (if preferred):
docker run -d -p 27017:27017 --name mongodb mongo:latest

text

### 4. Run API Server

npm run dev

Or for production:
npm start

text

App will start by default at `http://localhost:3000`.

---

## API Documentation

### Base URL

http://localhost:3000/api

text

### Endpoints

#### 1. Upload a file

`POST /files`

- **Body:** `form-data`, field name must be `file`.
- **Accepts:** CSV, Excel (.xlsx/.xls), PDF.
- **Max size:** 100MB

**Example (cURL):**
curl -X POST http://localhost:3000/api/files
-F "file=@/path/to/example.csv"

text

**Sample Response:**
{
"fileId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
"filename": "example.csv",
"status": "uploading",
"message": "File uploaded successfully. Processing started."
}

text

---

#### 2. Check Upload/Processing Progress

`GET /files/{file_id}/progress`

**Example:**
curl http://localhost:3000/api/files/a1b2c3d4-e5f6-7890-abcd-ef1234567890/progress

text

**Sample Response (processing):**
{
"status": "processing",
"progress": 45
}

text
**Sample Response (completed):**
{
"status": "completed",
"progress": 100
}

text
**Sample Response (failed):**
{
"status": "failed",
"progress": 30,
"error": "File parsing failed: Invalid CSV format"
}

text

---

#### 3. Get Parsed File Content

`GET /files/{file_id}`

**Example:**
curl http://localhost:3000/api/files/a1b2c3d4-e5f6-7890-abcd-ef1234567890

text

**Sample Response (CSV):**
{
"fileId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
"filename": "example.csv",
"status": "ready",
"parsedContent": {
"filename": "example.csv",
"fileType": ".csv",
"parsedAt": "2025-08-21T06:50:00.000Z",
"content": {
"type": "csv",
"rowCount": 150,
"columns": ["name", "email", "age"],
"data": [
{"name": "John", "email": "john@email.com", "age": "25"},
{"name": "Jane", "email": "jane@email.com", "age": "30"}
],
"preview": [
{"name": "John", "email": "john@email.com", "age": "25"}
]
}
}
}

text

---

#### 4. List All Files

`GET /files`

**Example:**
curl http://localhost:3000/api/files

text

**Sample Response:**
{
"files": [
{
"id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
"filename": "example.csv",
"status": "ready",
"created_at": "2025-08-21T06:45:00.000Z"
},
{
"id": "b2c3d4e5-f6g7-8901-bcde-f23456789012",
"filename": "data.xlsx",
"status": "processing",
"created_at": "2025-08-21T06:48:00.000Z"
}
]
}

text

---

#### 5. Delete File

`DELETE /files/{file_id}`

**Example:**
curl -X DELETE http://localhost:3000/api/files/a1b2c3d4-e5f6-7890-abcd-ef1234567890

text

**Sample Response:**
{
"message": "File deleted successfully"
}

text

---

#### 6. Health Check

`GET /health`

**Example:**
curl http://localhost:3000/health

text

**Sample Response:**
{
"status": "OK",
"timestamp": "2025-08-21T06:50:00.000Z"
}

text

---

## Sample Postman Collection

To import for quick testing:  
Save the following JSON as `File-Parser-API.postman_collection.json` and import in Postman.

{
"info": {
"name": "File Parser API",
"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
},
"variable": [
{"key": "baseUrl", "value": "http://localhost:3000/api"},
{"key": "fileId", "value": ""}
],
"item": [
{
"name": "Upload File",
"request": {
"method": "POST",
"body": {
"mode": "formdata",
"formdata": [
{"key": "file", "type": "file", "src": []}
]
},
"url": {"raw": "{{baseUrl}}/files", "host": ["{{baseUrl}}"], "path": ["files"]}
}
},
{
"name": "Check Progress",
"request": {
"method": "GET",
"url": {"raw": "{{baseUrl}}/files/{{fileId}}/progress", "host": ["{{baseUrl}}"], "path": ["files", "{{fileId}}", "progress"]}
}
},
{
"name": "Get File Content",
"request": {
"method": "GET",
"url": {"raw": "{{baseUrl}}/files/{{fileId}}", "host": ["{{baseUrl}}"], "path": ["files", "{{fileId}}"]}
}
},
{
"name": "List Files",
"request": {
"method": "GET",
"url": {"raw": "{{baseUrl}}/files", "host": ["{{baseUrl}}"], "path": ["files"]}
}
},
{
"name": "Delete File",
"request": {
"method": "DELETE",
"url": {"raw": "{{baseUrl}}/files/{{fileId}}", "host": ["{{baseUrl}}"], "path": ["files", "{{fileId}}"]}
}
},
{
"name": "Health Check",
"request": {
"method": "GET",
"url": {"raw": "http://localhost:3000/health", "host": ["localhost"], "port": "3000", "path": ["health"]}
}
}
]
}

text

---

## Troubleshooting

**Common issues:**
- For "Field name missing" in upload, ensure form-data key is `file` and type is **File**
- MongoDB must be running on the configured URL
- Supported formats: `.csv`, `.xlsx`, `.xls`, `.pdf` (100MB max)

---

## License

MIT

---

**Built with Node.js, Express, MongoDB**