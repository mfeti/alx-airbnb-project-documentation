# 🎭 Airbnb Clone Backend – Use Case Diagram

This directory contains the **Use Case Diagram** for the Airbnb Clone Backend.  
It visualizes the interactions between different system actors (users and services) and the backend system’s core functionalities.

---

## 🎯 Objective

To represent the **functional requirements** of the Airbnb Clone Backend by showing how **Guests, Hosts, and Admins** interact with the system, as well as how external services (e.g., payment gateway, email service) integrate into the workflow.

---

## 🗂 Contents

- **airbnb-clone-usecase-diagram.png** → Exported PNG file of the use case diagram.
- _(Optional)_ `.drawio` file → Editable Draw.io version of the diagram (to be added if needed).

---

## 👥 Actors

- **Guest** → Registers, books properties, makes payments, leaves reviews.
- **Host** → Manages property listings, responds to reviews, receives payouts.
- **Admin** → Oversees users, listings, bookings, and payments through the admin dashboard.
- **Payment Gateway (Stripe/PayPal)** → Processes secure guest payments and host payouts.
- **Email Service (SendGrid/Mailgun)** → Sends booking confirmations, cancellations, and other notifications.

---

## 🔑 Use Cases

### For Guests

- Register/Login
- Manage Profile
- Search & Filter Properties
- Book Property
- Cancel Booking
- Make Payments
- Leave Reviews
- Receive Notifications

### For Hosts

- Manage Profile
- Add/Edit/Delete Properties
- Receive Payouts
- Respond to Reviews
- Receive Notifications

### For Admins

- Manage Users
- Manage Listings
- Manage Bookings
- Manage Payments

### External Services

- **Payment Gateway** → Linked to “Make Payment” and “Host Payout”
- **Email Service** → Linked to “Notifications”

---

## 📸 Preview

![Use Case Diagram](./airbnb-clone-usecase-diagram.png)

---

📌 This Use Case Diagram ensures that all **system interactions** are clearly defined and provides a **visual reference** for backend development.
