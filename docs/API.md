# API Documentation for CutIt Project

## Overview

This document outlines the API specifications for the CutIt project, detailing the available endpoints, their parameters, and usage examples. The API is designed to facilitate communication between the Mini App, the Backend, and the Telegram Bot.

## Base URL

The base URL for the API is:

```
https://api.cutit.example.com
```

## Endpoints

### 1. Get Services

- **Endpoint:** `GET /api/services`
- **Description:** Retrieves a list of available services.
- **Parameters:**
  - `category_id` (optional): Filter services by category.
- **Response:**
  - **200 OK**
    ```json
    [
      {
        "id": 1,
        "name": "Haircut",
        "category": "Hair",
        "requires_consultation": false
      },
      {
        "id": 2,
        "name": "Coloring",
        "category": "Hair",
        "requires_consultation": true
      }
    ]
    ```

### 2. Create Booking

- **Endpoint:** `POST /api/bookings`
- **Description:** Creates a new booking for a service.
- **Request Body:**
  ```json
  {
    "user_id": "12345",
    "service_id": 1,
    "time_slot_id": "2023-10-01T10:00:00Z",
    "consultation_required": false
  }
  ```
- **Response:**
  - **201 Created**
    ```json
    {
      "id": "67890",
      "status": "WAITING_PAYMENT"
    }
    ```

### 3. Update Booking Status

- **Endpoint:** `PATCH /api/bookings/:id/status`
- **Description:** Updates the status of an existing booking.
- **Parameters:**
  - `id`: The ID of the booking to update.
- **Request Body:**
  ```json
  {
    "status": "CONFIRMED"
  }
  ```
- **Response:**
  - **200 OK**
    ```json
    {
      "id": "67890",
      "status": "CONFIRMED"
    }
    ```

## Authentication

All requests to the API must include the following header for authentication:

```
X-Telegram-Init-Data: <your_auth_token>
```

## Error Handling

The API uses standard HTTP status codes to indicate the success or failure of a request. Common error responses include:

- **400 Bad Request:** Invalid request parameters.
- **401 Unauthorized:** Authentication failed.
- **404 Not Found:** Resource not found.
- **500 Internal Server Error:** An unexpected error occurred.

## Usage Example

### Creating a Booking

To create a booking, send a POST request to the `/api/bookings` endpoint with the required parameters:

```bash
curl -X POST https://api.cutit.example.com/api/bookings \
-H "Content-Type: application/json" \
-H "X-Telegram-Init-Data: <your_auth_token>" \
-d '{
  "user_id": "12345",
  "service_id": 1,
  "time_slot_id": "2023-10-01T10:00:00Z",
  "consultation_required": false
}'
```

### Response

A successful booking creation will return a response similar to:

```json
{
  "id": "67890",
  "status": "WAITING_PAYMENT"
}
```

## Conclusion

This API documentation provides a comprehensive overview of the endpoints available in the CutIt project. For further details or updates, please refer to the project's main documentation or contact the development team.