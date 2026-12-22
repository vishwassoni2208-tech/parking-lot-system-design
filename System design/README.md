# Parking Lot System — Simple System Design Guide

This guide explains the project in plain English. You can use it for a presentation, viva, or to introduce the system to a teammate.

## 1. The system in one sentence

Parkwise is a web app where a driver can park a vehicle, receive a ticket, check and pay the parking charge, and download a receipt. An Admin can view activity across the garage.

## 2. Who uses the app?

### Normal user

- Creates an account and signs in.
- Can park more than one vehicle from the same account.
- Can see their own tickets, space, floor, time, payment, and receipts.
- Cannot view another user's parking details.

### Admin

- Sees an overview of users and parking sessions across the garage.
- Checks vacant, occupied, and reserved spaces by floor.
- Searches records by vehicle number or status.
- The Admin account is configured separately when the app starts.

## 3. Main parts of the system

```text
+---------------------+       REST API        +----------------------+
| User / Admin        | --------------------> | Spring Boot backend  |
| React in browser    | <-------------------- | Rules and security   |
+---------------------+                       +----------+-----------+
                                                         |
                                                         | save/read data
                                                         v
                                              +----------------------+
                                              | PostgreSQL database  |
                                              | Users, bays, tickets |
                                              | payments, messages   |
                                              +----------------------+
                                                         |
                                   optional connections  |
                          +----------------+-------------+-------------+
                          |                |                           |
                          v                v                           v
                     Razorpay         OpenAI support                Twilio SMS
                      Payment          AI assistant                Text message
```

**In simple terms:** React displays the pages and buttons. Spring Boot checks requests and applies the parking rules. PostgreSQL stores records. Razorpay, OpenAI, and Twilio are used only when their settings and keys are provided.

## 4. What happens when a vehicle parks?

```text
User enters a vehicle number and type
                |
                v
Backend checks: is this number already PARKED?
          | Yes                  | No
          v                      v
Reject request          Find a compatible vacant bay
                                 |
                                 v
                    Lock the bay and save a ticket
                                 |
                                 v
                 Return the space, floor, and entry time
```

1. The user enters a vehicle number and chooses a type: motorcycle, car, SUV, van, or truck.
2. The backend puts the number into a standard format and checks whether it already has an active parking session.
3. The backend chooses the smallest vacant bay that fits the vehicle. Reserved bays are not assigned to customers.
4. The ticket and bay status are updated together in the database.
5. The screen shows the space, floor, and entry time. The entry signal and barrier are visual animations only.

## 5. How payment and exit work

```text
User selects "Pay & exit"
             |
             v
Backend calculates the final charge from time and rates
             |
             v
Sandbox payment or configured Razorpay payment
        | failed/pending         | successful
        v                        v
Vehicle stays parked     Ticket exits; bay becomes vacant
                                 |
                                 v
                       Thank-you message and receipt
```

- Parking time is rounded up to a whole hour, with a one-hour minimum.
- Weekend hours cost 20% extra. New Year's Day, Christmas, and configured festival dates cost 30% extra.
- With Razorpay, the backend verifies the provider's payment status and signature. The vehicle can exit only after success is confirmed.
- If payment fails or is pending, the ticket stays parked and the bay stays occupied.
- After successful payment, the backend exits the ticket and makes the bay vacant.
- The user can download a PDF receipt after payment, and can download older paid receipts from My Activity.

## 6. What does the database store?

| Record | What it contains |
|---|---|
| User | Name, phone number, secure password hash, and USER/ADMIN role |
| Parking slot | Floor, bay number, size, and AVAILABLE/OCCUPIED/RESERVED status |
| Parking session | Vehicle number/type, owner, bay, entry/exit time, and PARKED/EXITED status |
| Payment | Amount, method, result, and payment provider reference |
| Notification | Parking confirmation and thank-you message saved to the user's account |

The user-facing **ticket** is a view of a parking session; it is not a second copy of the same record.

## 7. What each technology does

| Technology | Role in this project |
|---|---|
| React | Browser frontend: login, parking form, map, activity, and payment screen |
| Java + Spring Boot | Backend API: login, parking rules, payment verification, receipts, and Admin access |
| PostgreSQL | Database for accounts, bays, sessions, payments, and notifications |
| Docker Compose | Starts the database, backend, and frontend together on a laptop |
| JWT | A temporary access token sent with requests after login |
| Razorpay | Hosted card checkout and UPI payment link/QR when configured |
| OpenAI API | Answers from the Help & Support assistant when a key is set |
| Twilio | SMS notifications when configured |

## 8. Security and duplicate parking protection

- Passwords are not stored as plain text; the database stores BCrypt hashes.
- A normal user can access only their own tickets. Admin APIs require the Admin role.
- A backend check and a database unique rule both prevent the same vehicle number from having two active sessions.
- Bay selection uses a database transaction and row lock so two arriving vehicles should not receive the same bay.
- The app does not collect or save card numbers or CVV. Configured Razorpay checkout handles card details.
- Before deployment, set your own JWT secret and provider keys. `.env.example` contains demo or blank settings.

## 9. What helps with higher traffic?

- Database indexes support frequent searches for vehicle, ticket, payment, and slot status.
- Bay allocation runs inside a transaction with row locking.
- Admin records are loaded in pages instead of all at once.
- The database connection pool can be configured.

**Limit:** The project has not been load-tested at 20,000 vehicles per day. Before production at that scale, benchmark peak traffic, monitor the database, and plan monthly partitioning or read replicas if needed.

## 10. Local demo versus real services

- Without payment keys, the app uses sandbox payments; no money is transferred.
- Sandbox mode offers demo card, UPI, and cash options. Real/test payments use configured Razorpay card or UPI flows.
- Razorpay test credentials are needed to try the real/test card and UPI flows.
- Twilio credentials are needed for SMS; otherwise, parking details stay in the in-app account inbox.
- Without an AI key, basic parking-help replies are available. Full multilingual AI support needs an OpenAI API key.
- Entry/exit barriers and traffic lights are UI animations; no physical gate hardware is connected.
- If browser location permission is granted, approximate coordinates appear in the browser. This demo does not use them to choose a nearby garage.

## 11. How to start the app locally

1. Extract `parking-lot-system.zip`.
2. Start Docker Desktop.
3. Open PowerShell/Terminal in the extracted `parking-lot-system` folder.
4. Run:

   ```powershell
   docker compose up --build
   ```

5. Open `http://localhost:5173` in a browser.
6. To create the first Admin, copy `.env.example` to `.env`, set `ADMIN_PHONE` and an `ADMIN_PASSWORD` of at least 12 characters, then run the Docker command again.

## 12. A 30-second explanation

> “React displays the parking website. The Java Spring Boot backend handles login, vehicle checks, bay assignment, and payment rules. PostgreSQL stores users, bays, tickets, and payments. Each vehicle gets a compatible vacant bay. The ticket stays parked until payment succeeds; then it exits and the bay becomes available again. An Admin can see all parking records, while a normal user can see only their own.”
