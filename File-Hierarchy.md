# File Hierarchy

This document outlines the file hierarchy and contents of each directory in the project.

## Root Directory
- `client/`: Contains the Next.js frontend application.
- `backend/`: Houses the Node.js/Express backend application.
- `.gitignore`: Specifies files and directories to be ignored by Git.
- `README.md`: Project overview and documentation.

## Client Directory (Frontend)
### `src/`
- `app/`: For the App Router.
- `components/`: React components used in the application.
- `styles/`: CSS/SCSS files for styling the application.

### `public/`
- Static assets like images.

### Configuration Files
- `package.json`: Frontend dependencies and scripts.
- `next.config.js`: Next.js configuration.
- `.env`: Environment variables specific to the frontend.

### `node_modules/`
- Frontend dependencies installed via npm.

## Backend Directory
### `models/`
- Mongoose models defining the schema for the MongoDB database.

### `routes/`
- Express.js routes defining the API endpoints.

### `controllers/`
- Business logic for handling API requests.

### `utils/`
- Utility functions and middleware for the backend.

### `node_modules/`
- Backend dependencies installed via npm.

### Configuration Files
- `package.json`: Backend dependencies and scripts.
- `.env`: Environment variables specific to the backend.
