# Savage Auth — Interactive Fan Message Board

**A full-stack fan community application built with authentication, persistent data, and interactive voting.**

Savage Auth is a Node.js application that combines account registration and login with a database-backed message board.

Built around a 21 Savage fan-site concept, the application allows registered users to access a personalized profile, contribute messages, and interact with community submissions through upvotes and downvotes.

The project demonstrates how authentication, server-side rendering, database operations, and browser-side interactions work together in a full-stack application.

## Features

- **Account Registration:** Create an account using an email address and password.
- **User Authentication:** Log in through Passport's local authentication strategy.
- **Password Hashing:** Store password hashes rather than plaintext passwords.
- **Authenticated Profiles:** Require login to access the profile page.
- **Message Creation:** Submit messages to a shared, database-backed message board.
- **Community Voting:** Upvote or downvote messages with dynamically updated scores.
- **Message Deletion:** Remove messages through the application's message board interface.
- **Persistent Data:** Store user accounts, messages, and vote counts in MongoDB.
- **Server-Side Rendering:** Generate dynamic pages using EJS templates.

## Tech Stack

| Technology | Purpose |
|------------|---------|
| JavaScript | Application and browser-side functionality |
| Node.js | Server runtime |
| Express.js | HTTP routes and middleware |
| MongoDB | Persistent data storage |
| Mongoose | User data modeling |
| Passport.js | Local authentication and user sessions |
| bcrypt-nodejs | Password hashing and verification |
| EJS | Server-rendered views |
| HTML and CSS | Interface structure and styling |
| Fetch API | Asynchronous voting and deletion requests |

## How It Works

### Authentication

Users can register or sign in using an email address and password.

Passport's local authentication strategy validates credentials, while session middleware maintains the user's authenticated state.

The profile page is restricted to authenticated users and displays their account information alongside the community message board.

### Message Board

Messages are stored in a MongoDB collection, with each record containing the message author's name, message content, and voting totals.

The application supports creating messages and modifying existing records through Express routes.

### Interactive Voting

Browser-side JavaScript listens for upvote and downvote actions and sends asynchronous requests to the server.

The server updates the corresponding vote count in MongoDB, and the browser refreshes the displayed results.

The visible score reflects the difference between upvotes and downvotes.

### Database Integration

MongoDB stores user records and message-board content. Mongoose manages the user model, while the MongoDB driver handles message collection operations.

## Run Locally

### Prerequisites

- Node.js and npm
- A MongoDB database
- Environment variables for the database connection and session secret

Clone the repository:

```bash
git clone https://github.com/BuilderPlayground/savage-auth.git
cd savage-auth
```

Install dependencies:

```bash
npm install
```

Create a `.env` file in the project root with the required configuration:

```dotenv
MONGODB_URI=your_mongodb_connection_string
SESSION_SECRET=your_session_secret
```

Start the server:

```bash
node server.js
```

Open:

http://localhost:8080

The application requires a working MongoDB connection to initialize its routes.

## Project Structure

```text
savage-auth/
├── app/
│   ├── models/
│   │   └── user.js
│   └── routes.js
├── config/
│   ├── database.js
│   └── passport.js
├── public/
│   ├── img/
│   ├── main.js
│   └── style.css
├── views/
│   ├── index.ejs
│   ├── login.ejs
│   ├── signup.ejs
│   ├── profile.ejs
│   └── connect-local.ejs
├── server.js
├── package.json
├── package-lock.json
└── README.md
```

## Potential Enhancements

- **Message Ownership:** Allow users to manage their own submissions.
- **Discussion Features:** Add replies and richer community interactions.
- **User Profiles:** Introduce display names and customizable account details.
- **Moderation:** Support content reporting and community management tools.
- **Improved Interface:** Refine the visual presentation and mobile experience.

## Credits & Acknowledgments

Built from [Leon Noel's Savage Auth boilerplate](https://github.com/leonnoel/savage-auth), which is based on the Scotch.io authentication tutorial.

The original starter provides the authentication foundation. This implementation extends the application with message-board functionality and interactive voting.

The project retains its original open-source license.
