# Wanderlust — Full-Stack Property Listing & Travel Platform

A full-stack MVC web application for discovering, listing, and reviewing travel stays, built with Node.js, Express, MongoDB, Mongoose, and EJS. Features Passport.js session authentication, owner-only authorization, Cloudinary image uploads, Mapbox geocoding maps, category filters, an 18% GST pricing toggle, and a one-click demo guest login.

**Live Application:** [https://airbnb-gfxe.onrender.com](https://airbnb-gfxe.onrender.com)  
**Repository:** [https://github.com/gsreecharan/wanderlust](https://github.com/gsreecharan/wanderlust)

> **Note on Hosting & Demo Access:** Hosted on Render's free tier (may take ~30–50 seconds to wake after 15 minutes of inactivity). To test creating, editing, or reviewing listings without registering, open `/login` and click **Continue with Demo Account**.

---

## Key Features

- **Authentication & Authorization:** Local signup, login, and session persistence powered by Passport.js and MongoDB-backed `express-session`, paired with custom authorization middleware (`middleware.js`) ensuring only listing/review owners can edit or delete their posts.
- **One-Click Demo Guest Login:** Instant guest sign-in (`@demo_guest`) on the login page to explore full CRUD workflows and reviews without manual signup friction.
- **Full CRUD & Cascade Cleanup:** Create, view, update, and delete property listings and user reviews with Mongoose schema references and `post('findOneAndDelete')` middleware that automatically deletes associated reviews when a listing is removed.
- **Geospatial Mapping:** Integrates the Mapbox Geocoding API to convert user-entered locations into GeoJSON coordinates and render interactive location markers on every listing page.
- **Cloud Image Uploads:** Uses Multer and Cloudinary (`cloudConfig.js`) for server-side file handling, cloud storage, and transformed image previews.
- **Search, Category Filters & GST Toggle:** Supports destination search, working category filters, and a live 18% GST tax display toggle across listing cards.
- **Server-Side Validation & Error Handling:** Validates incoming payloads with Joi (`schema.js`), wraps async controllers (`wrapAsync.js`), and routes errors through centralized Express error handling (`ExpressError.js`) with user-friendly flash notifications.
- **Lightweight Health Endpoint:** Exposes `GET /health` before session middleware for zero-overhead uptime monitoring without creating empty session records.

---

## Tech Stack

- **Backend:** Node.js, Express.js (MVC Architecture)
- **Database:** MongoDB Atlas, Mongoose ODM
- **Frontend:** EJS, EJS-Mate Layouts, Bootstrap 5, Custom CSS, Vanilla JavaScript
- **Authentication & Sessions:** Passport.js (`passport-local`, `passport-local-mongoose`), `express-session`, `connect-mongo`, `connect-flash`
- **Validation & Uploads:** Joi, Multer, Cloudinary API
- **Maps & Geocoding:** Mapbox GL JS, `@mapbox/mapbox-sdk`
- **Deployment:** Render

---

## Project Structure

```text
wanderlust/
├── controllers/           # Route handlers and business logic
│   ├── listings.js
│   ├── reviews.js
│   └── users.js
├── init/                  # Initial database seed data and script
│   ├── data.js
│   └── index.js
├── models/                # Mongoose schemas and models
│   ├── listing.js
│   ├── review.js
│   └── user.js
├── public/                # Static client assets
│   ├── css/
│   │   ├── rating.css
│   │   └── style.css
│   └── js/
│       ├── map.js         # Mapbox client-side map initialization
│       └── script.js      # Form validation and UI scripts
├── routes/                # Express routers
│   ├── listing.js
│   ├── review.js
│   └── user.js
├── utils/                 # Error handling utilities
│   ├── ExpressError.js
│   └── wrapAsync.js
├── views/                 # EJS templates (layouts, includes, listings, users, error)
├── app.js                 # Express app setup, middleware, session config, and DB connection
├── cloudConfig.js         # Cloudinary and Multer storage configuration
├── middleware.js          # Authentication, authorization, and Joi validation middleware
├── schema.js              # Joi validation schemas for listings and reviews
└── package.json
```

---

## Local Development Setup

### Prerequisites
- Node.js (v18 or higher)
- MongoDB Atlas connection string
- Cloudinary account credentials
- Mapbox public access token

### 1. Clone the Repository
```bash
git clone https://github.com/gsreecharan/wanderlust.git
cd wanderlust
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Configure Environment Variables
Create a `.env` file in the root directory and add the following keys:
```env
CLOUD_NAME=your_cloudinary_cloud_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_API_SECRET=your_cloudinary_api_secret
MAP_TOKEN=your_mapbox_access_token
ATLASDB_URL=your_mongodb_atlas_connection_string
SECRET=your_session_secret_key
```

### 4. Seed Sample Listings (Optional)
```bash
node init/index.js
```

### 5. Start the Server
```bash
node app.js
```

Open `http://localhost:8080/listings` in your browser.

---

## Author

**Ganjai Sree Charan**  
- GitHub: [github.com/gsreecharan](https://github.com/gsreecharan)  
- LinkedIn: [linkedin.com/in/gsreecharan](https://linkedin.com/in/gsreecharan)  
- Email: sreecharanganjai@gmail.com