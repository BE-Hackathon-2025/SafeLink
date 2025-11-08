# Email Verification Guide

## Problem: Safari Can't Connect to Server

When you click the verification link in your email, Safari might show "Can't connect to server" error. **Don't worry!** Your email is still being verified by Supabase. The error just means the redirect URL isn't configured.

## ✅ Solution: Use Manual Verification in the App

### Method 1: Paste the Full URL (Easiest)

1. **Open your email** with the verification link
2. **Long-press the verification link** and select "Copy"
3. **Go back to the app**
4. **Tap "Verify Manually"**
5. **Paste the full URL** in the text field
6. **Tap "Verify from URL"**

The app will automatically extract the token and verify your email!

### Method 2: Extract Token Manually

1. **Open your email** with the verification link
2. **Long-press the link** and copy it
3. **Look for `token=` or `token_hash=` in the URL**
4. **Copy the token value** (the long string after `token=`)
5. **In the app**, tap "Verify Manually"
6. **Paste the token** in the "Enter Token" field
7. **Tap "Verify Token"**

### Method 3: Just Try Signing In

Even if Safari shows an error, Supabase still verifies your email when you click the link!

1. **Click the verification link** in your email (even if Safari shows error)
2. **Go back to the app**
3. **Tap "I've Verified My Email"**
4. **Try signing in** - it should work now!

## 🔧 Fix the Redirect URL (Optional - For Better UX)

To prevent the Safari error in the future, configure a redirect URL in Supabase:

### Step 1: Configure Redirect URL in Supabase

1. Go to **Supabase Dashboard** → **Authentication** → **URL Configuration**
2. Under **Redirect URLs**, add:
   ```
   https://mfvmajdzdviofhoxodlp.supabase.co/auth/v1/callback
   ```
3. Or use a custom success page:
   ```
   https://yourdomain.com/verify-success
   ```
4. **Save changes**

### Step 2: Update Email Template (Optional)

1. Go to **Authentication** → **Email Templates**
2. Edit the **Confirm signup** template
3. The redirect URL will automatically use your configured URL

## 📱 How Verification Works

1. **You sign up** → Supabase sends verification email
2. **You click link in email** → Supabase verifies your email (even if Safari shows error)
3. **You return to app** → Try signing in, it should work!

## 🚨 Troubleshooting

### "Token invalid" or "Token expired"
- ✅ Request a new verification email
- ✅ Use the latest email (tokens expire after 1 hour)
- ✅ Make sure you copied the full token

### "Email already verified"
- ✅ Great! Just try signing in
- ✅ Your email is already verified

### Still can't sign in after verification
- ✅ Check spam folder for verification email
- ✅ Make sure you clicked the link (even if Safari showed error)
- ✅ Try signing in - verification might have worked
- ✅ Request a new verification email if needed

## 💡 Pro Tip

**The easiest way:** Just click the verification link in your email (ignore Safari error), then come back to the app and try signing in. Supabase verifies your email even if the redirect page doesn't load!

---

**Need Help?**
- Check `SETUP_CHECKLIST.md` for Supabase configuration
- Verify email authentication is enabled in Supabase dashboard

