# PBS-Wisconsin-Team-Two
UW-Madison CS620 Capstone Project

# File Upload & Audio Log Viewer  

A full-stack web app built with **React (Vite)** and **FastAPI** that allows users to upload audio files, view waveform visualizations, and check logs for detected errors or warnings.  

---

## Repository Link  
[GitHub Repository](https://github.com/manasdiy/PBS-Wisconsin-Team-Two)  
*(Replace with your actual repository link.)*

---

## Set-Up Steps  

### 1. Clone the repository  
```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```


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








