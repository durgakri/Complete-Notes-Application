
# Complete Notes Application

A full-stack note-taking application built with the MERN stack (MongoDB, Express.js, React, Node.js). This app allows users to create, read, update, and delete notes seamlessly.

## Features

- Create, edit, and delete notes
- View all notes in a card-based layout
- Responsive design with Tailwind CSS and DaisyUI
- Real-time notifications with React Hot Toast
- RESTful API backend
- Rate limiting UI for better user experience

## Tech Stack

### Frontend
- React 19
- Vite
- React Router for navigation
- Axios for API calls
- Tailwind CSS for styling
- DaisyUI for UI components
- Lucide React for icons
- React Hot Toast for notifications

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- CORS for cross-origin requests
- Environment variables with dotenv

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd mern-thinkboard
   ```

2. Install dependencies for both frontend and backend:
   ```bash
   npm run build
   ```
   This command installs dependencies for both backend and frontend, and builds the frontend.

3. Set up environment variables:
   Create a `.env` file in the `backend` directory with:
   ```
   MONGO_URI=your_mongodb_connection_string
   PORT=5000
   ```

4. Start the application:
   ```bash
   npm start
   ```
   This starts the backend server. The frontend is built and served statically.

For development:
- Backend: `cd backend && npm run dev`
- Frontend: `cd frontend && npm run dev`

## Usage

- Access the app at `http://localhost:5000` (or your configured port)
- Create new notes using the "Create" page
- View all notes on the home page
- Click on a note card to view details
- Edit or delete notes as needed

## API Endpoints

- `GET /api/notes` - Get all notes
- `GET /api/notes/:id` - Get a specific note
- `POST /api/notes` - Create a new note
- `PUT /api/notes/:id` - Update a note
- `DELETE /api/notes/:id` - Delete a note

## Project Structure

```
mern-thinkboard/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   └── routes/
│   └── package.json
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── lib/
│   │   └── pages/
│   └── package.json
├── package.json
└── README.md
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the ISC License.
