# Find My Restaurant 🍽️

A comprehensive RESTful API backend service for restaurant management built with Node.js, Express, and MongoDB. This application provides complete CRUD operations for restaurant data with built-in validation, filtering, and search capabilities.

[![License: ISC](https://img.shields.io/badge/License-ISC-blue.svg)](https://opensource.org/licenses/ISC)
[![Node.js](https://img.shields.io/badge/Node.js-43853D?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-404D59)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?logo=mongodb&logoColor=white)](https://www.mongodb.com/)

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [API Endpoints](#-api-endpoints)
- [Data Model](#-data-model)
- [Status Codes](#-status-codes)
- [Development Timeline](#-development-timeline)
- [Contributing](#-contributing)
- [License](#-license)

## ✨ Features

- **Complete CRUD Operations**: Create, Read, Update, and Delete restaurant records
- **Advanced Filtering**: Search restaurants by category, rating, and ID
- **Request Validation**: Middleware-based validation for data integrity
- **Category Management**: Retrieve all available restaurant categories
- **Rating-based Search**: Find restaurants with minimum rating thresholds
- **RESTful Architecture**: Clean and intuitive API design
- **MongoDB Integration**: Efficient data storage with Mongoose ODM
- **Error Handling**: Comprehensive error responses with appropriate HTTP status codes

## 🛠 Tech Stack

| Technology | Purpose |
|------------|---------|
| **Node.js** | JavaScript runtime environment |
| **Express.js** | Web application framework |
| **MongoDB** | NoSQL database for data persistence |
| **Mongoose** | ODM (Object Data Modeling) library |
| **body-parser** | Middleware for parsing JSON requests |

## 📁 Project Structure

```
Find-My-Restaurant/
├── configs/
│   ├── db.config.js              # MongoDB connection configuration
│   └── server.config.js          # Server port and settings
├── controllers/
│   └── restaurant.controller.js  # Business logic for CRUD operations
├── middlewares/
│   └── restaurant.validator.js   # Request validation middleware
├── models/
│   └── restaurant.model.js       # Restaurant schema definition
├── routes/
│   └── index.js                  # API route definitions
├── utils/
│   └── defaults.utils.js         # Utility functions and defaults
├── server.js                     # Application entry point
├── package.json                  # Project dependencies and scripts
└── README.md                     # Project documentation
```

## 🚀 Getting Started

### Prerequisites

Before running this application, ensure you have:

- **Node.js** (v14 or higher) installed
- **MongoDB** instance running (local or cloud)
- **npm** or **yarn** package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/durgesh137/Find-My-Restaurant.git
   cd Find-My-Restaurant
   ```

2. **Initialize the project** (if not already done)
   ```bash
   npm init -y
   ```

3. **Install dependencies**
   ```bash
   npm install express mongoose body-parser
   ```

4. **Configure the application**
   
   Update the configuration files:
   - **`configs/db.config.js`**: Set your MongoDB connection URL
   - **`configs/server.config.js`**: Set your desired PORT number

5. **Start the server**
   ```bash
   npm start
   ```
   or
   ```bash
   node server.js
   ```

The server will start and connect to MongoDB. You should see:
```
Server started on the port no : <PORT>
Connected to database
```

## 📡 API Endpoints

All endpoints are prefixed with `/findMyRestaurant/api/restaurant`

### 1. Create a New Restaurant
- **Method**: `POST`
- **Endpoint**: `/findMyRestaurant/api/restaurant/add`
- **Description**: Creates a new restaurant with validated fields
- **Request Body**:
  ```json
  {
    "name": "Restaurant Name",
    "description": "Restaurant description",
    "category": "Italian",
    "imageURL": "https://example.com/image.jpg",
    "location": "123 Main St, City",
    "phone": "+1234567890",
    "rating": 4.5
  }
  ```
- **Response**: `200 OK` with created restaurant data

### 2. Get All Restaurants
- **Method**: `GET`
- **Endpoint**: `/findMyRestaurant/api/restaurant/`
- **Description**: Retrieves all restaurants from the database
- **Response**: `200 OK` with array of restaurant objects

### 3. Get All Restaurant Categories
- **Method**: `GET`
- **Endpoint**: `/findMyRestaurant/api/restaurant/categories`
- **Description**: Returns all unique restaurant categories
- **Response**: `200 OK` with array of category names

### 4. Get Restaurants by Category
- **Method**: `GET`
- **Endpoint**: `/findMyRestaurant/api/restaurant/categories/:category`
- **Description**: Returns all restaurants of a specific category
- **Example**: `/findMyRestaurant/api/restaurant/categories/Italian`
- **Response**: `200 OK` with filtered restaurant array

### 5. Get Restaurant by ID
- **Method**: `GET`
- **Endpoint**: `/findMyRestaurant/api/restaurant/:id`
- **Description**: Retrieves a specific restaurant by its MongoDB ObjectId
- **Response**: 
  - `200 OK` with restaurant data
  - `404 Not Found` if restaurant doesn't exist

### 6. Get Restaurants by Minimum Rating
- **Method**: `GET`
- **Endpoint**: `/findMyRestaurant/api/restaurant/rating/:ratingValue`
- **Description**: Returns restaurants with rating >= specified value
- **Example**: `/findMyRestaurant/api/restaurant/rating/4.0`
- **Response**: `200 OK` with filtered restaurant array

### 7. Update Restaurant
- **Method**: `PUT`
- **Endpoint**: `/findMyRestaurant/api/restaurant/:id`
- **Description**: Updates restaurant details with validation
- **Request Body**: Partial or complete restaurant object
- **Response**: `200 OK` with updated restaurant data

### 8. Delete Restaurant by ID
- **Method**: `DELETE`
- **Endpoint**: `/findMyRestaurant/api/restaurant/:id`
- **Description**: Deletes a specific restaurant from the database
- **Response**: `200 OK` with deleted restaurant data

### 9. Delete All Restaurants
- **Method**: `DELETE`
- **Endpoint**: `/findMyRestaurant/api/restaurant/`
- **Description**: Removes all restaurants from the collection
- **Response**: `200 OK` with deletion confirmation

## 📊 Data Model

### Restaurant Schema

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `name` | String | Yes | - | Restaurant name |
| `description` | String | Yes | - | Detailed description |
| `category` | String | Yes | "Miscellaneous" | Cuisine category |
| `imageURL` | String | Yes | "image URL" | Restaurant image URL |
| `location` | String | Yes | - | Physical address |
| `phone` | String | Yes | - | Contact number |
| `rating` | Number | No | null | Rating (0-5 scale) |

## 🔢 Status Codes

The API uses standard HTTP status codes:

| Code | Status | Description |
|------|--------|-------------|
| `200` | **OK** | Request successful, data returned |
| `404` | **Not Found** | Requested resource not found |
| `500` | **Internal Server Error** | Invalid syntax or server error |

## 📝 Development Timeline

### Commit 1: Database Connection Setup
- ✅ MongoDB integration with Mongoose
- ✅ Server and database configuration files
- ✅ Request handling with body-parser
- ✅ Basic Express server setup

### Commit 2: REST API Endpoints - I (Create)
- ✅ Restaurant schema creation (`restaurant.model.js`)
- ✅ Controller implementation for CRUD operations
- ✅ Validation middleware for request validation
- ✅ Route configuration and integration
- ✅ Add restaurant functionality with field validation

### Commit 3: REST API Endpoints - II (Read All)
- ✅ Get all restaurants endpoint
- ✅ Response handling for empty collections
- ✅ Error handling with 500 status codes

### Commit 4: REST API Endpoints - III (Advanced Read)
- ✅ Get restaurant categories
- ✅ Filter restaurants by category
- ✅ Get restaurant by ID with 404 handling
- ✅ Filter restaurants by minimum rating
- ✅ Query operators (`$gte`) for rating comparison

### Commit 5: REST API Endpoints - IV (Update & Delete)
- ✅ Update restaurant details with validation
- ✅ Delete single restaurant by ID
- ✅ Delete all restaurants functionality
- ✅ Pre-deletion response preparation

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 👤 Author

**Durgesh Kumar**
- GitHub: [@durgesh137](https://github.com/durgesh137)
- Repository: [Find-My-Restaurant](https://github.com/durgesh137/Find-My-Restaurant)

## 📄 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

---

**Built with ❤️ using Node.js, Express, and MongoDB**

