# Recipe Sharing Blog

## Description
A recipe-sharing blog where users can create, share, and like recipes, with real-time notifications for newly added recipes.

## Features
- User registration and login with JWT authentication.
- Create, view recipes.
- Like recipes.
- Recipes sorted by number of likes.
- Real-time notifications when new recipes are added using Socket.IO.
- View recipe details.

## Technologies Used

**Frontend**
- React
- Vite
- JavaScript
- TanStack React Query
- Socket.IO Client

**Backend**
- Node.js
- Express.js
- MongoDB
- Mongoose
- Socket.IO
- JSON Web Tokens (JWT)

## Project Structure

- `backend-server/` – Express backend, API routes, database models, and Socket.IO configuration.
- `vite-project/` – React frontend and user interface.

## Installation and Setup

### 1. Clone the repository

```bash
git clone <repository-url>
cd <project-folder>
```

### 2. Install backend dependencies

```bash
cd backend-server
npm install
```

### 3. Configure environment variables

Create a `.env` file in the backend directory and configure the required variables, such as:
- MongoDB connection URL
- JWT secret
- Backend port

### 4. Start the backend

```bash
npm start
```

### 5. Install frontend dependencies

Open another terminal:

```bash
cd vite-project
npm install
```

### 6. Start the frontend

```bash
npm run dev
```

Open the local URL provided by Vite in your browser.

## Real-time Notifications

Socket.IO is used to provide real-time notifications. When a user creates a new recipe, the backend broadcasts a `new-recipe` event to connected clients. The frontend listens for this event and displays a notification without requiring a page refresh.

## Screenshots

- Home page / Recipe list
- <img width="1257" height="932" alt="image" src="https://github.com/user-attachments/assets/e4ffc529-25bc-4327-b99c-925a16a5fde0" />

- Login and registration
<img width="401" height="286" alt="image" src="https://github.com/user-attachments/assets/ff009b3b-bfca-419f-82a0-d695951551db" />
<img width="439" height="312" alt="image" src="https://github.com/user-attachments/assets/d1047b1c-ca60-451d-a0bb-c707f21530dc" />

- Create recipe page
- <img width="971" height="321" alt="image" src="https://github.com/user-attachments/assets/6245c813-5fad-44f6-ac9e-de90fc14e1bd" />

- Recipe details
- <img width="1209" height="817" alt="image" src="https://github.com/user-attachments/assets/f4cb8811-5dfa-4902-8623-17a023a0c80c" />

- New recipe notification popup
<img width="1514" height="785" alt="image" src="https://github.com/user-attachments/assets/8b8481eb-aaf0-4b36-8570-abbefcd88d1e" />

## Author

Reshma George
