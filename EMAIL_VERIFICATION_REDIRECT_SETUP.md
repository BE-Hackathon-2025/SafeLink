# Email Verification Redirect Setup

## Problem
When users click the verification link in their email, Safari shows an error or blank page instead of confirming verification and opening the app.

## Solution
Configure Supabase to redirect to your app after email verification using a URL scheme.

## Step 1: Configure URL Scheme in Xcode

1. Open your project in **Xcode**
2. Select your **project** in the navigator
3. Select your **app target**
4. Go to **Info** tab
5. Under **URL Types**, click **+** to add a new URL type
6. Configure:
   - **Identifier**: `com.safelink.auth`
   - **URL Schemes**: `safelink`
   - **Role**: Editor
7. **Save** the project

## Step 2: Configure Redirect URL in Supabase

1. Go to **Supabase Dashboard** → **Authentication** → **URL Configuration**
2. Under **Redirect URLs**, add:
   ```
   safelink://auth/callback
   ```
   
   **⚠️ IMPORTANT**: Remove any old `bridgethegap://auth/callback` URLs if they exist!
3. **Save** changes

## Step 3: Update Email Template (Optional)

1. Go to **Authentication** → **Email Templates**
2. Edit the **"Confirm signup"** template
3. The redirect URL will automatically use your configured URL scheme
4. **Save** changes

## How It Works

### User Flow:
1. User signs up → Verification email sent
2. User clicks verification link in email
3. Supabase verifies email
4. **Supabase redirects to**: `safelink://auth/callback?type=signup&email=user@example.com`
5. **iOS opens your app** automatically
6. **App detects the callback** via `onOpenURL`
7. **Congratulations screen shows** automatically
8. **User is signed in** and navigated to dashboard

### Deep Link Handling:
- The app listens for `safelink://auth/callback` URLs
- When received, it extracts the email and type
- Shows congratulations screen
- Automatically signs in the user

## Testing

### Test the URL Scheme:
1. Open Safari on your iOS device/simulator
2. Type in address bar: `safelink://auth/callback?type=signup&email=test@example.com`
3. Tap Go
4. Your app should open

### Test Email Verification:
1. Sign up with a new email
2. Click the verification link in email
3. App should automatically open
4. Congratulations screen should appear
5. User should be signed in automatically

## Troubleshooting

### App Doesn't Open After Clicking Link:
- ✅ Check URL scheme is configured in Xcode
- ✅ Check redirect URL is added in Supabase
- ✅ Verify the URL scheme matches: `safelink://auth/callback`
- ✅ Try typing the URL manually in Safari to test

### Safari Shows Error:
- ✅ This is normal if redirect URL isn't configured
- ✅ Email is still verified in Supabase
- ✅ User can manually check verification status in app
- ✅ Once redirect URL is configured, app will open automatically

### Congratulations Screen Doesn't Show:
- ✅ Check if app is detecting the deep link
- ✅ Verify email and password are passed correctly
- ✅ Check if auto sign-in is working
- ✅ Look for errors in console

## Alternative: Manual Verification Check

If deep linking doesn't work:
1. User clicks verification link (even if Safari shows error)
2. User returns to app
3. User taps "I've Clicked the Verification Link"
4. App checks verification status using password
5. If verified, shows congratulations and signs in

## Security Notes

- ✅ URL scheme only opens your app - no security risk
- ✅ Email verification still happens on Supabase server
- ✅ Password is only stored in memory during signup flow
- ✅ Deep link doesn't expose sensitive information

---

**Need Help?**
- Check Xcode console for deep link logs
- Verify Supabase redirect URL configuration
- Test URL scheme manually in Safari
- Check email template in Supabase dashboard

