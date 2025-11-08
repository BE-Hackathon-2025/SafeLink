# OTP Code Verification Setup Guide

## ✅ What's Implemented

Your app now uses **5-digit OTP (One-Time Password) codes** for email verification instead of links:

- ✅ 5-digit code input UI with auto-advance
- ✅ OTP code sent to user's email after signup
- ✅ Code verification via Supabase
- ✅ Resend code functionality
- ✅ Clear error messages for invalid/expired codes

## 🔧 Required: Supabase Configuration

### 1. Enable Email OTP in Supabase

**Important:** Supabase needs to be configured to send OTP codes instead of verification links.

#### Option A: Use OTP Endpoint (Recommended)
The app now uses the `/auth/v1/otp` endpoint which sends OTP codes automatically.

#### Option B: Configure Email Template
1. Go to **Supabase Dashboard** → **Authentication** → **Email Templates**
2. Edit the **"Confirm signup"** template
3. Update the template to include the OTP code
4. Use the template variable: `{{ .Token }}` or `{{ .TokenHash }}`

### 2. Enable Email Confirmation

1. Go to **Authentication** → **Settings**
2. Enable **"Confirm email"**
3. Make sure **Email** provider is enabled in **Providers**

### 3. Configure OTP Settings (If Available)

1. Go to **Authentication** → **Settings**
2. Look for **OTP settings** or **Code settings**
3. Set code length to **5 digits** (if configurable)
4. Set expiration time (default is usually 1 hour)

## 📱 How It Works

### Sign Up Flow:
1. User enters name, email, password
2. User taps "Create Account"
3. **Supabase sends 5-digit OTP code to email**
4. User sees EmailVerificationView
5. User enters the 5-digit code from email
6. User taps "Verify Code"
7. Email is verified
8. User can now sign in

### Code Input Features:
- ✅ 5 separate input fields (one for each digit)
- ✅ Auto-advance to next field when typing
- ✅ Auto-focus first field on appear
- ✅ Only accepts numbers
- ✅ Clear visual feedback
- ✅ Verify button disabled until all 5 digits entered

## 🎨 User Experience

### EmailVerificationView Shows:
1. **Icon**: Envelope icon
2. **Title**: "Verify Your Email"
3. **Email Address**: User's email
4. **Instructions**: "Check your inbox and enter the code"
5. **5-Digit Code Input**: Auto-focusing input fields
6. **Verify Button**: Enabled when code is complete
7. **Resend Code Button**: To request a new code

### Code Input UI:
- 5 individual text fields
- Each field accepts one digit (0-9)
- Auto-advances to next field
- Visual focus indicator
- Rounded corners, modern design

## 🔒 Security

- ✅ Codes expire after a set time (usually 1 hour)
- ✅ Only valid codes can verify email
- ✅ Invalid codes show clear error messages
- ✅ Codes are single-use
- ✅ Rate limiting on code requests

## 🚨 Troubleshooting

### "Code not received"
- ✅ Check spam folder
- ✅ Verify email address is correct
- ✅ Use "Resend Verification Code" button
- ✅ Check Supabase email settings
- ✅ Verify email provider is enabled

### "Invalid code" or "Expired code"
- ✅ Request a new code using "Resend" button
- ✅ Make sure you're entering the latest code
- ✅ Codes expire after 1 hour (default)
- ✅ Check if you copied the code correctly

### "Code verification failed"
- ✅ Verify Supabase OTP endpoint is working
- ✅ Check network connection
- ✅ Verify Supabase configuration
- ✅ Check Supabase logs for errors

## 📝 Testing Checklist

- [ ] Sign up with new email
- [ ] Check email for 5-digit code
- [ ] Enter code in app
- [ ] Verify code works
- [ ] Test resend code functionality
- [ ] Test invalid code (should show error)
- [ ] Test expired code (should show error)
- [ ] Verify user can sign in after verification

## ⚙️ Code Implementation

### OTP Code Input Component

```swift
OTPCodeInputView(code: $verificationCode, numberOfDigits: 5)
```

### Send OTP Code

```swift
authService.sendVerificationCode(email: email) { result in
    // Handle result
}
```

### Verify OTP Code

```swift
authService.verifyEmailWithCode(email: email, code: code) { result in
    // Handle result
}
```

## 🔄 Migration from Link to Code

The app now uses OTP codes instead of verification links:

**Before:**
- User clicks verification link in email
- Redirects to verification page
- Email verified

**Now:**
- User receives 5-digit code in email
- User enters code in app
- Email verified

## 📧 Email Template

Your Supabase email template should include:
- The 5-digit verification code
- Instructions to enter the code in the app
- Code expiration time
- Support information

Example email template:
```
Your verification code is: {{ .Token }}

Enter this code in the SafeLink app to verify your email address.

This code will expire in 1 hour.
```

## 🎯 Benefits

1. **Better UX**: No need to leave the app
2. **More Secure**: Codes expire quickly
3. **Mobile-Friendly**: Easy to enter on mobile
4. **No Links**: No Safari redirect issues
5. **Clear Feedback**: Users know exactly what to do

---

**Need Help?**
- Check Supabase logs for OTP errors
- Verify email templates are configured
- Test OTP endpoint manually
- Check Supabase documentation for OTP setup

