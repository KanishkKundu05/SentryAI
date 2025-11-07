# Development Guide

## Disabling Authentication for Local Development

For faster local development, you can bypass authentication entirely. This is useful when you want to quickly test features without setting up Supabase or managing user accounts.

### ⚠️ WARNING

**NEVER enable this in production!** This feature is designed ONLY for local development and will bypass all authentication and security checks.

---

## How to Enable Dev Mode (No Auth)

### Step 1: Configure Backend

Add these environment variables to your backend `.env` file:

```bash
# Development Mode - Bypass Authentication
DISABLE_AUTH_FOR_DEV=true
DEV_USER_ID=your-test-user-id  # Optional: Use a specific user ID from your database
```

**Location:** `/backend/.env`

### Step 2: Configure Frontend

Add these environment variables to your frontend `.env.local` file:

```bash
# Development Mode - Bypass Authentication
NEXT_PUBLIC_DISABLE_AUTH_FOR_DEV=true
NEXT_PUBLIC_DEV_USER_ID=your-test-user-id  # Optional: Should match backend DEV_USER_ID
```

**Location:** `/frontend/.env.local`

### Step 3: Restart Services

After changing environment variables, restart both services:

```bash
# If using start.py
python start.py

# Or manually:
# Terminal 1 - Backend
cd backend
uv run uvicorn core.api:app --reload --port 8000

# Terminal 2 - Frontend
cd frontend
npm run dev
```

---

## What Happens in Dev Mode?

### Frontend Behavior

- ✅ All authentication checks are bypassed
- ✅ Middleware allows access to all routes
- ✅ A mock user is created automatically:
  - **ID:** `dev-user-id` (or your custom `DEV_USER_ID`)
  - **Email:** `dev@localhost.local`
  - **Session:** Mock session with fake tokens

### Backend Behavior

- ✅ JWT verification is skipped
- ✅ All API endpoints accept requests without authentication
- ✅ Requests are logged with `🔓 DEV MODE` warnings
- ✅ All requests use the configured `DEV_USER_ID`

---

## Using a Real User ID

If you want to test with a real user account (to access actual data), you need to:

1. **Create a user in your Supabase database** (either manually or via signup)
2. **Get the user's ID** from Supabase:
   ```sql
   SELECT id, email FROM auth.users;
   ```
3. **Set both environment variables:**
   ```bash
   # Backend .env
   DEV_USER_ID=f47ac10b-58cc-4372-a567-0e02b2c3d479
   
   # Frontend .env.local
   NEXT_PUBLIC_DEV_USER_ID=f47ac10b-58cc-4372-a567-0e02b2c3d479
   ```

This way, the app will act as if you're logged in as that specific user.

---

## Verification

You should see these console messages when dev mode is active:

### Frontend Console (Browser)
```
🔓 DEV MODE: Using mock authentication {id: 'dev-user-id', email: 'dev@localhost.local', ...}
🔓 DEV MODE: Authentication disabled for /dashboard
```

### Backend Logs
```
🔓 DEV MODE: Authentication bypassed user_id=dev-user-id path=/api/agents
```

---

## Disabling Dev Mode

To re-enable normal authentication:

1. **Remove or set to `false` in backend `.env`:**
   ```bash
   DISABLE_AUTH_FOR_DEV=false
   ```

2. **Remove or set to `false` in frontend `.env.local`:**
   ```bash
   NEXT_PUBLIC_DISABLE_AUTH_FOR_DEV=false
   ```

3. **Restart both services**

---

## Example Configuration Files

### Backend `.env` (Development Mode)
```bash
# Supabase Configuration (still required for database access)
SUPABASE_URL=http://127.0.0.1:54321
SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
SUPABASE_JWT_SECRET=your-jwt-secret

# Development Mode - NO AUTH
DISABLE_AUTH_FOR_DEV=true
DEV_USER_ID=dev-user-id

# ... rest of your config
```

### Frontend `.env.local` (Development Mode)
```bash
# Supabase Configuration (still required)
NEXT_PUBLIC_SUPABASE_URL=http://127.0.0.1:54321
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key

# Backend URL
NEXT_PUBLIC_BACKEND_URL=http://localhost:8000/api
NEXT_PUBLIC_URL=http://localhost:3000

# Development Mode - NO AUTH
NEXT_PUBLIC_DISABLE_AUTH_FOR_DEV=true
NEXT_PUBLIC_DEV_USER_ID=dev-user-id
NEXT_PUBLIC_ENV_MODE=LOCAL
```

---

## Troubleshooting

### "Still being redirected to /auth"

- ✅ Check that `NEXT_PUBLIC_DISABLE_AUTH_FOR_DEV=true` is set in **frontend** `.env.local`
- ✅ Restart the frontend dev server (`npm run dev`)
- ✅ Clear browser cache and cookies
- ✅ Check browser console for `🔓 DEV MODE` messages

### "Backend API returns 401 Unauthorized"

- ✅ Check that `DISABLE_AUTH_FOR_DEV=true` is set in **backend** `.env`
- ✅ Restart the backend server
- ✅ Check backend logs for `🔓 DEV MODE` messages
- ✅ Verify both frontend and backend use the same `DEV_USER_ID`

### "Can't access my data"

If you're using `dev-user-id` but don't have data:

1. Either create test data for the `dev-user-id` user
2. Or use a real user ID from your database (see "Using a Real User ID" above)

---

## Security Notes

- 🔒 **Never commit dev mode enabled to production**
- 🔒 The `.env` and `.env.local` files are gitignored by default
- 🔒 Dev mode logs warnings to make it obvious when active
- 🔒 Only enable this on your local machine, never on a server

---

## Alternative: Using Setup Wizard

If you want proper authentication but easier setup, use the setup wizard:

```bash
python setup.py
```

This will guide you through setting up local Supabase with proper authentication.

