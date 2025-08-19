# Supabase Email Confirmation Setup Guide

## Overview
This guide explains how to configure email confirmation templates in your Supabase project for the Ultimate Man app.

## Email Template Configuration

### 1. Access Supabase Dashboard
1. Go to your Supabase project dashboard
2. Navigate to **Authentication** > **Email Templates**

### 2. Configure Sign-up Email Template

#### Template Settings:
- **Subject**: `Welcome to Ultimate Man - Confirm Your Email`
- **From Email**: `noreply@yourdomain.com` (or your configured sender)
- **From Name**: `Ultimate Man Brotherhood`

#### Email Content Template:
```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Confirm Your Email - Ultimate Man</title>
    <style>
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            line-height: 1.6;
            color: #333;
            max-width: 600px;
            margin: 0 auto;
            padding: 20px;
            background-color: #f8f9fa;
        }
        .container {
            background: white;
            border-radius: 12px;
            padding: 40px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }
        .logo {
            text-align: center;
            margin-bottom: 30px;
        }
        .logo-circle {
            display: inline-block;
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, #c0c0c0, #ffffff);
            border-radius: 50%;
            position: relative;
            border: 2px solid #e0e0e0;
        }
        .logo-inner {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 40px;
            height: 40px;
            background: linear-gradient(135deg, #c0c0c0, #ffffff);
            border-radius: 50%;
        }
        .logo-dot {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 20px;
            height: 20px;
            background: #000;
            border-radius: 50%;
        }
        h1 {
            color: #1a1a1a;
            text-align: center;
            margin-bottom: 10px;
            font-size: 28px;
            font-weight: bold;
        }
        .subtitle {
            text-align: center;
            color: #666;
            margin-bottom: 30px;
            font-size: 16px;
        }
        .message {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 8px;
            margin: 20px 0;
            border-left: 4px solid #c0c0c0;
        }
        .cta-button {
            display: inline-block;
            background: linear-gradient(135deg, #c0c0c0, #ffffff);
            color: #1a1a1a;
            padding: 15px 30px;
            text-decoration: none;
            border-radius: 8px;
            font-weight: bold;
            text-align: center;
            margin: 20px 0;
            border: 2px solid #e0e0e0;
            transition: all 0.3s ease;
        }
        .cta-button:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
        }
        .footer {
            margin-top: 40px;
            padding-top: 20px;
            border-top: 1px solid #e0e0e0;
            text-align: center;
            color: #666;
            font-size: 14px;
        }
        .warning {
            background: #fff3cd;
            border: 1px solid #ffeaa7;
            color: #856404;
            padding: 15px;
            border-radius: 8px;
            margin: 20px 0;
            font-size: 14px;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="logo">
            <div class="logo-circle">
                <div class="logo-inner">
                    <div class="logo-dot"></div>
                </div>
            </div>
        </div>
        
        <h1>ULTIMATE MAN</h1>
        <p class="subtitle">Welcome to the Brotherhood</p>
        
        <div class="message">
            <p>Hey Brother,</p>
            <p>Welcome to Ultimate Man! You've taken the first step towards your transformation journey. To complete your registration and join the brotherhood, please confirm your email address.</p>
        </div>
        
        <div style="text-align: center;">
            <a href="{{ .ConfirmationURL }}" class="cta-button">
                Confirm Your Email
            </a>
        </div>
        
        <div class="warning">
            <strong>Important:</strong> This confirmation link will expire in 24 hours. If you didn't create an account, you can safely ignore this email.
        </div>
        
        <div class="footer">
            <p>This is your journey to becoming the Ultimate Man.</p>
            <p>If you have any questions, reach out to our support team.</p>
        </div>
    </div>
</body>
</html>
```

### 3. Configure Email Settings

#### SMTP Configuration (Optional but Recommended):
1. Go to **Authentication** > **Email Templates**
2. Click on **SMTP Settings**
3. Configure your SMTP provider (SendGrid, Mailgun, etc.)
4. Set up domain verification

#### Email Confirmation Settings:
1. Go to **Authentication** > **Settings**
2. Enable **Enable email confirmations**
3. Set **Secure email change** to enabled
4. Configure **Site URL** to your app's domain

### 4. Environment Variables

Make sure your `.env` file includes:
```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
```

### 5. Testing the Email Flow

1. **Test Sign-up**: Create a new account and check if confirmation email is sent
2. **Test Email Link**: Click the confirmation link in the email
3. **Test Resend**: Use the resend functionality on the confirmation page
4. **Test Expired Links**: Wait for link expiration and test error handling

### 6. Customization Options

#### Email Template Variables Available:
- `{{ .ConfirmationURL }}` - The confirmation link
- `{{ .Email }}` - User's email address
- `{{ .TokenHash }}` - Token hash for verification
- `{{ .Token }}` - Raw token (if needed)

#### Styling Customization:
- Modify the CSS in the template to match your brand
- Add your logo or custom graphics
- Adjust colors, fonts, and spacing
- Test on different email clients

### 7. Troubleshooting

#### Common Issues:
1. **Emails not sending**: Check SMTP configuration and domain verification
2. **Links not working**: Verify Site URL in Supabase settings
3. **Template not updating**: Clear browser cache and wait a few minutes
4. **Spam folder**: Add SPF/DKIM records to improve deliverability

#### Debug Steps:
1. Check Supabase logs in the dashboard
2. Verify email template syntax
3. Test with different email providers
4. Check browser console for errors

### 8. Security Considerations

1. **Token Expiration**: Default is 24 hours, adjust as needed
2. **Rate Limiting**: Supabase provides built-in rate limiting
3. **Domain Verification**: Always verify your sending domain
4. **HTTPS**: Ensure all confirmation links use HTTPS

## Next Steps

After configuring the email templates:

1. Test the complete sign-up flow
2. Monitor email delivery rates
3. Gather user feedback on email experience
4. Consider A/B testing different email templates
5. Set up email analytics if needed

## Support

If you encounter issues:
1. Check Supabase documentation
2. Review email provider logs
3. Test with different email addresses
4. Contact Supabase support if needed 