# Implementation Roadmap - Hotel Booking System

## Priority 1: CRITICAL (Must-Have for Functionality)

### 1.1 Database Connectivity
**Effort:** 2-3 hours | **Risk:** Low | **Impact:** HIGH

**What to do:**
- [ ] Create Supabase client in `lib/supabase.ts` using service_role key for server-side operations
- [ ] Test connection with a simple query
- [ ] Verify RLS policies allow service_role operations

**Files to modify:**
- `lib/supabase.ts` - Add admin client
- `.env.local` - Ensure `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` set

**Quick check:**
```bash
# After setup, run this to verify connection works:
node -e "const supabase = require('./lib/supabase').supabaseAdmin; 
         supabase.from('rooms').select().then(r => console.log(r))"
```

### 1.2 Save Bookings to Database
**Effort:** 3-4 hours | **Risk:** Low | **Impact:** CRITICAL

**What to do:**
- [ ] Modify `/api/payment/create-order/route.ts` to insert booking after validating payment order
- [ ] Save all form data to `bookings` table
- [ ] Create `customers` record if email not exists
- [ ] Link customer to booking
- [ ] Return booking ID from database (not just generated)

**Code outline:**
```typescript
// In /api/payment/create-order/route.ts
import { supabaseAdmin } from '@/lib/supabase';

const bookingId = `BK-${Date.now().toString().slice(-8)}`;

// Create customer if doesn't exist
const { data: customer } = await supabaseAdmin
  .from('customers')
  .upsert({ email, name: guestName, phone }, { onConflict: 'email' })
  .select()
  .single();

// Save booking
const { data: booking, error } = await supabaseAdmin
  .from('bookings')
  .insert([{
    id: bookingId,
    room_id: roomId,
    customer_id: customer.id,
    guest_name: guestName,
    email,
    phone,
    check_in: checkIn,
    check_out: checkOut,
    nights,
    amount,
    status: 'pending',
    payment_method: paymentMethod,
    requests
  }])
  .select()
  .single();

// Then create payment order
const order = await createPaymentOrder(...);

return Response.json({
  bookingId: booking.id,
  ...order
});
```

**Test:**
- [ ] Submit a booking form
- [ ] Check Supabase `bookings` table for new record
- [ ] Verify customer was created

### 1.3 Verify Booking Before Confirmation
**Effort:** 2-3 hours | **Risk:** Low | **Impact:** HIGH

**What to do:**
- [ ] Modify `/app/booking/confirmation/page.tsx` to fetch booking from database
- [ ] Display full details from database (not URL params)
- [ ] Handle booking not found scenario
- [ ] Show payment verification status

**Code outline:**
```typescript
// In /app/booking/confirmation/page.tsx
import { supabase } from '@/lib/supabase';

export default async function ConfirmationPage({
  searchParams
}: {
  searchParams: Promise<{ bookingId?: string }>;
}) {
  const { bookingId } = await searchParams;
  
  if (!bookingId) {
    redirect('/booking');
  }

  // Fetch from database
  const { data: booking, error } = await supabase
    .from('bookings')
    .select(`
      *,
      rooms:room_id (name, price)
    `)
    .eq('id', bookingId)
    .single();

  if (error || !booking) {
    return <ErrorComponent />;
  }

  const statusMessage = booking.status === 'confirmed' 
    ? 'Your payment is confirmed!'
    : 'We\'re verifying your payment...';

  return (
    <section>
      <h1>{statusMessage}</h1>
      <div>
        <p>Booking ID: {booking.id}</p>
        <p>Room: {booking.rooms.name}</p>
        <p>Check-in: {booking.check_in}</p>
        <p>Check-out: {booking.check_out}</p>
        <p>Amount: {formatCurrency(booking.amount)}</p>
        <p>Status: {booking.status.toUpperCase()}</p>
      </div>
    </section>
  );
}
```

**Test:**
- [ ] Submit booking, note the booking ID
- [ ] Navigate to confirmation page
- [ ] Verify all details match what you entered
- [ ] Manually change status in Supabase to "confirmed", reload page
- [ ] Try accessing with fake booking ID, should show error

---

## Priority 2: HIGH (Payment Verification)

### 2.1 Razorpay Webhook Handler
**Effort:** 4-5 hours | **Risk:** Medium | **Impact:** CRITICAL

