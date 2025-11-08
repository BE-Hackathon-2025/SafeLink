# SafeLink Supabase Redirect URL Update Guide

## ⚠️ IMPORTANT: Update Required

Since we changed the app name from "BridgeTheGap" to "SafeLink", you need to update the redirect URLs in your Supabase dashboard.

## Current Configuration

**Old URL Scheme**: `bridgethegap://auth/callback`  
**New URL Scheme**: `safelink://auth/callback`

## Step-by-Step Instructions

### 1. Go to Supabase Dashboard

1. Open your browser and go to: https://supabase.com/dashboard
2. Sign in to your account
3. Select your **SafeLink** project

### 2. Navigate to Authentication Settings

1. In the left sidebar, click **Authentication**
2. Click **URL Configuration** (under Configuration section)

### 3. Update Redirect URLs

In the **Redirect URLs** section, you should see:
- `bridgethegap://auth/callback` (OLD - needs to be removed or updated)

**Add the new redirect URL:**
1. Click the **+ Add URL** button (or edit the existing one)
2. Enter: `safelink://auth/callback`
3. Click **Save**

**Remove the old redirect URL (if present):**
1. Find `bridgethegap://auth/callback` in the list
2. Click the **trash/delete** icon next to it
3. Confirm deletion

### 4. Update Site URL (if needed)

1. In the same **URL Configuration** page
2. Check the **Site URL** field
3. If it references "bridgethegap", update it to reflect your app name (or leave as is if it's just a placeholder)

### 5. Verify Configuration

Your redirect URLs should now include:
- ✅ `safelink://auth/callback` (for email verification)
- ✅ `safelink://auth/callback` (for password reset)

## What This Affects

### Email Verification
- When users sign up, they receive a verification email
- Clicking the link verifies their email and redirects to: `safelink://auth/callback?type=signup&email=...`
- Your app opens automatically and shows the congratulations screen

### Password Reset
- When users request a password reset, they receive an email
- Clicking the link redirects to: `safelink://auth/callback?type=recovery&email=...`
- Your app opens automatically and shows the reset password screen

## Testing

### Test URL Scheme
1. Open Safari on your iOS device/simulator
2. Type in address bar: `safelink://auth/callback?type=signup&email=test@example.com`
3. Tap Go
4. Your SafeLink app should open

### Test Email Verification
1. Sign up with a new email in the app
2. Check your email for the verification link
3. Click the verification link
4. The SafeLink app should open automatically
5. Congratulations screen should appear

### Test Password Reset
1. Tap "Forgot Password" on the login screen
2. Enter your email address
3. Check your email for the reset link
4. Click the reset link
5. The SafeLink app should open automatically
6. Reset password screen should appear

## Troubleshooting

### App Doesn't Open After Clicking Link
- ✅ Verify URL scheme is configured in Xcode (should be `safelink`)
- ✅ Check redirect URL is added in Supabase (should be `safelink://auth/callback`)
- ✅ Make sure you removed the old `bridgethegap://auth/callback` URL
- ✅ Try typing the URL manually in Safari to test: `safelink://auth/callback`

### Email Verification Not Working
- ✅ Check Supabase dashboard → Authentication → URL Configuration
- ✅ Verify the redirect URL is exactly: `safelink://auth/callback`
- ✅ Make sure there are no typos or extra spaces
- ✅ Check that the URL scheme in Info.plist matches: `safelink`

### Password Reset Not Working
- ✅ Same as above - verify redirect URL in Supabase
- ✅ Check that the app is handling `type=recovery` callbacks correctly
- ✅ Verify the reset token is being extracted properly

## Security Notes

- ✅ URL scheme only opens your app - no security risk
- ✅ Email verification still happens on Supabase server
- ✅ Password reset tokens are secure and time-limited
- ✅ Deep links don't expose sensitive information in URLs

## Current App Configuration

Your app is now configured with:
- **URL Scheme**: `safelink` (in Info.plist)
- **Bundle Identifier**: `com.SafeLink`
- **App Name**: `SafeLink`
- **Deep Link Handler**: `safelink://auth/callback`

Make sure your Supabase configuration matches these settings!

---

**Quick Checklist:**
- [ ] Updated redirect URL in Supabase to `safelink://auth/callback`
- [ ] Removed old `bridgethegap://auth/callback` URL (if present)
- [ ] Tested URL scheme in Safari
- [ ] Tested email verification flow
- [ ] Tested password reset flow

