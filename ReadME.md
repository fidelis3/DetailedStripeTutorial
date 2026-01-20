
# Stripe Subscriptions Integration Guide

Learn how to integrate Stripe subscriptions into your Next.js app! This tutorial covers:

- Creating secure checkout sessions with Stripe
- Handling webhooks to keep your database in sync
- Giving users access to the Stripe Billing Portal to manage their subscriptions

## Prerequisites

- Node.js 18+ installed
- A Stripe account
- Basic knowledge of Next.js and React

## Setup

### 1. Install Dependencies

```bash
npm install stripe @stripe/stripe-js
```

### 2. Configure Environment Variables

```env
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
```

## Creating Checkout Sessions

### API Route for Checkout

```typescript
// app/api/checkout/route.ts
import { NextRequest, NextResponse } from 'next/server';
import Stripe from 'stripe';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
    apiVersion: '2023-10-16',
});

export async function POST(req: NextRequest) {
    const { priceId, userId } = await req.json();

    const session = await stripe.checkout.sessions.create({
        mode: 'subscription',
        payment_method_types: ['card'],
        line_items: [{ price: priceId, quantity: 1 }],
        success_url: `${process.env.NEXT_PUBLIC_URL}/success?session_id={CHECKOUT_SESSION_ID}`,
        cancel_url: `${process.env.NEXT_PUBLIC_URL}/pricing`,
        metadata: { userId },
    });

    return NextResponse.json({ url: session.url });
}
```

## Handling Webhooks

### Webhook Endpoint

```typescript
// app/api/webhooks/stripe/route.ts
import { NextRequest, NextResponse } from 'next/server';
import Stripe from 'stripe';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

export async function POST(req: NextRequest) {
    const body = await req.text();
    const signature = req.headers.get('stripe-signature')!;

    let event: Stripe.Event;

    try {
        event = stripe.webhooks.constructEvent(
            body,
            signature,
            process.env.STRIPE_WEBHOOK_SECRET!
        );
    } catch (err) {
        return NextResponse.json({ error: 'Webhook error' }, { status: 400 });
    }

    switch (event.type) {
        case 'checkout.session.completed':
            // Update user subscription status
            break;
        case 'customer.subscription.updated':
            // Handle subscription changes
            break;
        case 'customer.subscription.deleted':
            // Handle cancellations
            break;
    }

    return NextResponse.json({ received: true });
}
```

## Billing Portal Access

### API Route for Portal

```typescript
// app/api/portal/route.ts
import { NextRequest, NextResponse } from 'next/server';
import Stripe from 'stripe';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

export async function POST(req: NextRequest) {
    const { customerId } = await req.json();

    const session = await stripe.billingPortal.sessions.create({
        customer: customerId,
        return_url: `${process.env.NEXT_PUBLIC_URL}/dashboard`,
    });

    return NextResponse.json({ url: session.url });
}
```

## Next Steps

- Test with Stripe test mode
- Configure webhook endpoint in Stripe Dashboard
- Implement subscription status checks
- Add error handling and loading states
