# Quick Steps: Update Supabase Redirect URLs for SafeLink

## ⚡ Fast Update (2 minutes)

### Step 1: Open Supabase Dashboard
1. Go to: https://supabase.com/dashboard/project/mfvmajdzdviofhoxodlp
2. Or navigate: Dashboard → **SafeLink** project

### Step 2: Update Redirect URLs
1. Click **Authentication** in left sidebar
2. Click **URL Configuration**
3. Under **Redirect URLs** section:
   - **Remove** (if exists): `bridgethegap://auth/callback`
   - **Add**: `safelink://auth/callback`
4. Click **Save**

### Step 3: Verify
- ✅ Check that `safelink://auth/callback` is in the list
- ✅ Make sure `bridgethegap://auth/callback` is removed (if it was there)

## Done! ✅

Your Supabase project is now configured for SafeLink!

## Test It
1. Sign up with a new email in the app
2. Click the verification link in your email
3. The SafeLink app should open automatically

---

**Project Details:**
- Project ID: `mfvmajdzdviofhoxodlp`
- Project Name: `SafeLink`
- New URL Scheme: `safelink://auth/callback`

