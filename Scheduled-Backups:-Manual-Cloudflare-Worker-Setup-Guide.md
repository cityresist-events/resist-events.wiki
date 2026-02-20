# Scheduled Backups: Manual Cloudflare Worker Setup Guide

## Overview

Automatic backup schedules in Resist Events are powered by a standalone **Cloudflare Worker** with a cron trigger. Because the app runs on Cloudflare Pages (which doesn't support cron jobs), you'll create a small separate Worker directly in the Cloudflare dashboard that handles scheduled backups automatically.

Your admin panel generates the Worker script for you — you just need to copy and paste it into Cloudflare. This is a one-time setup per schedule and takes about 10 minutes.

> ⚠️ **Before you start:** Make sure you have already created at least one Backup Schedule in the **Database Settings → Automatic Backup Settings** section of your admin panel and saved the encryption key in a secure location like a password manager. The key cannot be recovered if lost.

---

## Step 1 — Get Your Generated Script from the Admin Panel

1. Log into your Resist Events site as an Admin
2. Go to **Database Settings → Automatic Backup Settings**
3. Find the schedule you want to activate and click **Get Script**
4. You'll see two tabs — keep this browser tab open, you'll be copying from it shortly:
   - **Worker Script** — the JavaScript code for your Worker
   - **wrangler.toml snippet** — contains the cron expression and other config values you'll need

---

## Step 2 — Find Your Database and Bucket Details

You'll need two pieces of information from your Cloudflare dashboard before creating the Worker.

### Find your D1 Database ID

1. Log into [[dash.cloudflare.com](https://dash.cloudflare.com/)](https://dash.cloudflare.com)
2. Click **Workers & Pages** in the left sidebar
3. Click **D1** in the submenu
4. Find your `resist-events-db` database and click on it
5. Copy the **Database ID** shown on the overview page — it looks like `abc12345-6789-def0-1234-abcdef012345`
6. Paste it somewhere handy (a notes app is fine)

### Find your R2 Bucket Name

1. In the left sidebar, click **R2**
2. Find the bucket your app uses for storage
3. Copy the bucket name exactly as it appears (e.g. `resist-events-media`)
4. Paste it alongside your Database ID in your notes

---

## Step 3 — Create a New Worker

1. In the Cloudflare dashboard left sidebar, click **Workers & Pages**
2. Click the **Create** button
3. Click **Create Worker**
4. Give your Worker a name — something like `resist-events-backup` or `resist-backup-daily`
   - If you have multiple schedules, use a descriptive name like `resist-backup-weekly-full`
5. You'll see a default "Hello World" script in the editor — leave it for now and click **Deploy**
6. After it deploys, click **Edit code** to open the full code editor

---

## Step 4 — Paste in the Worker Script

1. In the code editor, select all the existing code (`Cmd+A` on Mac, `Ctrl+A` on Windows) and delete it
2. Go back to your admin panel tab and click the **Worker Script** tab
3. Click **Copy** to copy the entire script
4. Paste it into the Cloudflare code editor
5. Click **Deploy** in the top right corner

---

## Step 5 — Add the D1 and R2 Bindings

The Worker needs permission to access your database and storage bucket. This is done through "bindings" in the Worker settings.

1. After deploying, click the **Settings** tab on your Worker page
2. Scroll down to **Bindings**
3. Click **Add** and select **D1 Database**:
   - **Variable name:** `RESIST_DB`
   - **D1 database:** select `resist-events-db` from the dropdown
   - Click **Save**
4. Click **Add** again and select **R2 Bucket**:
   - **Variable name:** `BACKUP_BUCKET`
   - **R2 bucket:** select your bucket from the dropdown
   - Click **Save**

> ⚠️ The variable names must be typed exactly as shown above — `RESIST_DB` and `BACKUP_BUCKET` — as the Worker script references them by those exact names.

---

## Step 6 — Add the Cron Trigger

This tells Cloudflare when to run the backup automatically.

1. Still on your Worker page, click the **Triggers** tab
2. Under **Cron Triggers**, click **Add Cron Trigger**
3. Go back to your admin panel tab and click the **wrangler.toml snippet** tab
4. Find the line that reads `crons = ["..."]` and copy just the expression inside the quotes (e.g. `0 2 * * *`)
5. Paste it into the cron trigger field in Cloudflare
6. Click **Add Trigger**

> 💡 **Cron expressions use UTC time.** If your schedule was set for 2:00 AM local time, make sure the cron expression reflects the UTC equivalent. You can verify what your expression means in plain English at [[crontab.guru](https://crontab.guru/)](https://crontab.guru).

---

## Step 7 — Verify It's Working

You can trigger a manual test run right away without waiting for the cron to fire:

1. On your Worker page, click the **Triggers** tab
2. Next to your cron trigger, click **Test** — this fires the Worker immediately
3. Click the **Logs** tab after a few seconds to see the result
4. Log into your Resist Events admin panel and go to **Database Settings → Backup Database** — the backup should appear in the list

Once the real cron schedule fires, you'll see log entries in the **Logs** tab confirming each backup ran successfully.

---

## Managing Multiple Schedules

If you have more than one backup schedule, repeat this entire process for each one, giving each Worker a unique name (e.g. `resist-backup-daily-events`, `resist-backup-weekly-full`).

---

## Updating a Schedule

If you change a schedule's settings in the admin panel:

1. Go to **Database Settings → Automatic Backup Settings** and click **Get Script** on the updated schedule
2. Copy the new Worker Script
3. Go to **Workers & Pages** in the Cloudflare dashboard → click on the relevant backup Worker → click **Edit code**
4. Select all, delete, paste in the new script, and click **Deploy**
5. If the cron expression changed, go to the **Triggers** tab, delete the old cron trigger, and add the new one

---

## Deleting a Schedule

1. Delete the schedule in your admin panel under **Database Settings → Automatic Backup Settings**
2. Go to **Workers & Pages** in the Cloudflare dashboard
3. Find the corresponding Worker and click on it
4. Go to **Settings** → scroll to the bottom → click **Delete Worker**
5. Confirm the deletion

---

## Retrieving Backup Files

Scheduled backups are stored in your R2 bucket and appear in the **Backup Database** tab of your admin panel alongside manual backups. You can download and restore them from there using your saved encryption key.

---

## Troubleshooting

**Backups aren't appearing in the admin panel after the cron fires**
Go to your Worker in the Cloudflare dashboard and check the **Logs** tab for error messages. The most common causes are:
- The binding variable names don't match exactly — go to **Settings → Bindings** and confirm they are `RESIST_DB` and `BACKUP_BUCKET`
- The wrong database or bucket was selected in the bindings

**The cron trigger isn't firing at the expected time**
Cron triggers run in UTC. Use [[crontab.guru](https://crontab.guru/)](https://crontab.guru) to verify your expression and convert it to your local time zone.

**I see a "database not found" error in the logs**
Go to **Settings → Bindings** on your Worker and confirm the D1 binding is pointing to the correct database.

**I lost the encryption key for a scheduled backup**
The encryption key cannot be recovered — it was shown once when the schedule was created and is not stored anywhere on the server. You will need to delete the old schedule, create a new one, and save the new key in a password manager like 1Password or Bitwarden. The old backup files without the key cannot be decrypted.