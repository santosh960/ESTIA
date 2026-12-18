# Estia - Smart Productivity System

A comprehensive full-stack productivity application built with HTML5, CSS3, JavaScript, Python Flask, and MySQL. Estia helps users manage their time, tasks, notes, and focus sessions with an intuitive and modern interface.

## Features

### 🎯 Core Modules

1. **⏱️ Pomodoro Timer**
   - Customizable focus and break durations
   - Session tracking and statistics
   - Audio notifications
   - Real-time progress display

2. **📝 Notes**
   - Create, read, update, and delete notes
   - Organize notes by categories
   - Full-text search functionality
   - Timestamps for all notes

3. **✅ Tasks**
   - Create tasks with titles and descriptions
   - Priority levels (Low, Medium, High)
   - Deadline management
   - Status tracking (Active, Completed, Pending)
   - Filter by status

4. **🎵 Focus Music**
   - Multiple ambient sound tracks
   - Built-in audio player with controls
   - Volume adjustment
   - Rain, forest, and white noise options

5. **📊 Dashboard**
   - Total focus time statistics
   - Completed tasks counter
   - Active tasks overview
   - Quick action buttons
   - Real-time productivity metrics

6. **👤 Profile & Settings**
   - User account information
   - Theme preferences
   - Notification settings
   - Customizable Pomodoro duration

7. **🤖 AI Assistant** (Coming Soon)
   - Automatic note summarization
   - Convert notes into actionable tasks
   - Productivity recommendations

## Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Backend**: Python 3 + Flask
- **Database**: MySQL 8.0+
- **Development**: VS Code
- **Authentication**: Werkzeug password hashing

## Project Structure

```
estia/
├── app.py                    # Main Flask application
├── config.py                 # Configuration settings
├── requirements.txt          # Python dependencies
│
├── database/
│   └── estia.sql            # Database schema and initial data
│
├── templates/               # Jinja2 HTML templates
│   ├── index.html           # Landing page
│   ├── login.html           # Login page
│   ├── register.html        # Registration page
│   ├── dashboard.html       # Main dashboard
│   ├── pomodoro.html        # Pomodoro timer
│   ├── notes.html           # Notes management
│   ├── tasks.html           # Tasks management
│   ├── music.html           # Focus music player
│   └── profile.html         # User profile & settings
│
└── static/
    ├── css/
    │   └── style.css        # Main stylesheet
    ├── js/
    │   ├── main.js          # Utility functions & initialization
    │   ├── pomodoro.js      # Pomodoro timer logic
    │   ├── notes.js         # Notes management logic
    │   ├── tasks.js         # Tasks management logic
    │   └── dashboard.js     # Dashboard logic
    ├── images/              # Image assets
    └── music/
        ├── rain.mp3         # Rain ambient sound
        ├── forest.mp3       # Forest ambient sound
        └── white-noise.mp3  # White noise sound
```

## Database Schema

### Users Table
```sql
- id (PRIMARY KEY)
- name (VARCHAR 100)
- email (VARCHAR 120, UNIQUE)
- password (VARCHAR 255)
- created_at (TIMESTAMP)
```

### Tasks Table
```sql
- id (PRIMARY KEY)
- user_id (FOREIGN KEY)
- title (VARCHAR 200)
- description (TEXT)
- priority (ENUM: low, medium, high)
- deadline (DATETIME)
- status (ENUM: active, completed, pending)
- created_at (TIMESTAMP)
```

### Notes Table
```sql
- id (PRIMARY KEY)
- user_id (FOREIGN KEY)
- title (VARCHAR 200)
- content (LONGTEXT)
- category (VARCHAR 50)
- created_at (TIMESTAMP)
```

### Pomodoro Sessions Table
```sql
- id (PRIMARY KEY)
- user_id (FOREIGN KEY)
- duration (INT, in minutes)
- session_type (ENUM: focus, break)
- completed_at (TIMESTAMP)
```

### Music Table
```sql
- id (PRIMARY KEY)
- name (VARCHAR 100)
- file_path (VARCHAR 255)
- category (VARCHAR 50)
```

## Installation & Setup

### Prerequisites
- Python 3.8+
- MySQL 8.0+
- pip (Python package manager)
- VS Code (optional)

### Step 1: Clone/Create the Project
```bash
cd /Users/rushi/Desktop/project
```

### Step 2: Create Virtual Environment
```bash
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Configure Database

1. Open MySQL
```bash
mysql -u root -p
```

2. Run the database schema
```bash
source database/estia.sql
```

3. Update `config.py` with your MySQL credentials:
```python
MYSQL_HOST = 'localhost'
MYSQL_USER = 'your_username'
MYSQL_PASSWORD = 'your_password'
MYSQL_DB = 'estia'
MYSQL_PORT = 3306
```

### Step 5: Run the Application
```bash
python app.py
```

The application will be available at `http://localhost:5000`

