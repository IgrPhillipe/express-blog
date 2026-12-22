# Express Blog

Server-rendered blog with categories, user accounts and an admin area.

## Features

- Posts by date and category
- Registration and login
- Admin area for posts and categories

## Stack

- **Frontend:** Handlebars, Bootstrap 5
- **Backend:** Node.js, Express, Passport.js
- **Database:** MongoDB, Mongoose

## Setup

Requires Node.js, npm and MongoDB running locally.

```bash
git clone git@github.com:IgrPhillipe/express-blog.git
cd express-blog
npm install
cp .env.example .env # set PORT and SECRET
node app.js
```

App: `http://localhost:<PORT>`. Variables: [.env.example](.env.example).

## Status

Unmaintained. Built in 2020.
