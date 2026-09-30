# Garbage Identifier

A web application that identifies waste in uploaded images and videos using an Ultralytics YOLO model. A React interface displays detected categories, item counts, and annotated media, while a Flask backend runs inference and saves detection summaries to SQLite.

## Features

- Upload and preview images or videos.
- Detect waste categories defined by the supplied trained model.
- View images with bounding boxes, class labels, and confidence scores.
- Play processed videos with annotations and per-frame counts.
- Store a detection count and timestamp for each completed analysis.
- Send WhatsApp alerts through Twilio based on the cumulative stored count.

For images, the reported count is the number of detected boxes. For videos, it is the **highest number of detections in any single frame**. The application does not track unique objects across frames. Image category lists can contain duplicates; video category lists contain distinct labels.

## Technology

| Component | Tools |
| --- | --- |
| Frontend | React 19, Vite 7, React Router, Tailwind CSS 4, Lucide icons |
| Backend | Python, Flask, Flask-CORS |
| Detection and media processing | Ultralytics YOLO, OpenCV |
| Storage | SQLite and local media files |
| Alerts | Twilio WhatsApp API |

## Project structure

```text
.
├── backend/
│   ├── app.py              # API, inference, database initialization, and alerts
│   ├── db.py               # Separate database helper functions
│   ├── requirements.txt    # Currently empty; install dependencies as shown below
│   ├── best.pt             # Trained model; supplied separately and ignored by Git
│   ├── database.db         # Detection summaries
│   ├── uploads/            # Original uploaded files; created automatically
│   └── static/results/     # Annotated images and videos
└── garbage-sep/
    ├── src/
    │   ├── App.jsx         # Routes: / and /home
    │   ├── Front.jsx       # Landing page
    │   └── Home.jsx        # Upload, analysis, and results interface
    ├── package.json
    └── vite.config.js
```

The running backend defines its database helpers directly in `app.py`; it does not import `db.py`.

## Local setup

You need Python with `pip` and virtual environment support, Node.js compatible with Vite 7 (`20.19+` on Node 20, or `22.12+`), and npm. Video output also requires an OpenCV installation that can encode H.264 through the `avc1` codec.

### 1. Supply the model

Place the project's trained YOLO weights at `backend/best.pt`. Model files (`*.pt`) are ignored by Git, so a fresh clone requires this file separately. The repository does not include training instructions or a model download link. Supported waste categories depend on these weights.

### 2. Install backend dependencies

From the repository root on macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install flask flask-cors ultralytics opencv-python twilio
```

On Windows PowerShell, create and activate the environment with:

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install flask flask-cors ultralytics opencv-python twilio
```

`backend/requirements.txt` is currently empty, so installing from that file alone does not install the required packages. Python dependencies are not pinned to specific versions.

### 3. Configure alerts

The Twilio settings are currently constants in `backend/app.py`: `ACCOUNT_SID`, `AUTH_TOKEN`, `FROM_WHATSAPP`, and `TO_WHATSAPP`. The application does not currently load them from environment variables or a `.env` file. Use a configured Twilio WhatsApp sender and an authorized recipient to enable delivery.

**The source currently contains hardcoded credentials. Replace them before use and rotate them if they are active; avoid committing replacement secrets.**

`THRESHOLD` defaults to `3`. Alerts use the sum of all stored detection counts, including previous runs. With the current condition (`total >= THRESHOLD and total % THRESHOLD < 10`) and default threshold, every completed analysis after the cumulative total reaches three attempts an alert. There is no cooldown or one-time threshold notification. To run detection without sending alerts, remove or disable the two `check_threshold()` calls before analyzing media. Alert failures are logged by the backend.

### 4. Start the backend

In the terminal with the virtual environment activated:

```bash
cd backend
python app.py
```

The API runs at `http://127.0.0.1:5000`. Start it from the `backend` directory because model, database, upload, and result paths are relative to the working directory. The application creates its folders and database table when it starts; an existing database retains its history.

### 5. Start the frontend

Open another terminal at the repository root:

```bash
cd garbage-sep
npm ci
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`. Select **Get Started**, upload an image or video, then select **Analyze Garbage**. The results panel displays the count, categories, and processed media. Video processing runs through every frame, so larger videos take longer.

## API

Both endpoints accept `multipart/form-data`. Returned media URLs point to the local backend.

| Method | Endpoint | File field | Response fields |
| --- | --- | --- | --- |
| POST | `/detect` | `image` | `garbage_count`, `classes`, `result_image_url` |
| POST | `/detect_video` | `video` | `total_detections`, `frames_processed`, `classes`, `output_video_url` |

Example requests while the backend is running (these save records and may trigger configured alerts):

```bash
curl -X POST http://127.0.0.1:5000/detect \
  -F "image=@/path/to/waste.jpg"

curl -X POST http://127.0.0.1:5000/detect_video \
  -F "video=@/path/to/waste.mp4"
```

Missing file fields return HTTP `400`. Unreadable images return `400`; videos that cannot be opened return `500`.

Each completed analysis adds a row to the `detections` table with `id`, `type` (`image` or `video`), `count`, and `timestamp`. Original and annotated media remain on disk; automatic cleanup and a history API are not implemented.

## Frontend commands

Run these from `garbage-sep/`:

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build the frontend into `dist/` |
| `npm run preview` | Preview the built frontend locally |
| `npm run lint` | Run ESLint |

The Flask backend must run separately for detection, including when previewing a frontend build.

## Troubleshooting and current limitations

- **Model fails to load:** Check that `backend/best.pt` exists and start the server from `backend/`.
- **Requests cannot reach the backend:** Confirm Flask is listening on port `5000`. API URLs in `garbage-sep/src/Home.jsx` and generated result URLs in `backend/app.py` are hardcoded to `http://127.0.0.1:5000`; update both when changing the host or port.
- **Processed video is empty or will not play:** Check backend logs for `avc1` encoder errors. The current video writer requires H.264 encoding support and does not preserve the source audio.
- **No visible error in the page:** The frontend currently logs request errors to the browser console rather than showing an error message.
- **Upload size:** The interface says “Max 10MB,” but neither the frontend nor backend enforces that limit.
- **Feature scope:** Disposal instructions, recycling guidance, environmental impact information, and the accuracy figures advertised on the landing page are not backed by implemented result features or evaluation data in this repository.
- **Deployment:** The current app uses Flask debug mode, unrestricted CORS, and local URLs. Configure these for the intended environment before deployment.
