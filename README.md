# PBS-Wisconsin-Team-Two
UW-Madison CS620 Capstone Project

## What works

### Core functionalities
- File upload
  - users can select one or multiple audio files in the UI and submit it directly
  - the frontend sends the upload request to the backend API, then shows success/failure states
  - upload requests include all required fields for the backend to validate and also store the record
- Visualization
  - after the file is uploaded, users can open the form to view the waveform visualization of the audio file, along with timestamps of key audio flagging, like points of silence, background noise, clipping, and loudness
- FastAPI backend is running
  - Root endpoint (`GET /`) responds with a simple JSON message confirming the server is live:  
    `{"message": "FastAPI is running and ready to accept uploads!"}`
- CORS configuration for local frontend**
  - CORS is configured to allow requests from `http://localhost:5173`, so a local React/Vite frontend can call this API without browser CORS errors.
- File upload endpoint**
  - `POST /upload/` accepts a single file (`UploadFile`) via multipart form data.
  - Uploaded files are saved to a local `uploads/` directory (created automatically if it does not exist).
  - The endpoint returns a clear JSON response with a success message and the saved filename. 
- Save edited files to Desktop**
  - `POST /save-edited/` accepts an edited file and saves it to `~/Desktop/EditedFiles/` (directory is created if needed).
  - Uses `shutil.copyfileobj` to stream the uploaded file to disk.
  - Returns a JSON message indicating the exact path the file was saved to

## What doesn't work
- Audio analysis
  - analysis on audio clipping and background noise continues to have bugs and isn't always accurate  

## Next steps
- advancing audio analysis and issue detection
- integrating cloud storage system within the website








