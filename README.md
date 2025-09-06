# YouTube-Manager-with-SQLite-Database
A Python-based terminal application for managing your favorite YouTube videos using SQLite database for efficient data storage and retrieval. This application demonstrates database integration with Python while providing a practical solution for organizing YouTube content.

## Features

- 📋 List all saved YouTube videos with IDs, names, and durations
- ➕ Add new videos to your SQLite database
- ✏️ Update existing video details using video ID
- ❌ Delete videos from the database
- 💾 Efficient data storage using SQLite database


## Installation & Usage

### 1. Clone the repository:

```bash
  git clone https://github.com/your-username/youtube-manager-db.git
```
### 2. Navigate to the project directory:


```bash
  cd youtube-manager-db
```

### 3. Run the application:

```bash
 python youtube_manager_db.py
```


## Usage

The application presents a simple menu-driven interface:
- Choose option 1 to view all saved videos with their database IDs
- Select option 2 to add a new video (you'll be prompted for name and duration)
- Pick option 3 to update an existing video's details using its ID
-  option 4 to remove a video from the database using its ID
- Select option 5 to exit the application


## Database Schema
The application uses a simple SQLite database with a single table:

```
CREATE TABLE IF NOT EXISTS videos (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    time TEXT NOT NULL
)
```
## Code Explanation

### 1. Database Connection:

```bash
conn = sqlite3.connect('youtube_videos.db')
cursor = conn.cursor()
```
Establishes a connection to the SQLite database and creates a cursor object for executing SQL commands.


### 2. Table Creation:

```bash
cursor.execute('''
    CREATE TABLE IF NOT EXISTS videos (
        id INTEGER PRIMARY KEY,
        name TEXT NOT NULL,
        time TEXT NOT NULL
    )
''')
```

Creates the videos table if it doesn't already exist, with columns for ID (primary key), name, and duration.

### 3. CRUD Operations:

- ```list_video()```: Retrieves and displays all videos from the database
- ```add_video(new_name, new_time)```: Inserts a new video record
- ```update_video(video_id, name, time)```: Modifies an existing video's details
- ```delete_video(video_id)```:  Removes a video from the database

### 4. Main Application Loop:
Presents a continuous menu until the user chooses to exit, with proper database connection closure on exit.


## Screenshots

![Logo](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/th5xamgrr6se0x5ro4g6.png)

![Logo](https://dev-to-uploads.s3.amazonaws.com/uploads/articles/th5xamgrr6se0x5ro4g6.png)



## File Structure

```
youtube-manager-db/
├── youtube_manager_db.py   # Main application file
├── youtube_videos.db       # SQLite database (created automatically)
├── README.md               # Project documentation
└── screenshots/            # Application screenshots
    ├── app-interface.png
    └── database-schema.png

```


## Learning Outcomes
This project demonstrates:

- SQLite database integration with Python
- SQL command execution using parameterized queries
- CRUD operations with a relational database
- Proper database connection management
- Primary key usage for data manipulation

Perfect for developers learning database integration with Python and SQL operations!
