# Booking System - Architecture Diagrams

## CURRENT FLOW (Broken for Production)

```
┌─────────────────────────────────────────────────────────────────┐
│                    GUEST JOURNEY (CURRENT)                      │
└─────────────────────────────────────────────────────────────────┘

    1. Browse Rooms                2. Fill Booking Form
    ┌──────────────────┐          ┌───────────────────┐
    │  /rooms          │    →     │ /booking          │
    │  - Room cards    │          │ - Guest info      │
    │  - Price/images  │          │ - Dates           │
    └──────────────────┘          │ - Payment method  │
                                  └───────────────────┘
                                           ↓
                         3. Validate (In-memory only)
                         ┌──────────────────────────┐
                         │ Check availability       │
                         │ (from /lib/data.ts)     │
                         │ ❌ NO database check    │
                         └──────────────────────────┘
                                    ↓
                    4. POST /api/payment/create-order
                    ┌───────────────────────────────────┐
                    │ Routes to payment gateway:        │
                    │ - Razorpay                        │
                    │ - Stripe                          │
                    │ - PayPal                          │
                    │ - Card/Bank/UPI                   │
                    │ ❌ NO database save               │
                    │ ✅ Returns bookingId              │
                    └───────────────────────────────────┘
                                    ↓
                5. Redirect to /booking/confirmation
                ┌─────────────────────────────────────────┐
                │ GET /booking/confirmation?bookingId=BK  │
                │ - Displays URL params                   │
                │ ❌ NO database verification            │
                │ ❌ NO payment status check             │
                │ ❌ NO email sent                       │
                │ ⚠️  UNVERIFIED - User could fake this  │
                └─────────────────────────────────────────┘
                                    ↓
            ⚠️  Booking shown as "confirmed" but:
            - ❌ Not in database
            - ❌ Payment not verified
            - ❌ Customer not created
            - ❌ Email not sent
            - ❌ Status never updated


┌─────────────────────────────────────────────────────────────────┐
│              PAYMENT GATEWAY WEBHOOKS (IGNORED)                 │
└─────────────────────────────────────────────────────────────────┘

Payment Gateway                Your Server
      ↓                              ↓
  [Payment              Webhook      ❌ No endpoint
   Processed] ────────→ POST /api/webhooks/*
                        ❌ No handler
                        ❌ verifyPayment() always returns true

Result: Booking status remains "pending" FOREVER
```

---

## REQUIRED FLOW (Production-Ready)

```
┌─────────────────────────────────────────────────────────────────┐
│                   GUEST JOURNEY (REQUIRED)                      │
└─────────────────────────────────────────────────────────────────┘

    1. Browse Rooms                2. Fill Booking Form
    ┌──────────────────┐          ┌───────────────────┐
    │  /rooms          │    →     │ /booking          │
    │  - Room cards    │          │ - Guest info      │
    │  - Price/images  │          │ - Dates           │
    └──────────────────┘          │ - Payment method  │
                                  └───────────────────┘
                                           ↓
                         3. Validate Database
                         ┌──────────────────────────┐
                         │ GET /api/availability    │
                         │ Query: SELECT FROM       │
                         │ bookings WHERE...        │
                         │ ✅ Real-time check       │
                         │ ✅ Race condition safe   │
                         └──────────────────────────┘
                                    ↓
    4. POST /api/payment/create-order
    ┌──────────────────────────────────────────────────┐
    │ 1. Create booking with status: PENDING           │
    │    INSERT INTO bookings (id, status, ...)        │
    │ 2. Reserve room inventory                        │
    │    UPDATE rooms SET available_rooms = ...        │
    │ 3. Route to payment gateway                      │
    │    - Razorpay                                    │
    │    - Stripe                                      │
    │    - PayPal                                      │
    │    - Card/Bank/UPI                              │
    │ 4. Return bookingId + payment details            │
    └──────────────────────────────────────────────────┘
                                    ↓
    5a. Redirect to /booking/confirmation
    ┌──────────────────────────────────────────┐
    │ GET /api/bookings/{bookingId}            │
    │ ✅ Verify booking exists                 │
    │ ✅ Check status (still PENDING)          │
    │ ✅ Show full booking details             │
    │ ✅ Display "Awaiting payment verification"
    │ ✅ Offer email confirmation resend       │
    └──────────────────────────────────────────┘
                                    ↓
    ┌──────────────────────────────────────────┐
    │        PAYMENT PROCESSING (Async)        │
    │                                          │
    │ Payment Gateway                          │
    │      ↓                                   │
    │  [Processes Payment]                     │
    │      ↓                                   │
    │  [Sends Webhook]                         │
    │      ↓                                   │
    │  POST /api/webhooks/razorpay             │
    │  POST /api/webhooks/stripe               │
    │  POST /api/webhooks/paypal               │
    │      ↓                                   │
    │  ✅ Verify signature                     │
    │  ✅ Check payment status                 │
    │  ✅ UPDATE booking SET status = CONFIRMED
    │  ✅ Send confirmation email              │
    │  ✅ Log transaction                      │
    └──────────────────────────────────────────┘
                                    ↓
    5b. Guest receives email with:
    ┌──────────────────────────────┐
    │ ✅ Booking confirmation      │
    │ ✅ Booking reference         │
    │ ✅ Full details (dates, etc.)│
    │ ✅ Invoice/receipt           │
    │ ✅ QR code                   │
    │ ✅ Cancellation link         │
    └──────────────────────────────┘
                                    ↓
    6. Guest can view booking anytime
    ┌──────────────────────────────┐
    │ /my-bookings/{bookingId}     │
    │ ✅ Fetch from database       │
    │ ✅ Show confirmed status     │
    │ ✅ Modify/cancel options     │
    └──────────────────────────────┘
```

