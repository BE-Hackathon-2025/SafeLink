# Supabase Setup Guide for SafeLink AI

## Option 1: Use Existing Supabase Account

If you already have a Supabase account:

1. **Log in to Supabase Dashboard**
   - Go to https://supabase.com/dashboard
   - Sign in with your existing account

2. **Create a New Project** (or use existing)
   - Click "New Project"
   - Fill in:
     - Project Name: `SafeLink AI` (or any name)
     - Database Password: (create a strong password)
     - Region: Choose closest to your users
   - Click "Create new project"
   - Wait 2-3 minutes for project to initialize

3. **Get Your Project Credentials**
   - Once project is ready, go to **Settings → API**
   - Copy:
     - **Project URL**: `https://xxxxx.supabase.co`
     - **anon public** key (under "Project API keys")
     - **service_role** key (keep this secret!)

4. **Update Configuration**
   - Open `BridgeTheGap/Config/SupabaseConfig.swift`
   - Replace the URL and keys with your new project credentials

## Option 2: Create New Supabase Account

If you don't have a Supabase account:

1. **Sign Up**
   - Go to https://supabase.com
   - Click "Start your project"
   - Sign up with GitHub, Google, or Email
   - Verify your email if needed

2. **Create Your First Project**
   - Click "New Project"
   - Fill in:
     - Project Name: `SafeLink AI`
     - Database Password: (save this securely!)
     - Region: Choose closest to your users (e.g., `US East (North Virginia)`)
   - Click "Create new project"
   - Wait 2-3 minutes

3. **Get Your Project Credentials**
   - Go to **Settings → API**
   - Copy:
     - **Project URL**: `https://xxxxx.supabase.co`
     - **anon public** key
     - **service_role** key (keep secret!)

4. **Update Configuration**
   - Update `BridgeTheGap/Config/SupabaseConfig.swift` with your credentials

## Enable Email Authentication

After creating your project:

1. **Go to Authentication → Providers**
   - Enable "Email" provider
   - Configure email settings:
     - Enable "Confirm email" (REQUIRED for your app)
     - Set up email templates if needed

2. **Email Configuration** (Important!)
   - Go to **Settings → Auth**
   - Under "SMTP Settings", you can:
     - Use Supabase's default email (for testing)
     - Or configure custom SMTP (for production)
   - For testing, Supabase's default email works fine

3. **Enable Email Confirmation (REQUIRED!)**
   - In **Authentication → Settings**
   - Turn ON "Enable email confirmations"
   - **⚠️ IMPORTANT:** This is REQUIRED for your app to work
   - **⚠️ IMPORTANT:** Users CANNOT sign in until their email is verified
   - This ensures only verified users can access the app

## Update Your App Configuration

Once you have your credentials:

1. **Open** `BridgeTheGap/Config/SupabaseConfig.swift`

2. **Update the values:**
   ```swift
   static let url = "https://YOUR_PROJECT_REF.supabase.co"
   static let anonKey = "YOUR_ANON_KEY_HERE"
   static let serviceRoleKey = "YOUR_SERVICE_ROLE_KEY_HERE"
   ```

3. **Save the file**

4. **Test the connection**
   - Run your app
   - Try to sign up
   - Check if you receive verification email

## Free Tier Limits

Supabase Free Tier includes:
- ✅ 500 MB database space
- ✅ 2 GB bandwidth
- ✅ 50,000 monthly active users
- ✅ Email authentication
- ✅ Perfect for development and testing

## Troubleshooting

### "Cannot connect to server" error
- ✅ Check if project URL is correct
- ✅ Verify project is not paused
- ✅ Check internet connection

### Email not sending
- ✅ Check Authentication → Providers → Email is enabled
- ✅ Verify "Enable email confirmations" is ON
- ✅ Check spam folder
- ✅ For production, configure custom SMTP

### Authentication not working
- ✅ Verify API keys are correct
- ✅ Check project is active (not paused)
- ✅ Ensure email provider is enabled
- ✅ Verify email confirmation is enabled

## Next Steps After Setup

1. **Set up database tables** (we'll do this next)
2. **Configure Row Level Security (RLS)**
3. **Set up email templates**
4. **Test authentication flow**

---

**Need Help?**
- Supabase Docs: https://supabase.com/docs
- Supabase Discord: https://discord.supabase.com

