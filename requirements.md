# 🏡 Airbnb Clone Backend – Requirements Specifications

This document provides a comprehensive overview of the technical and functional requirements for the backend features of the Airbnb Clone project. It covers core modules including **User Authentication**, **Property Management**, and **Booking System**, detailing API endpoints, input/output specifications, validation rules, and performance criteria. The objective is to provide clear guidance for backend developers to build a secure, scalable, and robust Airbnb-like system.

---

## User Authentication

Handles secure registration, login, and user management for guests and hosts. The following API endpoints are provided:

| Endpoint           | Method | Description                            |
| ------------------ | ------ | -------------------------------------- |
| /api/auth/register | POST   | Register a new user (guest or host)    |
| /api/auth/login    | POST   | User login via email/password or OAuth |
| /api/auth/profile  | GET    | Retrieve user profile                  |
| /api/auth/profile  | PUT    | Update user profile                    |

**Register (POST /api/auth/register)**

- **Input:**

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "StrongPassword123",
  "role": "guest"
}
```

- **Output:**

```json
{
  "userId": "12345",
  "token": "jwt_token_here"
}
```

**Login (POST /api/auth/login)**

- **Input:**

```json
{
  "email": "john@example.com",
  "password": "StrongPassword123"
}
```

- **Output:**

```json
{
  "userId": "12345",
  "token": "jwt_token_here"
}
```

**Validation rules:**

- Email format must be valid.
- Password must have at least 8 characters, 1 uppercase, 1 number.
- Role must be either `guest` or `host`.

**Performance criteria:**

- Authentication response time ≤ 200ms.
- JWT tokens expire in 24 hours.

---

## Property Management

Allows hosts to create, update, delete, and manage property listings. The following API endpoints are provided:

| Endpoint             | Method | Description                                    |
| -------------------- | ------ | ---------------------------------------------- |
| /api/properties      | POST   | Add new property                               |
| /api/properties/\:id | PUT    | Update property details                        |
| /api/properties/\:id | DELETE | Delete a property                              |
| /api/properties      | GET    | List all properties with search/filter options |

**Add Property (POST /api/properties)**

- **Input:**

```json
{
  "title": "Cozy Apartment",
  "description": "2 bed, 1 bath, city center",
  "location": "New York",
  "price": 120,
  "amenities": ["WiFi", "Pool", "Pet-friendly"],
  "availability": ["2025-09-01", "2025-09-15"],
  "images": ["image1.jpg", "image2.jpg"]
}
```

- **Output:**

```json
{
  "propertyId": "prop123",
  "status": "created"
}
```

**Validation rules:**

- Price must be ≥ 0.
- Availability dates must be valid future dates.
- At least one image is required.
- Amenities must be selected from predefined list.

**Performance criteria:**

- Property creation ≤ 300ms.
- Supports 10,000+ listings with pagination.

---

## Booking System

Manages booking creation, cancellation, status tracking, and prevents double-bookings. The following API endpoints are provided:

| Endpoint                  | Method | Description              |
| ------------------------- | ------ | ------------------------ |
| /api/bookings             | POST   | Create a new booking     |
| /api/bookings/\:id        | GET    | Retrieve booking details |
| /api/bookings/\:id/cancel | POST   | Cancel a booking         |
| /api/bookings             | GET    | List user bookings       |

**Create Booking (POST /api/bookings)**

- **Input:**

```json
{
  "propertyId": "prop123",
  "guestId": "12345",
  "startDate": "2025-09-01",
  "endDate": "2025-09-05",
  "totalPrice": 600
}
```

- **Output:**

```json
{
  "bookingId": "book789",
  "status": "pending"
}
```

**Validation rules:**

- Start date must be before end date.
- Booking must not overlap with existing confirmed bookings.
- Total price must match property price × number of nights.

**Performance criteria:**

- Booking creation ≤ 400ms.
- Prevent double-booking using database transactions.

---

## General Requirements

- All endpoints must return appropriate HTTP status codes (200, 201, 400, 401, 404, 500).
- Encrypt all sensitive data (passwords, payment info).
- Implement logging and global error handling for all processes.
- All API responses must be in JSON format.
- Modular architecture to ensure scalability for increasing users and bookings.
- Include unit, integration, and automated API tests to ensure reliability.

---

**End of Requirements Document**

````

---

✅ **Key fixes compared to your previous version:**
1. All **JSON blocks are properly fenced** with ```json.
2. Tables are correctly formatted for Markdown.
3. Headings and horizontal rules (---) are consistent.
4. The whole file is **one continuous cohesive README**, perfect for GitHub display.

---

If you want, I can now also **prepare a matching `README.md` for the root repo** that links to all your documentation folders (features, use cases, user stories, DFD, flowcharts) in the same clean style.

Do you want me to do that next?
````
