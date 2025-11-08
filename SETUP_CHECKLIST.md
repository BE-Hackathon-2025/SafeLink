# SafeLink AI - Setup Checklist

## ✅ Completed
- [x] Supabase project URL configured
- [x] Supabase API keys configured
- [x] Authentication service implemented
- [x] Password strength validation
- [x] Email verification flow

## 🔧 Required: Supabase Dashboard Configuration

### 1. Enable Email Authentication
**Location:** Supabase Dashboard → Authentication → Providers

1. Go to your Supabase project dashboard
2. Navigate to **Authentication** → **Providers**
3. Find **Email** provider
4. Click **Enable**
5. Save changes

### 2. Enable Email Confirmation (REQUIRED!)
**Location:** Supabase Dashboard → Authentication → Settings

1. Go to **Authentication** → **Settings**
2. Scroll to **Email Auth** section
3. **Enable "Confirm email"** - This is REQUIRED for your app!
4. Save changes

### 3. Configure Email Templates (Optional but Recommended)
**Location:** Supabase Dashboard → Authentication → Email Templates

1. Go to **Authentication** → **Email Templates**
2. Customize the "Confirm signup" email template if desired
3. Make sure the confirmation link works correctly

### 4. Verify Project Settings
**Location:** Supabase Dashboard → Settings → API

- ✅ Project URL is correct
- ✅ API keys are visible
- ✅ Project is not paused

## 🧪 Test Your Setup

### Test 1: Sign Up
1. Run your app
2. Tap "Sign up"
3. Enter:
   - Name
   - Valid email address
   - Strong password (see password strength indicator)
4. Tap "Create Account"
5. **Expected:** Success message, verification email sent

### Test 2: Check Email
1. Check your email inbox
2. Look for verification email from Supabase
3. Click the verification link
4. **Expected:** Email verified, account activated

### Test 3: Sign In
1. After verifying email, go back to app
2. Tap "Sign in"
3. Enter your email and password
4. Tap "Continue"
5. **Expected:** Successfully signed in, redirected to dashboard

## 🚨 Troubleshooting

### "Email not verified" error
- ✅ Check spam folder for verification email
- ✅ Verify "Confirm email" is enabled in Supabase dashboard
- ✅ Use "Resend Verification Email" button
- ✅ Check email provider settings in Supabase

### "Cannot connect to server" error
- ✅ Verify project URL is correct
- ✅ Check if project is paused (restore if needed)
- ✅ Verify internet connection
- ✅ Check Supabase status page

### "Email already exists" error
- ✅ This is expected - means account already exists
- ✅ Try signing in instead
- ✅ Or use a different email address

### Authentication not working
- ✅ Verify API keys are correct
- ✅ Check Authentication → Providers → Email is enabled
- ✅ Verify "Enable email confirmations" is ON
- ✅ Check project is active (not paused)

## 📋 Next Steps After Authentication Works

1. **Set up database tables**
   - Create users table
   - Create crime_reports table
   - Create other required tables

2. **Configure Row Level Security (RLS)**
   - Set up policies for each table
   - Ensure data security

3. **Test full authentication flow**
   - Sign up → Verify email → Sign in → Use app

4. **Set up production email (optional)**
   - Configure custom SMTP
   - Use professional email service

## 🎉 You're Ready!

Once email authentication is enabled in Supabase dashboard, your app should work perfectly!

**Quick Test:**
1. Enable email authentication in Supabase
2. Enable email confirmation
3. Try signing up in the app
4. Check your email for verification
5. Verify and sign in!

---

**Need Help?**
- Supabase Docs: https://supabase.com/docs/guides/auth
- Check `SUPABASE_SETUP.md` for detailed setup instructions

