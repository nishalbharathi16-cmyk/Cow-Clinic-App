# BoviCare - Livestock Health Timeline 🐄

BoviCare is a modern, full-stack web application designed for veterinary clinics and farm owners to track the health records of livestock (specifically cows). It replaces traditional paper medical records with a beautiful, shared digital timeline where both veterinarians and owners can seamlessly log and view vaccinations, clinical visits, weight changes, and symptom reports.

## ✨ Features

- **Role-Based Views:** Toggle between "Veterinarian" and "Farm Owner" views to see tailored UI elements.
- **Chronological Health Timeline:** A clean, color-coded feed of all health events, sorted by date.
- **Livestock Profiles:** View essential stats like breed, age, tag ID, and current weight at a glance.
- **Event Logging:** Submit new clinical visits, vaccinations, weight recordings, and symptoms directly to the database.
- **Premium UI:** Built with a highly aesthetic, medical-yet-earthy design system featuring glassmorphism and smooth micro-animations.

## 🛠️ Tech Stack

**Frontend:**
- **React.js** (via [Vite](https://vitejs.dev/))
- **Vanilla CSS** (Custom CSS variables, Animations, Flexbox/Grid)
- **Lucide React** (Beautiful, consistent iconography)

**Backend:**
- **Node.js & Express.js** (REST API)
- **SQLite** (Lightweight, zero-config relational database)
- **CORS** (Cross-Origin Resource Sharing middleware)

## 📂 Project Structure

```text
cow-clinic-app/
├── server/                 # Backend Node.js Environment
│   ├── clinic.db           # SQLite Database file
│   ├── db.js               # Database connection and schema setup
│   ├── index.js            # Express API server & routes
│   ├── package.json        # Backend dependencies
├── src/                    # Frontend React Environment
│   ├── components/         # Reusable UI components (if refactored)
│   ├── services/
│   │   └── api.js          # API service layer (fetch calls)
│   ├── App.jsx             # Main application component and state
│   ├── App.css             # Component-specific styles
│   ├── index.css           # Global design system & variables
│   └── main.jsx            # React DOM entry point
├── package.json            # Frontend dependencies
└── vite.config.js          # Vite configuration
```

## 🚀 Getting Started

Follow these instructions to get a copy of the project up and running on your local machine.

### Prerequisites
- [Node.js](https://nodejs.org/) installed on your machine.

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/cow-clinic-app.git
cd cow-clinic-app
```

### 2. Setup the Backend Server
The backend requires its own dependencies and runs on port `3001`.

```bash
# Navigate to the server directory
cd server

# Install backend dependencies
npm install

# Start the Express server
node index.js
```
*Note: The SQLite database (`clinic.db`) and seed data are automatically generated the first time you start the server!*

### 3. Setup the Frontend Client
Open a **new terminal window/tab**, navigate to the root directory, and start the React app.

```bash
# From the root directory (cow-clinic-app)
# Install frontend dependencies
npm install

# Start the Vite development server
npm run dev
```

The application will now be running at [http://localhost:5173/](http://localhost:5173/).

## 📡 API Endpoints

The Express server exposes the following REST endpoints:

- `GET /api/profile` - Retrieves the active cow's profile data.
- `GET /api/events` - Retrieves all health events sorted by the most recent date.
- `POST /api/events` - Creates a new health event in the timeline.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](#).

## 📝 License

This project is licensed under the MIT License.