**What to do:**
- [ ] Create `/api/webhooks/razorpay/route.ts`
- [ ] Verify webhook signature using HMAC-SHA256
- [ ] Update booking status to "confirmed" on successful payment
- [ ] Handle payment failures
- [ ] Log all webhooks for debugging

**Code outline:**
```typescript
// /api/webhooks/razorpay/route.ts
import crypto from 'crypto';
import { NextRequest, NextResponse } from 'next/server';
import { supabaseAdmin } from '@/lib/supabase';

export async function POST(request: NextRequest) {
  try {
    const body = await request.text();
    const signature = request.headers.get('x-razorpay-signature');
    
    if (!signature) {
      return NextResponse.json(
        { error: 'Missing signature' },
        { status: 400 }
      );
    }

    // Verify signature
    const secret = process.env.RAZORPAY_KEY_SECRET!;
    const expectedSignature = crypto
      .createHmac('sha256', secret)
      .update(body)
      .digest('hex');

    if (signature !== expectedSignature) {
      console.error('Invalid signature');
      return NextResponse.json(
        { error: 'Invalid signature' },
        { status: 403 }
      );
    }

    const event = JSON.parse(body);
    const { event: eventType, payload } = event;

    if (eventType === 'payment.authorized' || eventType === 'payment.captured') {
      const { order_id, id: payment_id } = payload.payment.entity;

      // Update booking
      const { error } = await supabaseAdmin
        .from('bookings')
        .update({
          status: 'confirmed',
          razorpay_payment_id: payment_id,
          payment_verified_at: new Date().toISOString()
        })
        .eq('razorpay_order_id', order_id);

      if (error) {
        console.error('Database update error:', error);
      } else {
        console.log(`Booking confirmed: ${order_id}`);
        // TODO: Send confirmation email
      }
    }

    return NextResponse.json({ status: 'ok' });
  } catch (error) {
    console.error('Webhook error:', error);
    return NextResponse.json(
      { error: 'Webhook processing failed' },
      { status: 500 }
    );
  }
}
```

**Setup:**
- [ ] Go to Razorpay dashboard
- [ ] Add webhook URL: `https://yourdomain.com/api/webhooks/razorpay`
- [ ] Set webhook events: `payment.authorized`, `payment.captured`, `payment.failed`
- [ ] Get webhook signing secret and add to `.env.local` as `RAZORPAY_WEBHOOK_SECRET`

**Test (without real payment):**
```bash
# Use Razorpay test webhook tool or curl:
curl -X POST http://localhost:3000/api/webhooks/razorpay \
  -H "Content-Type: application/json" \
  -H "x-razorpay-signature: <signature>" \
  -d '{
    "event": "payment.authorized",
    "payload": {
      "payment": {
        "entity": {
          "id": "pay_test_123",
          "order_id": "order_test_123",
          "status": "captured"
        }
      }
    }
  }'
```

### 2.2 Stripe Webhook Handler
**Effort:** 4-5 hours | **Risk:** Medium | **Impact:** HIGH

**What to do:**
- [ ] Create `/api/webhooks/stripe/route.ts`
- [ ] Verify webhook signature using Stripe signing secret
- [ ] Listen for `payment_intent.succeeded` event
- [ ] Update booking status

**Code outline:**
```typescript
// /api/webhooks/stripe/route.ts
import Stripe from 'stripe';
import { NextRequest, NextResponse } from 'next/server';
import { supabaseAdmin } from '@/lib/supabase';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

export async function POST(request: NextRequest) {
  const sig = request.headers.get('stripe-signature')!;
  const body = await request.text();

  let event: Stripe.Event;

  try {
    event = stripe.webhooks.constructEvent(
      body,
      sig,
      process.env.STRIPE_WEBHOOK_SECRET!
    );
  } catch (error) {
    console.error('Webhook signature verification failed', error);
    return NextResponse.json({ error: 'Invalid signature' }, { status: 400 });
  }

  if (event.type === 'payment_intent.succeeded') {
    const paymentIntent = event.data.object as Stripe.PaymentIntent;
    const bookingId = paymentIntent.metadata?.bookingId;

    if (bookingId) {
      const { error } = await supabaseAdmin
        .from('bookings')
        .update({
          status: 'confirmed',
          stripe_payment_intent_id: paymentIntent.id,
          payment_verified_at: new Date().toISOString()
        })
        .eq('id', bookingId);

      if (error) {
        console.error('Update error:', error);
      }
    }
  }

  return NextResponse.json({ received: true });
}
```

