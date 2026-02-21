# Authentication: Cloudflare Access Setup

## Overview

CityResist.Events uses **Cloudflare Access** as its identity provider. Cloudflare handles login (OTP email, Google OAuth, etc.), then passes the verified user's email to the app via a signed JWT header. The app looks up that email in the D1 database and determines their role (Guest, Organizer, Admin). We never store passwords — Cloudflare owns that complexity. This relieves the administrators from the burden of managing user accounts and passwords, as well as relieving end users from having to remember yet another password.

### How It Works

1. User clicks **Login** → redirected to Cloudflare Access login page
2. User authenticates via email OTP or Google (or other approved ID provider)
3. Cloudflare redirects back to the app with a signed JWT in the `Cf-Access-Jwt-Assertion` header on every subsequent request
4. Our middleware reads and verifies the JWT, extracts the email
5. We look up the email in the `users` table to get their role
6. If the email isn't found, they're treated as a Guest (read-only)

---

## Part 1: Configure Cloudflare Access

**Prerequisites:** Your site must be proxied through Cloudflare (orange cloud ☁️ in DNS settings).

### Step 1 — Enable Zero Trust

1. Log into [dash.cloudflare.com](https://dash.cloudflare.com)
2. Click **Zero Trust** in the left sidebar
3. Complete the Zero Trust onboarding if prompted (free tier is sufficient)

### Step 2 — Create an Access Application

1. Go to **Zero Trust → Access → Applications**
2. Click **Add an application → Self-hosted**
3. Fill in:
   - **Application name:** `City Resist` (or your city's name)
   - **Session duration:** `24 hours`
   - **Application domain:** your domain (e.g. `cityresist.events`)
   - **Path:** Set to `api/auth/cf-start` which will require authentication when the login button is hit only - guests visiting the site will not need to authenticate.
4. Click **Save Application**

<img width="1123" height="356" alt="Cloudflare Application Config" src="https://github.com/user-attachments/assets/a4863b7e-6d14-4fa3-b80b-868340b73f64" />

### Step 3 — Add Identity Providers

1. Go to **Zero Trust → Settings → Authentication**
2. Click **Add new** and configure:
   - **One-time PIN** — no additional config needed, works with any email address immediately
   - **Google** — requires a Google OAuth Client ID and Secret (see [Google Cloud Console](https://console.cloud.google.com) → APIs & Services → Credentials → Create OAuth 2.0 Client)

> Note: You only need to enable one identity provider, but you may enable as many as you would like to give your users more options.

### Step 4 — Configure the Policies

#### Allow All Policy

1. **Policy name:** `Allow All Authenticated Users`
2. **Action:** Allow
3. **Include rule:** Add `Everyone` — or restrict to specific email domains if you want to limit who can register
4. Click **Save**

<img width="1044" height="703" alt="Cloudflare ZTNA Access Control Policy - Allow All" src="https://github.com/user-attachments/assets/36ab7514-4a9e-420e-88c8-355453e2ead5" />

#### Allow IDP Policy
1. **Policy name:** `Allow IDP`
2. **Action:** Allow
3. **Include rule:** Choose `Login Methods`
4. **Value:** Choose 'One-Time Pin' and any other providers you would like to enable, like Google, Github, etc.
4. Click **Save**

<img width="1123" height="522" alt="Cloudflare ZTNA Access Control Policy - Allow IDP" src="https://github.com/user-attachments/assets/1d6f553a-5c19-4dcb-bded-7c82e2d6e466" />

> Note: The list of available identity providers will only show what you have previously enabled in step 3.

### Step 5 - Assign the Access Control Policies


1. Go to **Zero Trust → Access Controls → Applications → your app → Policies**
2. Click **Select Existing Policies**, then check the two policies you created previously:
  - Allow All Authenticated Users
  - Allow IDP

<img width="1119" height="498" alt="Access Control Policies" src="https://github.com/user-attachments/assets/d15444a5-2017-4da1-a1d6-9124b5ab2a76" />


3. Click on the **Login Methods** section of your application
4. Choose the items on the list you would like to allow, or choose **Accept all available identity providers**. It is recommended to accept all, ensuring that future providers you authorize are automatically added
5. Hit **Save Application** in the bottom right corner

<img width="1119" height="498" alt="Cloudflare Application Login Methods" src="https://github.com/user-attachments/assets/c958bb7d-b2ea-41cd-af6d-f60248adb173" />

### Step 6 — Get Your Application Credentials

1. Go to **Zero Trust → Access Controls → Applications → your app → Basic Information**
2. Note your **Team domain** — it looks like `your-team.cloudflareaccess.com`
3. At the bottom of the Basic Information screen, look for the **Application Audience (AUD) tag** — copy that long hash string.

<img width="914" height="273" alt="Cloudflare Application Audience Tag location" src="https://github.com/user-attachments/assets/a52d291e-5f77-4aaf-8a88-fe04d7aff141" />

### Step 7 — Store Secrets in Cloudflare Pages

You can create Secrets in Cloudflare to store the AUD tag hash either via the wrangler application or via the Cloudflare GUI. You only need to do one of these methods.

#### GUI Method
Your AUD tag and Team Domain need to be stored as secrets in Cloudflare Pages so they're available to your app at runtime without being exposed in your code or GitHub repository.

1. Log into [dash.cloudflare.com](https://dash.cloudflare.com)
2. Click **Compute**, then **Workers & Pages** in the left sidebar
3. Find and click on your **City Resist** Pages project
4. Click the **Settings** tab at the top
5. Under the **Variables and Secrets** section, click **+ Add**
6. Fill in:
   - **Type:** Secret
   - **Variable name:** `CF_ACCESS_AUD`
   - **Value:** Paste the AUD tag hash you copied in Step 5
   
   <img width="930" height="520" alt="Cloudflare Secret AUD tag" src="https://github.com/user-attachments/assets/9c6d1065-99ad-4f97-97db-485a0b48cd1d" />

7. Click **Deploy**
8. Click **+ Add** again and fill in:
   - **Type:** Secret
   - **Variable name:** `CF_ACCESS_TEAM_DOMAIN`
   - **Value:** Paste your team domain (e.g. `your-team.cloudflareaccess.com`) This can be found by going to **Zero Trust → Settings** on your Cloudflare dashboard.
9. Click **Deploy**

> You should now see both secrets listed under the Secrets section. The values will be masked — that's expected. Cloudflare encrypts these at rest and injects them into your Pages Functions at runtime.

Cloudflare will automatically deploy your application. In the future if you would like to update it, simply go to your forked Repo and sync it.

### Step 8 — Configure the Post-Logout Redirect                                              
                                                                                               
  By default, Cloudflare Access redirects users to its own login screen after signing out.     
  To send users back to your site instead:                  
                                                                                               
  1. Go to **Zero Trust → Access Control → Applications**                                              
  2. Click **Edit** on your Resist Events application, then the **Experience Settings** tab
  3. Scroll down to the **Custom Pages** section
  4. Find **Identity failure block page*, change the option to **Redirect URL** * and enter your domain:
     https://yourdomain.com
  5. Click **Save application**

  After this, clicking **Log Out** will clear the session and return users to your
  homepage as a guest, rather than landing on the Cloudflare Access login screen.

#### Wrangler Method
Run these commands in your project directory. You'll be prompted to paste the value after each one.
```bash
npx wrangler pages secret put CF_ACCESS_AUD
# Paste the AUD tag hash when prompted

npx wrangler pages secret put CF_ACCESS_TEAM_DOMAIN
# Paste your team domain, e.g.: your-team.cloudflareaccess.com
```


These secrets will be available to your Pages Functions as environment variables at runtime but are never exposed in your code or GitHub repository.

---

## Part 2: How the App Uses the JWT

Once configured, every request to your Cloudflare Pages Functions includes a `Cf-Access-Jwt-Assertion` header with a signed JWT. The middleware:

1. Reads that header
2. Verifies the signature using Cloudflare's public keys (fetched from your team domain)
3. Extracts the `email` claim from the JWT payload
4. Looks up the email in the D1 `users` table
5. Attaches the user's role and info to the request context
6. Falls back to Guest if the email isn't found in the database

If no JWT is present (local dev, or a visitor who hasn't logged in), the app falls back to demo mode or guest access automatically.

### The Login Button Flow

- The login button redirects to `https://<your-team>.cloudflareaccess.com/cdn-cgi/access/login/<your-domain>`
- After login, Cloudflare redirects back to your app and sets a session cookie automatically
- The app calls `/api/auth/session` to get the current user's role and display info

### The Logout Flow

- Logout redirects to `https://<your-team>.cloudflareaccess.com/cdn-cgi/access/logout`
- Cloudflare clears the Access session cookie
- The user is returned to the app as an unauthenticated guest

---

## Part 3: Local Development

Cloudflare Access JWTs are not present in local development. The app detects this automatically and falls back to **demo mode**, where you can use the role picker modal to simulate any permission level.

To test the full live auth flow before going to production:

1. Deploy to a **Cloudflare Pages preview branch** (push any branch to trigger a preview deploy)
2. Visit the preview URL — it will be protected by Cloudflare Access just like production

> ⚠️ Do not set `CF_ACCESS_AUD` or `CF_ACCESS_TEAM_DOMAIN` in your local `.dev.vars` file unless you want JWT verification active locally. Without these vars set, the app skips JWT verification and uses demo mode.

---

## Part 4: Managing Users

### First-Time Login

When someone logs in via Cloudflare Access for the first time, their email is verified by Cloudflare but may not exist in the `users` table yet. In that case, the app treats them as a **Guest** with read-only access.

### Promoting a User to Organizer or Admin

1. Log into the app as an **Admin**
2. Go to **Manage Users** in the navigation
3. Click **Add User** and enter their email address and desired role
4. The next time they log in, they'll have the correct permissions

### Roles

| Role | Access |
|------|--------|
| **Guest** | Browse published events and organizations (read-only) |
| **Organizer** | Create and manage events, message site admins |
| **Admin** | Full access — approve events, manage organizations and users |

---

## Part 5: Security Notes

- **JWT verification** uses the Web Crypto API built into the Cloudflare Workers runtime — no external libraries needed
- **Public keys** are fetched from Cloudflare's well-known endpoint and should be cached to avoid extra latency
- **AUD claim** is verified on every request to prevent token reuse across different applications
- **Expiry** (`exp` claim) is checked on every request — Cloudflare Access tokens expire based on your configured session duration
- **Demo mode** is completely separate from live auth and cannot be activated in production by spoofing cookies — the presence of a valid JWT takes priority

---

## Troubleshooting

**"I'm being redirected to login even though I'm already logged in"**
Your Cloudflare Access session may have expired. Session duration is configured in your Access Application settings. Log in again to refresh.

**"I logged in successfully but I only see Guest content"**
Your email isn't in the `users` table yet, or you haven't been assigned a role. Ask a site Admin to add your email under Manage Users.

**"Login isn't working in local dev"**
That's expected — Cloudflare Access only works on deployed URLs. Use the demo role picker for local development.

**"I need to reset a user's role"**
Log in as an Admin, go to Manage Users, find the user, and update their role.