# Travel Website Project 3

A RESTful travel trip-management API built with **Node.js**, **Express**, and **MongoDB**. The project provides endpoints to create, read, update, and delete travel trip records.

## Features

- Create a new trip
- Retrieve all trips
- Retrieve a trip by its MongoDB ID
- Update an existing trip
- Delete a trip
- MongoDB validation and structured JSON responses

## Tech Stack

- Node.js
- Express.js
- MongoDB
- Mongoose
- dotenv

## Project Structure

```text
project3/
├── models/
│   └── Trip.js       # Mongoose trip schema
├── server.js         # Express server and API routes
├── package.json      # Project metadata and dependencies
└── README.md         # Project documentation
```

## Trip Model

| Field | Type | Required | Description |
|---|---|---:|---|
| `title` | String | Yes | Name of the trip |
| `location` | String | Yes | Trip destination |
| `description` | String | No | Additional trip details |
| `price` | Number | Yes | Trip price |
| `duration` | String | No | Trip duration |

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm
- A MongoDB database (local or MongoDB Atlas)

### Installation

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd project3
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `.env` file in the project root:

   ```env
   MONGO_URI=mongodb://127.0.0.1:27017/travel-project
   ```

   For MongoDB Atlas, replace the value with your Atlas connection string.

4. Start the server:

   ```bash
   node server.js
   ```

The server runs at:

```text
http://localhost:3000
```

## API Endpoints

### Welcome

```http
GET /
```

Returns a welcome message.

### Create a Trip

```http
POST /trips
Content-Type: application/json
```

Request body:

```json
{
  "title": "Mountain Adventure",
  "location": "Hunza",
  "description": "A scenic mountain trip",
  "price": 25000,
  "duration": "5 days"
}
```

Response: `201 Created`

### Get All Trips

```http
GET /trips
```

Response: `200 OK`

### Get a Trip by ID

```http
GET /trips/:id
```

Response:

- `200 OK` when found
- `404 Not Found` when the trip does not exist
- `400 Bad Request` for an invalid ID

### Update a Trip

```http
PUT /trips/:id
Content-Type: application/json
```

Request body can contain one or more trip fields:

```json
{
  "price": 28000,
  "duration": "6 days"
}
```

Response:

- `200 OK` when updated
- `404 Not Found` when the trip does not exist
- `400 Bad Request` for invalid data or ID

### Delete a Trip

```http
DELETE /trips/:id
```

Response:

- `200 OK` with a success message
- `404 Not Found` when the trip does not exist
- `400 Bad Request` for an invalid ID

## Example Request

```bash
curl -X POST http://localhost:3000/trips \
  -H "Content-Type: application/json" \
  -d '{"title":"Beach Holiday","location":"Karachi","price":18000,"duration":"3 days"}'
```

## Environment Variables

| Variable | Required | Description |
|---|---:|---|
| `MONGO_URI` | Yes | MongoDB connection string |

## Error Handling

The API returns JSON error messages for invalid requests, database errors, missing resources, and validation failures.

## License

This project uses the ISC license.
