# 🎯 Facemark — Face Recognition Attendance System

> A desktop attendance system that uses your webcam and face recognition to log attendance automatically — no cards, no PINs, just your face.

---

## 📸 Demo

### Main Screen
![Main Screen](Assets/main_screen.png)

### Login Success
![Login Success](Assets/login_success.png)

### Login Failure
![Login Failure](Assets/login_failure.png)

### Register User
![Register Success](Assets/register_success.png)

---

## ✨ Features

- **Live Webcam Feed** — Real-time mirrored camera preview inside the app
- **Face Recognition Login** — Matches your face against registered users instantly
- **User Registration** — Capture and save a new face with a username in seconds
- **Auto Attendance Logging** — Every successful login is timestamped and saved to `attendance_log.csv`
- **Dark UI** — Clean, modern dark-themed interface built with Tkinter

---

## 🖥️ Tech Stack

| Layer | Technology |
|---|---|
| GUI | Python `tkinter` |
| Camera | `OpenCV (cv2)` |
| Face Recognition | `face_recognition` (dlib) |
| Image Processing | `Pillow (PIL)` |
| Logging | CSV via Python `csv` / file I/O |

---

## 📁 Project Structure

```
Facemark/
├── main.py                  # Main app — UI, webcam, login, register logic
├── util.py                  # Reusable UI widgets (buttons, labels, entries)
├── requirements.txt         # Python dependencies
├── README.md                # Project documentation
├── Assets/                  # Demo screenshots
│   ├── main_screen.png
│   ├── login_success.png
│   ├── login_failure.png
│   └── register_success.png
├── attendance_log.csv       # Auto-generated attendance log (git-ignored)
└── db/                      # Registered face images — one .jpg per user (git-ignored)
    └── username.jpg
```

---

## ⚙️ How It Works

### Registration
1. App opens with live webcam feed
2. Click **Register User** → a snapshot of the current frame is taken
3. Enter a username and click **Accept**
4. The image is saved as `db/username.jpg`
5. That filename becomes the user's identity for all future logins

### Login
1. Stand in front of the webcam
2. Click **Login**
3. The current frame is saved as a temp file
4. `face_recognition` CLI compares it against every image in `db/`
5. Match found → Welcome message + attendance logged to CSV
6. No match → Failure message, try again

### Attendance Log
Every successful login appends a line to `attendance_log.csv`:
```
om, 2026-06-03 16:46:51
om, 2026-06-04 10:34:30
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- A working webcam
- CMake (required by dlib)
- Visual Studio Build Tools (Windows only)

### Installation

**1. Clone the repository**
```bash
git clone https://github.com/OMNIMBARTE/Facemark.git
cd Facemark
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

> ⚠️ `face_recognition` requires `dlib` which requires CMake. If installation fails:
> ```bash
> pip install cmake
> pip install dlib
> pip install face_recognition
> ```

**3. Run the app**
```bash
python main.py
```

---

## 📋 Usage

### Register a New Face
1. Launch the app
2. Position your face clearly in the webcam frame
3. Click **Register User**
4. Type your name in the username field
5. Click **Accept** — your face is now registered

### Mark Attendance
1. Stand in front of the webcam
2. Click **Login**
3. If recognized, attendance is logged automatically

### View Attendance Log
Open `attendance_log.csv` — it contains every login with username and timestamp.

---

## ⚠️ Known Limitations

- Username becomes the image filename — **avoid special characters** like `@`, `#`, `!` in usernames
- Poor lighting or blurry captures during registration will cause login failures
- One image per user — registration only captures a single frame (no multiple angle support)
- No duplicate check — registering the same username twice overwrites the old image

---

## 🛠️ Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| `No faces found` on login | Face not clearly visible | Improve lighting, face camera directly |
| Always shows "Please try again" | Bad registration photo | Delete `db/username.jpg` and re-register |
| `face_recognition` not found | CLI not in PATH | Reinstall: `pip install face_recognition` |
| Black webcam feed | Camera index wrong | Change `cv2.VideoCapture(0)` to `cv2.VideoCapture(1)` |
| `dlib` install fails | Missing build tools | Install CMake + Visual Studio Build Tools |

---

## 🔮 Possible Improvements

- [ ] Multiple registration images per user for better accuracy
- [ ] Prevent duplicate attendance entries within a time window
- [ ] Export attendance log to Excel
- [ ] Admin panel to view/delete registered users
- [ ] Confidence score threshold for stricter matching

---

## 📄 License

MIT License — free to use and modify.

---

> Built with Python, OpenCV, and the `face_recognition` library by Adam Geitgey.