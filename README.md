# SMR E-Commerce

An early full-stack e-commerce prototype, combining a React storefront with an Express and MongoDB API.

## Features

- Product catalog, categories, promotions and individual product details.
- Sign-in/registration, customer profiles, cart and order views.
- Administration screens for managing products, orders, users and promotions.
- API routes for products, users and orders.

## Tech stack

React 18, React Router, Redux, Redux Persist, Firebase client SDK and MDB UI Kit on the frontend; Node.js, Express and Mongoose/MongoDB on the backend.

## Project structure

- `client/`: React storefront and admin screens.
- `server/`: REST routes, database connection and Mongoose models.

## Local development

Use a local/test MongoDB database and a Firebase test project. Install dependencies and run the server:

```bash
cd server
npm ci
npm start
```

Configure a local `server/.env` with your own `DB_URL` and `SERVER_PORT=5000` before starting it. The frontend refers to port 5000. Configure the Firebase client in `client/src/firebase-config.js` for your test project.

In a second terminal:

```bash
cd client
npm ci
npm start
```

This is a historical prototype. Dependencies, configuration and security require review before deployment; no production readiness or payment integration is claimed.
