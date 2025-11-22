# Habit Tracker Web App

A clean, MVVM-architected habit tracking application built with Node.js, Express, and vanilla JavaScript.

## 🏗️ Architecture

### MVVM Pattern (Client-Side)

The frontend follows the **Model-View-ViewModel (MVVM)** pattern:

- **Model** (`public/js/model.js`): Represents Habit data structure and HabitService for API communication
- **ViewModel** (`public/js/viewModel.js`): Manages UI state, business logic, and coordinates between View and Model
- **View** (`public/js/view.js`): Handles DOM manipulation and user interactions

### Backend Architecture

- **Routes** (`routes/habits.js`): Express route handlers for REST API endpoints
- **Repository** (`repository/habitRepository.js`): File I/O operations for persistence
- **Data** (`data/habits.json`): JSON file storage for habits

## 📋 Features

- ✅ View list of habits with streak counts
- ✅ Add new habits
- ✅ Mark habits as completed/incomplete for today
- ✅ Automatic streak calculation
- ✅ Persistent storage using JSON file

## 🚀 Setup

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start the server:**
   ```bash
   npm start
   ```

3. **Open your browser:**
   Navigate to `http://localhost:3000`

## 📡 API Endpoints

### GET `/api/habits`
Returns all habits from the JSON file.

**Response:**
```json
[
  {
    "id": "1",
    "name": "Drink Water",
    "streak": 5,
    "lastCompletedDate": "2025-01-20"
  }
]
```

### POST `/api/habits`
Creates a new habit.

**Request Body:**
```json
{
  "name": "Exercise"
}
```

**Response:**
```json
{
  "id": "1234567890",
  "name": "Exercise",
  "streak": 0,
  "lastCompletedDate": null
}
```

### PATCH `/api/habits/:id/complete`
Toggles completion status for a habit.

**Response:**
```json
{
  "id": "1",
  "name": "Drink Water",
  "streak": 6,
  "lastCompletedDate": "2025-01-21"
}
```

## 🔄 Data Flow

### Loading Habits
1. **View** → User loads page
2. **View** → Calls `viewModel.loadHabits()`
3. **ViewModel** → Calls `habitService.fetchHabits()`
4. **HabitService** → Makes GET request to `/api/habits`
5. **Backend Route** → Calls `habitRepository.getHabits()`
6. **Repository** → Reads `data/habits.json`
7. **Response flows back** → Repository → Route → API → HabitService → ViewModel → View
8. **View** → Renders habit list in DOM

### Adding a Habit
1. **View** → User submits form
2. **View** → Calls `viewModel.addHabit(name)`
3. **ViewModel** → Calls `habitService.addHabit(name)`
4. **HabitService** → Makes POST request to `/api/habits`
5. **Backend Route** → Calls `habitRepository.addHabit(name)`
6. **Repository** → Reads habits, adds new one, writes to `data/habits.json`
7. **Response flows back** → Repository → Route → API → HabitService → ViewModel → View
8. **View** → Updates habit list (new habit appears)

### Marking as Completed
1. **View** → User clicks "Mark Completed" button
2. **View** → Calls `viewModel.toggleHabitCompleted(id)`
3. **ViewModel** → Calls `habitService.toggleComplete(id)`
4. **HabitService** → Makes PATCH request to `/api/habits/:id/complete`
5. **Backend Route** → Calls `habitRepository.toggleHabitComplete(id)`
6. **Repository** → Reads habits, updates habit:
   - If not completed today → increment streak, set `lastCompletedDate` to today
   - If completed today → decrement streak (min 0), clear `lastCompletedDate`
7. **Repository** → Writes updated habits to `data/habits.json`
8. **Response flows back** → Repository → Route → API → HabitService → ViewModel → View
9. **View** → Updates habit item (streak count and button state)

## 📁 Project Structure

```
habit-tracker/
├── server.js                 # Express entry point
├── routes/
│   └── habits.js            # API route handlers
├── repository/
│   └── habitRepository.js   # File persistence layer
├── data/
│   └── habits.json          # JSON data storage
├── public/
│   ├── index.html           # Main HTML page
│   ├── css/
│   │   └── style.css        # Styles
│   └── js/
│       ├── model.js         # MODEL: Habit class & HabitService
│       ├── viewModel.js     # VIEWMODEL: State management
│       └── view.js          # VIEW: DOM manipulation
└── package.json
```

## 🧩 MVVM Layers Explained

### Model (`model.js`)
- **Habit Class**: Represents a single habit with properties (id, name, streak, lastCompletedDate)
- **HabitService Class**: Handles all API communication (fetch, add, toggle)
- No UI dependencies - pure data and API logic

### ViewModel (`viewModel.js`)
- **HabitViewModel Class**: Manages application state
  - `habits`: Array of Habit objects
  - `loading`: Loading state
  - `error`: Error messages
- Methods: `loadHabits()`, `addHabit()`, `toggleHabitCompleted()`
- Uses Observer pattern to notify View of changes
- Coordinates between View (user actions) and Model (API calls)

### View (`view.js`)
- **HabitView Class**: Handles all DOM operations
- Subscribes to ViewModel changes via observer pattern
- Renders habit list, handles form submission, button clicks
- Updates DOM when ViewModel state changes

## 🎯 Key Features Implementation

### Streak Logic
- Streak increments when a habit is marked as completed for the first time in a day
- Streak decrements (minimum 0) when a habit is un-completed
- `lastCompletedDate` tracks the last completion date (YYYY-MM-DD format)
- Backend prevents negative streaks

### Persistence
- All data stored in `data/habits.json`
- File is read/written on every API request
- Repository pattern ensures clean separation of concerns

## 🛠️ Technologies

- **Backend**: Node.js, Express
- **Frontend**: Vanilla JavaScript (ES6+), HTML5, CSS3
- **Storage**: JSON file-based persistence
- **Architecture**: MVVM pattern

## 📝 Notes

- The app uses a simple timestamp-based ID generation for new habits
- Date format: ISO 8601 (YYYY-MM-DD) for `lastCompletedDate`
- The repository automatically creates the data directory if it doesn't exist
- Error handling is implemented at each layer (View, ViewModel, Service, Route, Repository)