## API Endpoints

### Authentication
- `GET /` - Home page
- `POST /register` - User registration
- `POST /login` - User login
- `GET /logout` - User logout

### Dashboard
- `GET /dashboard` - Dashboard page
- `GET /api/dashboard-stats` - Dashboard statistics

### Pomodoro
- `GET /pomodoro` - Pomodoro page
- `POST /api/pomodoro/save` - Save session

### Notes
- `GET /notes` - Notes page
- `GET /api/notes` - Get all notes
- `POST /api/notes` - Create note
- `GET /api/notes/<id>` - Get note details
- `PUT /api/notes/<id>` - Update note
- `DELETE /api/notes/<id>` - Delete note

### Tasks
- `GET /tasks` - Tasks page
- `GET /api/tasks` - Get all tasks
- `POST /api/tasks` - Create task
- `GET /api/tasks/<id>` - Get task details
- `PUT /api/tasks/<id>` - Update task
- `DELETE /api/tasks/<id>` - Delete task

### Music
- `GET /music` - Music page
- `GET /api/music` - Get all music tracks

### Profile
- `GET /profile` - User profile page

## Development Roadmap

### Phase 1 ✅ Basic Setup
- [x] Flask project structure
- [x] MySQL database connection
- [x] Database schema
- [x] Common HTML/CSS layout

### Phase 2 👤 User System
- [ ] User registration system
- [ ] Login/logout functionality
- [ ] Session management
- [ ] Password reset (optional)

### Phase 3 ⚙️ Core Features
- [ ] Pomodoro timer functionality
- [ ] Notes CRUD operations
- [ ] Tasks CRUD operations
- [ ] Task deadlines and status tracking
- [ ] Focus music player

### Phase 4 📊 Dashboard
- [ ] Calculate total focus time
- [ ] Calculate completed tasks
- [ ] Display productivity statistics
- [ ] Add charts/graphs with Chart.js

### Phase 5 🤖 AI Integration
- [ ] AI note summarization
- [ ] Automatic task generation from notes
- [ ] Productivity recommendations
- [ ] Predictive analytics

## Usage Guide

### Getting Started
1. Register a new account on the landing page
2. Log in with your credentials
3. Explore the dashboard to see your productivity stats
4. Start your first Pomodoro session or create a task

### Using the Pomodoro Timer
1. Navigate to the Pomodoro section
2. Set your focus duration (default 25 minutes)
3. Click "Start" to begin the timer
4. Use "Pause" to temporarily stop and "Reset" to restart
5. The system will notify you when the session ends

### Managing Notes
1. Go to the Notes section
2. Enter a title, category, and content
3. Click "Save Note" to store
4. Use the search bar to find notes
5. Edit or delete notes as needed

### Managing Tasks
1. Navigate to Tasks section
2. Create tasks with title, description, priority, and deadline
3. Filter tasks by status (All, Active, Completed)
4. Mark tasks as completed when done
5. Delete tasks you no longer need

### Using Focus Music
1. Go to the Music section
2. Select an ambient track
3. Use the player controls to play, pause, or stop
4. Adjust volume with the slider
5. Multiple tracks can be found in the library

## Configuration

### Environment Variables
Create a `.env` file in the root directory:
```
MYSQL_HOST=localhost
MYSQL_USER=your_username
MYSQL_PASSWORD=your_password
MYSQL_DB=estia
SECRET_KEY=your-secret-key
FLASK_ENV=development
```

### Settings
User preferences can be customized in the Profile section:
- Theme (Light/Dark/Auto)
- Notification settings
- Pomodoro duration

## Troubleshooting

### Database Connection Issues
- Ensure MySQL is running
- Verify credentials in `config.py`
- Check that the database is created

### Port Already in Use
```bash
# Change port in app.py
if __name__ == '__main__':
    app.run(debug=True, port=5001)
```

### Module Import Errors
```bash
# Reinstall dependencies
pip install -r requirements.txt
```

## Contributing

This project is open for improvements. Areas for contribution:
- UI/UX enhancements
- Additional ambient sounds
- Export functionality
- Mobile optimization
- Testing suite

## License

This project is released under the MIT License.

## Support

For issues or questions, please:
1. Check existing documentation
2. Review the troubleshooting section
3. Contact the development team

## Future Enhancements

- [ ] Mobile app (React Native)
- [ ] Team collaboration features
- [ ] Advanced analytics and reporting
- [ ] Integration with calendar apps
- [ ] API for third-party integrations
- [ ] Browser extension for quick notes
- [ ] Dark mode theme
- [ ] Multiple language support
- [ ] Two-factor authentication
- [ ] Data export (PDF, CSV)

## Credits

Built with ❤️ for productive people everywhere.

---

**Version**: 1.0.0  
**Last Updated**: 2024  
**Status**: Active Development
# ESTIA
