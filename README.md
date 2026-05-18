# 🎬 AI Video Editor

Analyze videos using **Google Gemini AI** to detect stutters, false starts, long pauses, and loading screens — then get (or automatically run) **FFmpeg commands** to cut them out.

---

## 🧠 How It Works

1. You provide a video file
2. Gemini AI "watches" the video in the cloud and detects problem segments
3. Gemini returns an **FFmpeg command** that removes those segments
4. You run the command to produce a clean edited copy — the original is never modified

---

## 📦 Project Structure

| File | Purpose |
|------|---------|
| `ai_video_editor_simple.py` | **Standalone script** — places a video in `input_videos/`, runs it through Gemini, and automatically executes the resulting FFmpeg command. Best for quick one-off use. |
| `api.py` | **FastAPI web service** — upload a video via browser/API client, get back the FFmpeg command (as JSON or plain text). You run the command yourself. |
| `streamlit_video_editor.py` | **Streamlit web app** — drag-and-drop interface with analysis options, preview, and in-app execution. Most user-friendly option. |
| `requirements.txt` | Python dependencies list |
| `pyproject.toml` | Modern Python project config (for `pip install .` or tools like `uv`) |
| `.env.example` | Template for your API key file |

---

## 🚀 Prerequisites

- **Python 3.10+** installed
- **FFmpeg** installed on your system
  - Ubuntu/Debian: `sudo apt install ffmpeg`
  - macOS: `brew install ffmpeg`
  - Windows: download from [ffmpeg.org](https://ffmpeg.org/)
- **Google Gemini API key** — get one free at [aistudio.google.com/apikey](https://aistudio.google.com/apikey)

---

## ⚙️ Setup

1. **Clone or download** this project, then open it in a terminal:

   ```bash
   cd video-editor-main
   ```

2. **Create a virtual environment** (recommended):

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate   # Linux/macOS
   # .venv\Scripts\activate    # Windows
   ```

3. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

4. **Set up your API key:**

   ```bash
   cp .env.example .env
   ```

   Then edit `.env` and paste your key:
   ```
   GEMINI_API_KEY=your_actual_key_here
   ```

---

## 🎯 Usage

### Option A — Standalone Script (Quick & Automatic)

```bash
python ai_video_editor_simple.py
```

- Place your `.mp4` files in the `input_videos/` folder
- Edit the `video_files` list in the script to match your filenames
- The script uploads to Gemini, gets an FFmpeg command, **runs it automatically**, and saves the edited video to `output_videos/`
- Logs are saved in the `logs/` folder

### Option B — FastAPI Web Service (Get the Command)

```bash
uvicorn api:app --reload --port 8000
```

- Upload a video to `http://localhost:8000/docs` (Swagger UI)
- Or use `curl`:
  ```bash
  curl -X POST -F "file=@your_video.mp4" http://localhost:8000/analyze-video/
  ```
- Returns a JSON response with the FFmpeg command — you run it yourself

### Option C — Streamlit Web App (Visual Interface)

```bash
streamlit run streamlit_video_editor.py
```

- Opens a friendly web UI in your browser
- Upload a video, choose what to look for (stutters, pauses, loading screens)
- See the AI-generated FFmpeg command, edit it if needed, and run it right in the browser
- Preview the result and download the edited video

---

## 📁 Output Files

| Folder/File | Description |
|-------------|-------------|
| `output_videos/` | Edited videos (from standalone script) |
| `streamlit_output/` | Edited videos (from Streamlit app) |
| `logs/` or `streamlit_logs/` | Command logs and error logs |
| `command_*.txt` | Saved FFmpeg commands |
| `analysis_*.json` | Detailed analysis with timestamps (if returned by Gemini) |

---

## 🧹 Cleanup

Remove generated folders when needed:

```bash
rm -rf input_videos/ output_videos/ logs/ streamlit_input/ streamlit_output/ streamlit_logs/ temp_videos/
```