### 2.3 PayPal Webhook Handler
**Effort:** 4-5 hours | **Risk:** Medium | **Impact:** HIGH

**What to do:**
- [ ] Create `/api/webhooks/paypal/route.ts`
- [ ] Verify webhook signature with PayPal
- [ ] Listen for order completion events
- [ ] Update booking status

[Similar pattern to Stripe webhook]

---

## Priority 3: HIGH (User Experience)

### 3.1 Email Confirmation
**Effort:** 3-4 hours | **Risk:** Low | **Impact:** HIGH

**What to do:**
- [ ] Choose email service (Resend, SendGrid, AWS SES)
- [ ] Create email template
- [ ] Send email after webhook confirms payment
- [ ] Include booking details, QR code, cancellation link

**Recommended:** Use Resend (free tier, simple API)

```bash
npm install resend
```

**Usage:**
```typescript
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

await resend.emails.send({
  from: 'bookings@elysian.com',
  to: booking.email,
  subject: `Booking Confirmed - Reference #${booking.id}`,
  html: `
    <h1>Booking Confirmed!</h1>
    <p>Guest: ${booking.guest_name}</p>
    <p>Room: ${room.name}</p>
    <p>Check-in: ${booking.check_in}</p>
    <p>Check-out: ${booking.check_out}</p>
    <p>Total: ₹${booking.amount}</p>
  `
});
```

### 3.2 Guest Portal - My Bookings
**Effort:** 5-6 hours | **Risk:** Low | **Impact:** HIGH

**What to do:**
- [ ] Create `/bookings/[id]/page.tsx` route
- [ ] Fetch booking from database using ID
- [ ] Display full booking details
- [ ] Add "Modify" button (show date/room options)
- [ ] Add "Cancel" button with refund policy
- [ ] Add "Download Invoice" button
- [ ] Send email with booking link

**Route structure:**
```
/bookings/[id]
  - Show full booking details
  - Payment status
  - Cancellation policy
  - Modify/cancel buttons
