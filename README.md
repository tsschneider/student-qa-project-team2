# PBS-Wisconsin-Team-Two

A full-stack web app built with React and FastAPI that allows users to upload audio files, view waveform visualizations, and check logs for detected errors or warnings.  

---

## Repository Link  
[GitHub Repository](https://github.com/manasdiy/PBS-Wisconsin-Team-Two)  

---

## Set-Up Steps  

### 1. Clone the repository  
```bash
git clone https://github.com/manasdiy/PBS-Wisconsin-Team-Two
cd PBS-Wisconsin-Team-Two
```
### 2. Install Dependencies

#### Backend

```bash
cd backend
pip install fastapi uvicorn python-multipart
```

#### Frontend

```bash
cd frontend
npm install
```

### 3. Run the Project

#### Start the Backend

```bash
cd backend
uvicorn main:app --reload
```
#### Start the Frontend

```bash
cd frontend
npm run dev
```

## Overview of How the Code Works

### Backend

The backend uses **FastAPI** to handle uploading and temporary storage of audio files.

- Files uploaded through the frontend are sent to the `/upload/` endpoint.
- Uploaded files are stored temporarily in the `uploads/` folder.
- The backend provides a `/files/` route to list available uploads.
- CORS middleware allows the React frontend (running on port `5173`) to communicate with FastAPI (port `8000`).

**Endpoints:**
| Endpoint | Method | Description |
|-----------|---------|-------------|
| `/` | GET | Confirms FastAPI server is running |
| `/upload/` | POST | Uploads an audio file |
| `/files/` | GET | Returns list of uploaded files |

---

### Frontend

The frontend provides a simple, intuitive user interface for uploading and viewing audio analysis.

- **HomePage.jsx** – Landing page where users drag & drop or browse files for upload (supports `.mp3`, `.wav`, `.ogg`, `.aac`).  
- **EditPage.jsx** – Displays the uploaded audio waveform using `AudioFileEditor.jsx`, and a Log section with analysis messages from `AudioReport.jsx`.  
- **FileUpload.jsx** – Sends the uploaded file to the FastAPI backend using the Fetch API.  
- **HomeButton.jsx** – A fixed home icon button that returns the user to the upload screen.  
- **AudioFileEditor.jsx** – Renders waveform visualization, handles playback, and user interaction with audio.  
- **AudioReport.jsx** – Displays log details about the detected issues in the uploaded audio (e.g., silence, clipping, or noise).

The interface is clean and minimal, using purple-accented UI elements to match PBS Wisconsin’s style guide.

---

### System Architecture

| Layer | Function |
|--------|-----------|
| **Web Client** | Built in React (Vite). Allows users to upload audio, view waveform, and download logs. |
| **Controller Layer** | FastAPI routes that handle HTTP requests from the frontend. |
| **Audio Processing Layer** | Extracts waveform data, performs issue detection, and generates analysis logs. |
| **Issue Detection Layer** | Applies thresholds for silence, clipping, and noise detection to generate detailed log output. |
| **Database Layer** | (Future expansion) Could store uploaded file metadata or persistent logs using AWS S3 or a database. |

---

### Frontend–Backend Flow

1. The user uploads an audio file on HomePage.  
2. The frontend sends a `POST` request to FastAPI’s `/upload/` endpoint.  
3. FastAPI saves the file temporarily in `/uploads/` and returns a success message.  
4. The user is redirected to EditPage, where:  
   - The waveform is visualized using `AudioFileEditor.jsx`.  
   - The log panel (from `AudioReport.jsx`) shows detected issues or a “No warnings detected” message.  
5. Users can play the file and download the analysis log for reference.

## What works

### Core functionalities
- File upload
  - users can select one or multiple audio files in the UI and submit it directly
  - the frontend sends the upload request to the backend API, then shows success/failure states
  - upload requests include all required fields for the backend to validate and also store the record
- Visualization
  - after the file is uploaded, users can open the form to view the waveform visualization of the audio file, along with timestamps of key audio flagging, like points of silence, background noise, clipping, and loudness
- FastAPI backend is running
  - root endpoint (`GET /`) responds with a simple JSON message confirming the server is live:  
    `{"message": "FastAPI is running and ready to accept uploads!"}`
- CORS configuration for local frontend
  - CORS is configured to allow requests from `http://localhost:5173`, so a local React/Vite frontend can call this API without browser CORS errors.
- File upload endpoint
  - `POST /upload/` accepts a single file (`UploadFile`) via multipart form data.
  - uploaded files are saved to a local `uploads/` directory (created automatically if it does not exist).
  - the endpoint returns a clear JSON response with a success message and the saved filename. 
- Save edited files to Desktop
  - `POST /save-edited/` accepts an edited file and saves it to `~/Desktop/EditedFiles/` (directory is created if needed).
  - uses `shutil.copyfileobj` to stream the uploaded file to disk.
  - returns a JSON message indicating the exact path the file was saved to

## What doesn't work
- Audio analysis
  - analysis on audio clipping and background noise continues to have bugs and isn't always accurate  

## Next steps
- Advancing audio analysis and issue detection
- Integrating cloud storage system within the website








