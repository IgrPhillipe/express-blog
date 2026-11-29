# Express Blog

Server-rendered blog where visitors read posts and browse them by category. Users register and log in, and administrators create, edit and delete posts and categories.

## Features
- Home page with posts sorted by date, plus a page for each post
- Category list and posts filtered by category
- Registration and login with Passport.js (local strategy) and bcrypt-hashed passwords
- Two access levels chosen at registration: user and administrator
- Admin area to create, edit and delete posts and categories, restricted to administrators
- Flash messages for success and error feedback

## Tech Stack
- **Backend:** Node.js, Express, express-session, Passport.js, bcryptjs, connect-flash, dotenv
- **Frontend:** Handlebars (express-handlebars), Bootstrap 5
- **Database:** MongoDB, Mongoose

## Getting Started

### Prerequisites
- Node.js, npm
- MongoDB running locally: the app connects to `mongodb://localhost/blogapp`

### Installation
```bash
git clone git@github.com:IgrPhillipe/express-blog.git
cd express-blog
npm install
cp .env.example .env
```

Edit `.env`:
- `PORT`: port the server listens on
- `SECRET`: secret used to sign the session

### Running
```bash
node app.js
```
The app runs on `http://localhost:<PORT>`.

## Project Structure
```text
app.js     Express setup, session, MongoDB connection and public routes
config/    Passport local strategy
helpers/   isAdmin middleware
models/    Mongoose models (Post, Category, User)
routes/    admin and user routes
views/     Handlebars templates
public/    Bootstrap CSS and JS
```

## Context
Study project built in December 2020 to learn Node.js. No longer maintained.