---

## DATA FLOW: CURRENT vs. REQUIRED

### CURRENT DATA FLOW (Not Production-Ready)

```
Frontend                Backend                    Database
   ↓                      ↓                            ↓
BookingForm              POST /api/*              /lib/data.ts
   ↓                      ↓                         (mock data)
Submit                   Generate ID                  ↓
   ↓                      ↓                        In-memory
Validate                 Create Order               arrays only
(Zod)                     ↓                            ↓
   ↓                    Return ID              ❌ NOT STORED
Redirect to         (no database save)
Confirmation             ↓                        Data lost on
   ↓                  Client-side URL          page refresh
Display              (/booking/confirmation?
(from URL            bookingId=BK-...)
params)                  ↓
   ↓                 ❌ NO VERIFICATION
User sees
"Confirmed"
(but it's fake!)
```

### REQUIRED DATA FLOW

```
Frontend                  Backend                     Database
   ↓                       ↓                              ↓
BookingForm              POST /api/*                  Supabase
   ↓                       ↓
Submit                   1. SAVE booking
   ↓                      (INSERT)
Validate                  ↓
(Zod + API)              2. RESERVE inventory
   ↓                      (UPDATE rooms)
Redirect to              ↓
Confirmation            3. Create payment
   ↓                      order
Fetch data              ↓
API call                Return bookingId
   ↓                      ↓
GET /api/bookings/    Update frontend
{bookingId}            (show pending state)
   ↓                      ↓
Display full       ┌─────────────────────┐
booking from DB    │ ASYNC: Payment      │
   ↓               │ Gateway Webhook     │
Show "Awaiting     │ POST /api/webhooks/ │
payment"           │ ✅ Verify signature │
   ↓               │ ✅ Update status    │
                   │ ✅ Send email       │
                   └─────────────────────┘
                           ↓
                     (Status changes
                      to CONFIRMED)
                           ↓
                  Guest receives
                  email with link
                           ↓
                  Guest checks
                  /my-bookings/
                  Sees: CONFIRMED
```

---

## DATABASE TABLES - CURRENT STATE

### Bookings Table (Supabase)

```
┌──────────────────────────────────────────────────────────────┐
│                        BOOKINGS                              │
├──────────────────────────────────────────────────────────────┤
│ Column                  │ Type      │ Status               │
├─────────────────────────┼───────────┼──────────────────────┤
│ id (BK-XXXXXX)          │ text      │ ✅ Generated OK      │
│ room_id                 │ text      │ ✅ Foreign key OK    │
│ customer_id             │ uuid      │ ❌ Always NULL       │
│ guest_name              │ text      │ ❌ Never saved       │
│ email                   │ text      │ ❌ Never saved       │
│ phone                   │ text      │ ❌ Never saved       │
│ check_in (date)         │ date      │ ❌ Never saved       │
│ check_out (date)        │ date      │ ❌ Never saved       │
│ nights                  │ integer   │ ❌ Never saved       │
│ amount                  │ integer   │ ❌ Never saved       │
│ status                  │ enum      │ ❌ Always PENDING    │
│ payment_method          │ enum      │ ❌ Never saved       │
│ razorpay_order_id       │ text      │ ❌ Never saved       │
│ razorpay_payment_id     │ text      │ ❌ Never saved       │
│ stripe_payment_intent   │ text      │ ❌ Never saved       │
│ paypal_order_id         │ text      │ ❌ Never saved       │
│ requests                │ text      │ ❌ Never saved       │
│ created_at              │ timestamptz│ ❌ Never saved       │
└─────────────────────────┴───────────┴──────────────────────┘

Result: TABLE IS EMPTY OR ONLY HAS TEST DATA
```

