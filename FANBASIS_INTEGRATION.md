# Fan Basis Integration Guide

## Overview

This guide explains how to integrate Fan Basis payments with your Ultimate Man app. When customers pay for relationship coaching on Fan Basis, they'll automatically get access to your app with a seamless account creation process.

## Integration Options

### Option 1: Webhook-Based Integration (Recommended)

This approach automatically creates accounts when payments are made on Fan Basis.

#### Setup Steps:

1. **Configure Fan Basis Webhooks**
   - Log into your Fan Basis dashboard
   - Go to Settings > Webhooks
   - Add webhook URL: `https://yourdomain.com/webhook`
   - Select events: `payment.completed`, `subscription.created`
   - Save webhook configuration

2. **Set Environment Variables**
   Add to your `.env` file:
   ```env
   VITE_FANBASIS_WEBHOOK_SECRET=your_webhook_secret_here
   ```

3. **Update Database Schema**
   Run the updated schema in `supabase-schema.sql` to add payment tracking fields.

4. **Test the Integration**
   - Make a test payment on Fan Basis
   - Check that the webhook creates an account
   - Verify welcome email is sent

#### How It Works:
1. Customer pays on Fan Basis
2. Fan Basis sends webhook to `/webhook` endpoint
3. App creates account with temporary password
4. Welcome email sent with login credentials
5. Customer can sign in immediately

### Option 2: Direct Link Integration

This approach provides a special landing page for Fan Basis customers.

#### Setup Steps:

1. **Create Fan Basis Landing Page**
   - Use the existing `/fanbasis` route
   - Customize the welcome message for paid customers

2. **Configure Fan Basis Post-Payment Redirect**
   - In Fan Basis settings, set post-payment redirect to:
   ```
   https://yourdomain.com/fanbasis?email={customer_email}&name={customer_name}&amount={payment_amount}
   ```

3. **Manual Account Creation**
   - Customers click "Create Account" on the landing page
   - They fill out the signup form
   - You can verify their payment status manually

## Implementation Details

### Files Created/Modified:

1. **`src/services/fanbasis.ts`** - Fan Basis integration service
2. **`src/pages/Webhook.tsx`** - Webhook endpoint handler
3. **`src/pages/FanBasisLanding.tsx`** - Special landing page for Fan Basis customers
4. **`supabase-schema.sql`** - Updated database schema with payment fields
5. **`src/pages/Auth.tsx`** - Enhanced to handle Fan Basis customers

### Database Changes:

Added to `users` table:
- `fanbasis_customer_id` - Links to Fan Basis customer
- `payment_status` - Active/inactive/cancelled
- `payment_amount` - Amount paid
- `payment_currency` - Payment currency
- `payment_date` - When payment was made

### Email Templates:

The system sends welcome emails with:
- Temporary password
- Login instructions
- App features overview
- Support contact information

## Fan Basis Configuration

### Webhook Setup:

1. **Webhook URL**: `https://yourdomain.com/webhook`
2. **Events to Listen For**:
   - `payment.completed` - One-time payments
   - `subscription.created` - Recurring subscriptions
   - `subscription.updated` - Subscription changes

3. **Webhook Data Format**:
   ```json
   {
     "event": "payment.completed",
     "data": {
       "id": "payment_123",
       "amount": 99.99,
       "currency": "USD",
       "customer": {
         "email": "customer@example.com",
         "name": "John Doe"
       },
       "metadata": {
         "username": "johndoe",
         "first_name": "John",
         "last_name": "Doe"
       },
       "created_at": "2024-01-01T00:00:00Z"
     }
   }
   ```

### Post-Payment Redirect:

Set redirect URL to:
```
https://yourdomain.com/fanbasis?email={customer_email}&name={customer_name}&amount={payment_amount}
```

## Customer Journey

### Webhook Integration:
1. Customer pays on Fan Basis
2. Account automatically created
3. Welcome email sent with credentials
4. Customer signs in and starts using app

### Direct Link Integration:
1. Customer pays on Fan Basis
2. Redirected to special landing page
3. Customer creates account manually
4. Account linked to Fan Basis payment

## Security Considerations

1. **Webhook Verification**: Always verify webhook signatures
2. **Temporary Passwords**: Generate secure random passwords
3. **Email Security**: Use secure email delivery
4. **Data Protection**: Follow GDPR/privacy regulations

## Testing

### Test Webhook Integration:
1. Use Fan Basis test mode
2. Make test payment
3. Verify account creation
4. Check welcome email
5. Test sign-in with temporary password

### Test Direct Link:
1. Simulate post-payment redirect
2. Test account creation flow
3. Verify payment status tracking

## Troubleshooting

### Common Issues:

1. **Webhook Not Receiving Data**
   - Check webhook URL is correct
   - Verify webhook is enabled in Fan Basis
   - Check server logs for errors

2. **Account Creation Fails**
   - Verify database schema is updated
   - Check Supabase permissions
   - Review error logs

3. **Welcome Email Not Sent**
   - Check email configuration
   - Verify email templates
   - Test email delivery

4. **Payment Status Not Updated**
   - Check webhook data format
   - Verify database fields
   - Review payment tracking logic

## Support

For technical support:
1. Check server logs for errors
2. Verify Fan Basis webhook configuration
3. Test with Fan Basis sandbox mode
4. Contact support with specific error messages

## Next Steps

1. **Deploy the integration**
2. **Test with real payments**
3. **Monitor webhook reliability**
4. **Set up payment status tracking**
5. **Implement subscription management**
6. **Add payment analytics**

## Cost Considerations

- **Webhook Processing**: Minimal cost
- **Email Delivery**: Depends on volume
- **Database Storage**: Minimal additional cost
- **Fan Basis Fees**: Standard payment processing fees

## Legal Considerations

1. **Terms of Service**: Update to include Fan Basis integration
2. **Privacy Policy**: Include payment data handling
3. **Data Retention**: Define payment data retention policy
4. **GDPR Compliance**: Ensure customer data rights 