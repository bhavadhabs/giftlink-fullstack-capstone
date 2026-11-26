# GiftLink — Full Stack Capstone

GiftLink is a web application for discovering household items that people are offering to give away. It is based on the IBM Full Stack JavaScript Capstone and brings together a React frontend, a Node.js and Express backend, MongoDB, and a separate sentiment analysis service.

The project is organized into three application areas: `giftlink-frontend`, `giftlink-backend`, and `sentiment`. The repository also includes GitHub Actions workflow configuration and Kubernetes manifests for the backend and MongoDB.

## Features in the Current Code

### Browse Gifts

The home page requests the available gifts from the backend and displays them as cards. Each card shows the gift’s name, image, and a short description, with a link to its details page.

### Search Gifts

The search page loads gifts and provides filters for name, category, condition, and age. The backend search route currently applies the name and category filters.

### View Gift Details

The gift details page loads an individual gift by its ID. It displays fields such as the name, image, category, condition, date added, age, and description.

### Register and Log In

The backend includes registration and login routes. Registration stores a hashed password and returns a JSON Web Token (JWT). Login checks the password against its stored hash and returns a token. The frontend stores the token and basic user details in the browser’s session storage.

### Sentiment Analysis Service

The `sentiment` folder contains a separate Express service. Its `POST /sentiment` endpoint accepts a sentence as a query parameter and returns a sentiment score and a `positive`, `neutral`, or `negative` result using the `natural` package.

## Technology Stack

**Frontend**

- React
- React Router
- Bootstrap and React Bootstrap
- Fetch API for requests to the backend

**Backend**

- Node.js
- Express
- MongoDB Node.js driver
- JSON Web Tokens for login tokens
- `bcryptjs` for password hashing
- `dotenv` for environment variables
- CORS middleware

**Sentiment service**

- Node.js
- Express
- `natural` for sentiment analysis

**Development and deployment configuration**

- GitHub Actions workflow for backend linting and frontend lint/build steps
- Dockerfile for the backend
- Kubernetes manifests for the backend and MongoDB

## Repository Structure

```text
fullstack-capstone-template/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── workflows/
├── giftlink-backend/
│   ├── models/
│   │   └── db.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── giftRoutes.js
│   │   └── searchRoutes.js
│   ├── app.js
│   ├── Dockerfile
│   └── package.json
├── giftlink-frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── App.js
│   │   └── config.js
│   └── package.json
├── sentiment/
│   ├── index.js
│   └── package.json
├── deployment.yml
├── deploymongo.yml
├── package.json
└── LICENSE
```

## Run Locally

### Prerequisites

- Node.js and npm
- MongoDB, either a local instance or an accessible MongoDB connection string

### 1. Configure the backend

Open a terminal in `giftlink-backend` and install its dependencies:

```bash
cd giftlink-backend
npm install
```

Create a `.env` file in that folder. Use `.env.sample` as a reference:

```env
MONGO_URI=your_mongodb_connection_string
PORT=3060
JWT_SECRET=replace_with_a_private_secret
```

The backend connects to the `giftlink` database. Start it with:

```bash
npm start
```

The API runs on port `3060` by default.

### 2. Configure and start the frontend

In another terminal:

```bash
cd giftlink-frontend
npm install
```

Create a `.env` file in `giftlink-frontend` and set the local backend URL:

```env
REACT_APP_BACKEND_URL=http://localhost:3060
```

Start the frontend:

```bash
npm start
```

The frontend development server will print its local address in the terminal.

### 3. Start the sentiment service

In another terminal:

```bash
cd sentiment
npm install
node index.js
```

The service uses port `3000` by default. For example, a request can be made to:

```text
POST http://localhost:3000/sentiment?sentence=This%20is%20great
```

The service returns a JSON response containing a sentiment score and label.

## API Routes

The backend mounts these route groups:

| Route | Purpose |
|---|---|
| `/api/gifts` | Retrieve gifts, retrieve a gift by ID, add a gift, or delete a gift |
| `/api/search` | Search gifts by name and category |
| `/api/auth/register` | Register a user |
| `/api/auth/login` | Log in a user |
| `/healthz` | Check whether the backend is responding |

The sentiment service has a separate `POST /sentiment` endpoint.

## GitHub Issues and Project Tracking

The repository’s GitHub Issues page is being used to track project work. The screenshot shows open issues for:

- Finishing user stories
- MongoDB setup
- Running the application
- Landing page
- Login system
- Gift details
- Search feature
- Comments feature
- Docker setup
- Deployment
- Researching authentication in React and Express

These issues are project tracking items. An open issue does not by itself mean that its feature is complete. Check the current issue status and implementation before treating an item as finished.

## Notes

- The frontend configuration has a hosted backend URL as its fallback. Set `REACT_APP_BACKEND_URL=http://localhost:3060` in the frontend `.env` file when running against a local backend.
- The GitHub Actions workflow includes linting and a frontend build step. It is not, by itself, proof that the application has been deployed.
- The Kubernetes files define backend and MongoDB resources. Review the environment values and image settings in those manifests before using them in a real deployment.
- The frontend has a profile component in the source tree, but the current `App.js` route list does not define a profile page route.

## License

See the [`LICENSE`](LICENSE) file for license information.

## Project Origin

This repository was generated from the [IBM Developer Skills Network Full Stack Capstone template](https://github.com/ibm-developer-skills-network/tqqej-fullstack-capstone-template).
