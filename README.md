# Online Bookstore Management API

A RESTful API for managing books in an online bookstore. Built with Node.js, Express, and MongoDB as part of CS 224 (Web Technologies) Assignment 2 — UET Peshawar.

---

## Features

- Full CRUD operations on books
- Search by author and/or genre (case-insensitive)
- Pagination support
- Request logging middleware
- Global error handling
- Environment-based configuration

---

## Project Structure

```
bookstore-api/
├── server.js              # Entry point
├── package.json
├── .env                   # Your local environment variables (do NOT commit)
├── .env.example           # Template for .env
├── .gitignore
├── models/
│   └── Book.js            # Mongoose schema
├── routes/
│   └── books.js           # All /api/books routes
├── middleware/
│   ├── logger.js          # Request logger
│   └── errorHandler.js    # Global error handler
├── postman/
│   └── Bookstore.postman_collection.json
└── README.md
```

---

## Setup & Installation

### 1. Clone or download the project

```bash
git clone <your-repo-url>
cd bookstore-api
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Copy `.env.example` to `.env` and fill in your MongoDB Atlas connection string:

```bash
cp .env.example .env
```

Edit `.env`:

```
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.mongodb.net/bookstore?retryWrites=true&w=majority
PORT=3000
```

> Get your Atlas connection string from: MongoDB Atlas → your cluster → Connect → Drivers → Node.js

### 4. Run the server

Development (with auto-restart):
```bash
npm run dev
```

Production:
```bash
npm start
```

You should see:
```
Connected to MongoDB
Server running on port 3000
```

---

## API Reference

Base URL (local): `http://localhost:3000`

| Endpoint | Method | Description | Sample Body |
|---|---|---|---|
| `/api/books` | GET | Get all books | — |
| `/api/books?page=1&limit=5` | GET | Paginated results | — |
| `/api/books?author=orwell&genre=fiction` | GET | Search + paginate | — |
| `/api/books/:id` | GET | Get one book by ID | — |
| `/api/books` | POST | Add a new book | See below |
| `/api/books/:id` | PUT | Update a book by ID | See below |
| `/api/books/:id` | DELETE | Delete a book by ID | — |

### Sample Request — POST /api/books

```json
{
  "title": "1984",
  "author": "George Orwell",
  "genre": "Dystopian Fiction",
  "price": 12.99,
  "publishedDate": "1949-06-08",
  "inStock": true
}
```

### Sample Response — POST /api/books (201 Created)

```json
{
  "_id": "6657a2c3f1d4e800123abc45",
  "title": "1984",
  "author": "George Orwell",
  "genre": "Dystopian Fiction",
  "price": 12.99,
  "publishedDate": "1949-06-08T00:00:00.000Z",
  "inStock": true,
  "createdAt": "2024-11-01T10:00:00.000Z",
  "updatedAt": "2024-11-01T10:00:00.000Z",
  "__v": 0
}
```

### Sample Response — GET /api/books (200 OK)

```json
{
  "data": [
    {
      "_id": "6657a2c3f1d4e800123abc45",
      "title": "1984",
      "author": "George Orwell",
      "genre": "Dystopian Fiction",
      "price": 12.99,
      "inStock": true
    }
  ],
  "total": 1,
  "page": 1,
  "limit": 10,
  "totalPages": 1
}
```

### Sample Response — DELETE /api/books/:id (200 OK)

```json
{
  "message": "Book deleted successfully"
}
```

### Error Response Shape

All errors return JSON:

```json
{
  "error": "Book not found"
}
```

### HTTP Status Codes Used

| Code | Meaning |
|---|---|
| 200 | Success |
| 201 | Created |
| 400 | Bad request (missing fields, invalid ID) |
| 404 | Book or route not found |
| 500 | Server/database error |

---

## Testing with Postman

1. Open Postman → Import → choose `postman/Bookstore.postman_collection.json`
2. The collection uses a `{{baseUrl}}` variable set to `http://localhost:3000`
3. Run the **Add a Book** request first to get a real ID, then paste it into the GET/PUT/DELETE requests

---

## Deploying on Vercel (5 marks)

Vercel supports Node.js serverless functions. To deploy:

1. Install Vercel CLI:
   ```bash
   npm install -g vercel
   ```

2. Add a `vercel.json` in the project root:
   ```json
   {
     "version": 2,
     "builds": [{ "src": "server.js", "use": "@vercel/node" }],
     "routes": [{ "src": "/(.*)", "dest": "server.js" }]
   }
   ```

3. Deploy:
   ```bash
   vercel
   ```

4. Set the `MONGO_URI` environment variable in Vercel Dashboard → Project → Settings → Environment Variables.

5. After deployment, your live API URL will look like:
   ```
   https://bookstore-api-xyz.vercel.app
   ```

> **Live API URL:** *(paste your Vercel URL here after deployment)*

---

## Notes

- Never commit your `.env` file — it contains your database credentials.
- Make sure your MongoDB Atlas cluster allows connections from your IP (or allow 0.0.0.0/0 for cloud deployments).