```

### 3.3 Admin: Booking Detail Page
**Effort:** 4-5 hours | **Risk:** Low | **Impact:** HIGH

**What to do:**
- [ ] Create `/admin/bookings/[id]/page.tsx`
- [ ] Show complete booking + payment info
- [ ] Add action buttons:
  - Confirm booking manually
  - Cancel booking
  - Send message to guest
  - Process refund
  - Mark as checked-in

---

## Priority 4: MEDIUM (Admin Operations)

### 4.1 Booking Management Dashboard
**Effort:** 6-8 hours | **Risk:** Low | **Impact:** MEDIUM

**What to do:**
- [ ] Create `/admin/bookings` page with table
- [ ] Connect to database (not mock data)
- [ ] Add filters: status, date range, payment method
- [ ] Add search: booking ID, guest name, email
- [ ] Add pagination
- [ ] Show real-time updates
- [ ] Click row to view details

### 4.2 Availability Calendar
**Effort:** 5-6 hours | **Risk:** Medium | **Impact:** MEDIUM

**What to do:**
- [ ] Create calendar view for each room
- [ ] Show booked dates in red
- [ ] Show available dates in green
- [ ] Add ability to block dates (maintenance)
- [ ] Show overbooking warnings

### 4.3 Revenue Analytics
**Effort:** 4-5 hours | **Risk:** Low | **Impact:** MEDIUM

**What to do:**
- [ ] Query database for revenue metrics
- [ ] Daily/weekly/monthly revenue
- [ ] Revenue by room type
- [ ] Occupancy rate
- [ ] Average booking value
- [ ] Payment method breakdown

---

## Priority 5: MEDIUM (Business Logic)

### 5.1 Booking Expiration
**Effort:** 3-4 hours | **Risk:** Medium | **Impact:** MEDIUM

**What to do:**
- [ ] Create cron job (use Vercel cron)
- [ ] Query pending bookings older than 2 hours
- [ ] Update status to "cancelled"
- [ ] Release room inventory
- [ ] Log expired bookings

```typescript
// /api/cron/expire-pending-bookings/route.ts
export async function GET(request: Request) {
  if (request.headers.get('authorization') !== `Bearer ${process.env.CRON_SECRET}`) {
    return Response.json({ error: 'Unauthorized' }, { status: 401 });
  }

  const twoHoursAgo = new Date(Date.now() - 2 * 60 * 60 * 1000);

  const { error } = await supabaseAdmin
    .from('bookings')
    .update({ status: 'cancelled' })
    .eq('status', 'pending')
    .lt('created_at', twoHoursAgo.toISOString());

  return Response.json({ expired: true });
}
```

### 5.2 Cancellation & Refunds
**Effort:** 5-6 hours | **Risk:** High | **Impact:** MEDIUM

**What to do:**
- [ ] Implement refund logic based on cancellation policy
- [ ] Call payment gateway refund API
- [ ] Update booking status to "cancelled"
- [ ] Send refund confirmation email
- [ ] Update inventory

### 5.3 Deposit vs. Full Payment
**Effort:** 4-5 hours | **Risk:** Medium | **Impact:** MEDIUM

**What to do:**
- [ ] Add booking type field (deposit/full)
- [ ] Calculate deposit (e.g., 25% of total)
- [ ] Show payment breakdown on form
- [ ] Handle partial payments
- [ ] Send second payment request before check-in

---

## IMPLEMENTATION CHECKLIST

### Week 1: Get to Functional Baseline
- [ ] **1.1** Database connectivity (2-3h)
- [ ] **1.2** Save bookings to database (3-4h)
- [ ] **1.3** Verify booking before confirmation (2-3h)
- [ ] **2.1** Razorpay webhook (4-5h)
- [ ] Testing & debugging (3-4h)

**Milestone:** Bookings saved to database and verified on webhook

### Week 2: Multi-Gateway Support
- [ ] **2.2** Stripe webhook (4-5h)
- [ ] **2.3** PayPal webhook (4-5h)
- [ ] **3.1** Email confirmation (3-4h)
- [ ] Testing & debugging (3-4h)

**Milestone:** Multi-gateway payment verification working

### Week 3: User Experience
- [ ] **3.2** Guest portal (5-6h)
- [ ] **3.3** Admin booking detail page (4-5h)
- [ ] Testing & debugging (2-3h)

**Milestone:** Guests can view/manage bookings, admins can see details

### Week 4: Admin Operations
- [ ] **4.1** Booking management dashboard (6-8h)
- [ ] **4.2** Availability calendar (5-6h)
- [ ] **4.3** Revenue analytics (4-5h)

**Milestone:** Fully functional admin panel

### Week 5: Polish & Features
- [ ] **5.1** Booking expiration (3-4h)
- [ ] **5.2** Cancellations & refunds (5-6h)
- [ ] **5.3** Deposit vs. full payment (4-5h)
- [ ] Security audit & fixes

**Milestone:** Production-ready booking system

---

## TOTAL EFFORT ESTIMATE
- **Phase 1-2 (Functional):** 40-50 hours
- **Phase 3-5 (Full-featured):** 60-80 hours
- **Total:** 100-130 hours (~2-3 weeks full-time development)

---

## TESTING CHECKLIST

### End-to-End Testing
- [ ] User can submit booking form
- [ ] Booking appears in database immediately
- [ ] Payment order created with gateway
- [ ] Webhook received and verified
- [ ] Booking status changes to "confirmed"
- [ ] Confirmation email received
- [ ] Guest can view booking in portal
- [ ] Admin can see booking in dashboard
- [ ] Admin can cancel booking and process refund
- [ ] Guest receives cancellation email

### Security Testing
- [ ] Webhook signature verified (can't spoof payment)
- [ ] Booking ID validation (can't access others' bookings)
- [ ] Payment gateway credentials not exposed
- [ ] Rate limiting on API routes
- [ ] XSS protection in forms
- [ ] CSRF token on state-changing operations

### Load Testing
- [ ] Handle 10 concurrent bookings
- [ ] Handle 1000 queries/minute on availability
- [ ] Webhook timeout handling
- [ ] Database connection pooling

---

## NEXT IMMEDIATE STEPS

**TODAY (1-2 hours):**
1. Set up Supabase client in `lib/supabase.ts`
2. Test database connection
3. Ensure `SUPABASE_SERVICE_ROLE_KEY` in env

**TOMORROW (4-5 hours):**
1. Modify `/api/payment/create-order` to save booking
2. Modify `/booking/confirmation` to fetch from database
3. Test full booking flow

**THIS WEEK (8-10 hours):**
1. Create Razorpay webhook handler
2. Configure webhook in Razorpay dashboard
3. Test webhook with mock payment

That's your 1-2-3 punch to get from "demo" to "functional"! 🚀
