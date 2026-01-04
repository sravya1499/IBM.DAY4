# IBM.DAY4
📚 Library Management System API

A robust RESTful API built with **Node.js**, **Express**, and **MongoDB**. This system allows for managing a book inventory, tracking stock levels, and filtering books by specific criteria.
 📂 Project Architecture

Understanding how the files interact is key to navigating this repository:

* **`app.js`**: The main entry point containing all API routes and server logic.
* **`bookmodel.js`**: Defines the Mongoose schema for the "Book" collection.
* **`db.js`**: Handles the connection logic to the MongoDB database.
* **`package.json`**: Lists dependencies including `express` and `mongoose`.



 🚀 Getting Started
 Prerequisites

* **Node.js** (v14 or higher recommended)
* **MongoDB** (Running locally on `mongodb://127.0.0.1:27017`)

 Installation

1. **Clone the repo**:
```bash
git clone <your-repository-url>
cd library-api



2. **Install Dependencies**:
npm install



3. **Fix Pathing (Critical)**:
In your `app.js`, update the model import to point to the correct file:
```javascript
const Book = require("./bookmodel"); // Ensure this matches your filename



4. **Run the Server**:
node app.js

*Server will start on `http://localhost:3000*`.

 📡 API Reference

### 1. Database Initialization

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/addBooks` | Seeds the database with 7 initial books (Clean Code, Atomic Habits, etc.). |

 2. Retrieval (Read)

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/books` | Fetches the complete list of all books. |
| `GET` | `/books/category/:category` | Filters books by a specific category (e.g., "AI", "Programming"). |
| `GET` | `/books/year/after2015` | Returns books with a `publishedYear` greater than 2015. |

 3. Management (Update & Delete)

| Method | Endpoint | Logic |
| --- | --- | --- |
| `PUT` | `/books/updateCopies/:id` | Adjusts `availableCopies`. Prevents updates that would result in negative stock. |
| `PUT` | `/books/changeCategory/:id` | Updates the `category` string for a specific book. |
| `DELETE` | `/books/delete/:id` | Deletes a book **only if** `availableCopies` is exactly 0. |

 🛠️ Data Model

The system enforces the following data structure for every book:

* **title**: String
* **author**: String
* **category**: String
* **publishedYear**: Number
* **availableCopies**: Number (Minimum value: 0)



🧪 Example Test Commands (cURL)

**Increase stock by 3:**
curl -X PUT http://localhost:3000/books/updateCopies/<BOOK_ID> \
     -H "Content-Type: application/json" \
     -d '{"change": 3}'


**Attempt to delete a book:**
curl -X DELETE http://localhost:3000/books/delete/<BOOK_ID>


🐞 Troubleshooting

* **Error: "Book not found"**: Ensure you are passing a valid MongoDB `ObjectId` in the URL parameters.
* **Error: "Negative stock not allowed"**: The API will block any `PUT` request that tries to reduce copies below zero.
* **DB Connection**: Ensure your local MongoDB service is active. The connection string used is `mongodb://127.0.0.1:27017/libraryDB`.

---

Would you like me to create a **`.gitignore`** file for you to ensure you don't upload your `node_modules` to GitHub?