### What Should Happen:
```
Booking created in API route:
INSERT INTO bookings (id, room_id, guest_name, email, phone, 
  check_in, check_out, nights, amount, status, payment_method, 
  razorpay_order_id, created_at)
VALUES ('BK-123456', 'room_aurora', 'Anika Rao', 'anika@ex.com', 
  '+91...', '2026-07-12', '2026-07-15', 3, 204000, 'pending', 
  'razorpay', 'order_1234567890', NOW());
  
Then after webhook:
UPDATE bookings 
SET status = 'confirmed', razorpay_payment_id = 'pay_1234567890'
WHERE id = 'BK-123456';
```

---

## PAYMENT GATEWAY INTEGRATION - CURRENT

```
┌──────────────────────────────────────────────────────────┐
│              RAZORPAY INTEGRATION                        │
├──────────────────────────────────────────────────────────┤
│ ✅ Create Order                                          │
│   - Razorpay SDK connected                              │
│   - Orders created successfully                         │
│   - Falls back to demo when env vars missing            │
│                                                         │
│ ❌ Webhook Handler                                      │
│   - No /api/webhooks/razorpay endpoint                 │
│   - No signature verification                          │
│   - verifyPayment() always returns true                │
│                                                         │
│ ❌ Booking Status Update                               │
│   - No status change on successful payment             │
│                                                         │
│ ❌ Customer Linking                                    │
│   - Customer created but not linked to booking         │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│              STRIPE INTEGRATION                         │
├──────────────────────────────────────────────────────────┤
│ ✅ Create PaymentIntent                                │
│   - Direct API calls (no SDK)                          │
│   - client_secret generated                           │
│   - Demo mode available                               │
│                                                         │
│ ❌ Webhook Handler                                      │
│   - No /api/webhooks/stripe endpoint                  │
│   - No event verification                             │
│   - No payment_intent.succeeded listener              │
│                                                         │
│ ❌ Confirmation Logic                                  │
│   - Front-end confirmation not implemented            │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│              PAYPAL INTEGRATION                         │
├──────────────────────────────────────────────────────────┤
│ ✅ Create Order                                         │
│   - OAuth2 token generation                           │
│   - Checkout order creation                           │
│   - Demo mode available                               │
│                                                         │
│ ❌ Webhook Handler (IPN)                               │
│   - No /api/webhooks/paypal endpoint                  │
│   - No IPN listener                                   │
│   - No verification                                   │
│                                                         │
│ ❌ Order Capture                                        │
│   - Orders created but not captured                   │
│   - No payment confirmation                           │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│              CARD/BANK/UPI (MOCK)                       │
├──────────────────────────────────────────────────────────┤
│ ❌ Card Processing                                       │
│   - Mock processor only                               │
│   - No PCI compliance                                │
│   - No real payment                                   │
│                                                         │
│ ❌ Bank Transfer                                        │
│   - Response handler only                            │
│   - No status polling                                │
│                                                         │
│ ✅ UPI Collection                                      │
│   - User UPI ID collected                            │
│   - Merchant UPI ID in env                           │
│   - ❌ But no payment processing                     │
└──────────────────────────────────────────────────────────┘
```

---

## PAYMENT VERIFICATION CHAIN - WHAT'S NEEDED

```
Payment Gateway
      ↓
[Payment Complete]
      ↓
Send Webhook
      ↓
┌─────────────────────────────────────────┐
│ Step 1: RECEIVE & VALIDATE WEBHOOK     │
├─────────────────────────────────────────┤
│ POST /api/webhooks/razorpay             │
│                                         │
│ 1. Extract signature from headers       │
│ 2. Reconstruct payload string           │
│ 3. Calculate HMAC-SHA256(payload, secret)
│ 4. Compare with received signature      │
│ ❌ CURRENTLY: No verification           │
└─────────────────────────────────────────┘
      ↓
┌─────────────────────────────────────────┐
│ Step 2: PARSE WEBHOOK DATA             │
├─────────────────────────────────────────┤
│ {                                       │
│   "event": "payment.authorized",        │
│   "payment": {                          │
│     "entity": {                         │
│       "id": "pay_1234567890",           │
│       "order_id": "order_1234567890",   │
│       "status": "captured"              │
│     }                                   │
│   }                                     │
│ }                                       │
│ ❌ CURRENTLY: Parser stub only          │
└─────────────────────────────────────────┘
      ↓
┌─────────────────────────────────────────┐
│ Step 3: UPDATE DATABASE                 │
├─────────────────────────────────────────┤
│ UPDATE bookings                         │
│ SET status = 'confirmed',               │
│     razorpay_payment_id = 'pay_...',    │
│     payment_verified_at = NOW()         │
│ WHERE razorpay_order_id = 'order_...'  │
│                                         │
│ ❌ CURRENTLY: No database update        │
└─────────────────────────────────────────┘
      ↓
┌─────────────────────────────────────────┐
│ Step 4: SEND CONFIRMATION EMAIL         │
├─────────────────────────────────────────┤
│ Email: {email}                          │
│ Subject: "Booking Confirmed - #BK-..."  │
│ Body:                                   │
│ - Booking details                       │
│ - Invoice/receipt                       │
│ - QR code                               │
│ - Cancellation policy                   │
│                                         │
│ ❌ CURRENTLY: No email service          │
└─────────────────────────────────────────┘
      ↓
✅ Booking confirmed and guest notified
   (Ready for check-in)
```

---

## ADMIN DASHBOARD - CURRENT CAPABILITIES

```
┌─────────────────────────────────────────────────────────┐
│           ADMIN DASHBOARD (/admin)                      │
├─────────────────────────────────────────────────────────┤
│ Metrics (Read-Only):                                    │
│ • Total Bookings: [COUNT]                              │
│ • Total Rooms: [COUNT]                                 │
│ • Total Customers: [COUNT]                             │
│ • Total Revenue: [SUM]                                 │
│                                                         │
│ Booking Table:                                          │
│ • Show: ID, Guest, Room, Dates, Amount, Status        │
│ • Source: /lib/data.ts (mock)                          │
│ ❌ Not connected to database                           │
│ ❌ No real-time updates                               │
│ ❌ No filtering/search                                │
│ ❌ No pagination                                       │
│                                                         │
│ Actions Available: NONE                                │
│ • ❌ View booking details                              │
│ • ❌ Modify booking                                    │
│ • ❌ Cancel booking                                    │
│ • ❌ Send message to guest                            │
│ • ❌ Process refund                                   │
│ • ❌ Mark as checked-in                               │
│ • ❌ View payment details                              │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│       ADMIN ROOMS PAGE (/admin/rooms)                  │
├─────────────────────────────────────────────────────────┤
│ Display (Read-Only):                                    │
│ • Room images                                           │
│ • Room details (name, category, description)           │
│ • Price per night                                       │
│ • Available rooms count                                │
│                                                         │
│ Actions Available: NONE                                │
│ • ❌ Edit room details                                 │
│ • ❌ Update pricing                                    │
│ • ❌ Manage availability calendar                      │
│ • ❌ Upload/change images                              │
│ • ❌ View booking history                              │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│    ADMIN CUSTOMERS PAGE (/admin/customers)             │
├─────────────────────────────────────────────────────────┤
│ Display (Read-Only):                                    │
│ • Customer name, email, phone                          │
│ • Number of stays                                       │
│ • Lifetime value                                        │
│                                                         │
│ Actions Available: NONE                                │
│ • ❌ View customer details                             │
│ • ❌ Send message                                      │
│ • ❌ Update contact info                               │
│ • ❌ View booking history                              │
│ • ❌ Apply loyalty discounts                           │
│ • ❌ Mark as VIP                                       │
└─────────────────────────────────────────────────────────┘

Data Source: All from /lib/data.ts
Result: Dashboard shows mock data, doesn't reflect real bookings
```

---

## SUMMARY TABLE

| Aspect | Status | Impact | Priority |
|--------|--------|--------|----------|
| **Data Persistence** | ❌ None | All bookings lost | CRITICAL |
| **Payment Verification** | ❌ Stubbed | Bookings never confirmed | CRITICAL |
| **Email Confirmation** | ❌ Missing | Poor customer experience | HIGH |
| **Admin Dashboard** | ⚠️ Mock data | Operations can't work | HIGH |
| **Availability Check** | ⚠️ In-memory | Race conditions possible | HIGH |
| **Customer Linking** | ❌ Not done | No loyalty tracking | MEDIUM |
| **Refund Processing** | ❌ Missing | Can't handle cancellations | MEDIUM |
| **Payment Security** | ❌ None | Data at risk | MEDIUM |
| **Booking Modification** | ❌ Missing | Guests stuck | MEDIUM |
| **Reporting** | ❌ None | No business insights | LOW |

