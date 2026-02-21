## Recommended Install

Resist Events was built to run run entirely on Cloudflare's infrastructure:
 * **Pages** for hosting
 * **Secrets** for sensitive data
 * **Cloudflare One** for:
   * Access Control
   * Identity Provider Management and enrollment
   * Zero Trust Authentication for site admins and organizers
   * DDOS Protection
 * **E-Mail Routing** for making e-mail redirects (admin@cityresist.events --> personal@gmail.com)
 * **D1** for the database
 * **R2** for flyer storage

No servers to manage, no containers, no monthly hosting bills. The free tier is enough for most deployments, and if your organization qualifies for [[Project Galileo](https://www.cloudflare.com/galileo/)](https://www.cloudflare.com/galileo/), you can get enterprise-level DDoS protection and firewall rules at no cost. This project was not sponsored by anyone, we just appreciate how easy Cloudflare's system is (and the free tier!).

---

## What you'll need

- A [Cloudflare account](https://dash.cloudflare.com/sign-up) (free tier works fine)
- A [GitHub account](https://github.com) to fork the repo

---

## Fork the repo

Head to [github.com/cityresist-events/resist-events](https://github.com/cityresist-events/resist-events) and hit **Fork**. This gives you your own copy to deploy and customize independently.

---

## Deploy to Cloudflare Pages

1. Log into the [Cloudflare dashboard](https://dash.cloudflare.com) and go to **Workers & Pages**
2. Click **Create application → Pages → Connect to Git**
3. Authorize Cloudflare to access your GitHub account and select your forked repo
4. Under Build settings, set the framework preset to **None** — there's no build step since the frontend is vanilla HTML/JS
5. Leave the build command and output directory blank
6. Hit **Save and Deploy**

In about a minute you'll have a live URL at something like `resist-events-abc.pages.dev`.

---

## Create the D1 database

In the Cloudflare dashboard, go to **Workers & Pages → D1** and click **Create database**. Name it `resist-events-db` and hit **Create**. Once it's created, copy the **Database ID** from the database overview page — you'll need it in a moment.

Now go to your forked repo on GitHub, open `wrangler.toml`, and edit it directly in the browser (click the pencil icon). Update the `database_id` field with the ID you just copied:

```toml
[[d1_databases]]
binding = "RESIST_DB"
database_name = "resist-events-db"
database_id = "YOUR_DATABASE_ID_HERE"
```

Commit that change. Cloudflare Pages will redeploy automatically.

Then you need to run the schema migration to set up the database tables. Go back to **Workers & Pages → D1 → resist-events-db** and click the **Console** tab. Paste in the contents of `schema/schema.sql` from your repo and run it. That's your database ready to go.

---

## Lock down the admin with Cloudflare Access

Your admin panel shouldn't be accessible to the open internet. Cloudflare Access is a free zero-trust authentication layer that sits in front of your site and requires login before anyone can get through.

For the full setup walkthrough, see the [Authentication: Cloudflare Access Setup](https://github.com/cityresist-events/resist-events/wiki/Authentication:-Cloudflare-Access-Setup) wiki page.

---

## Set up R2 for flyer and backup storage

Generated flyers and automated backups are stored in Cloudflare R2. In the Cloudflare dashboard, go to **R2 → Create bucket** and name it `resist-events-flyers`. Once it's created, go to **Workers & Pages → your project → Settings → Bindings** and add an R2 binding:

- Variable name: `FLYER_BUCKET`
- R2 bucket: `resist-events-flyers`

Save and redeploy. The app will automatically use R2 for all new flyer uploads and backup storage.

---

## Run the Setup Wizard

Once the deployment is live, visit your site URL. You'll be greeted by the **Setup Wizard**, which walks you through initial configuration. It'll ask you to choose between two modes:

**Demo Mode** loads a full set of sample data (Monty Python-flavored Camelot content, naturally) and is designed for testing and evaluation. The database can be wiped and re-seeded at any time from the admin panel.

**Live Mode** is for real deployments. You'll set your site name, city/region, and admin email. Once setup completes, you'll log in via Cloudflare Access using the admin email you provided.

---

## Optional: Automated backups

The Database Settings panel in the admin has an **Auto Backup** tab that generates a ready-to-deploy Cloudflare Worker script for scheduled encrypted backups. Configure the cron schedule and retention period in the UI, hit "Generate Script," and it produces a complete worker + `wrangler.toml` you can deploy as a separate Worker. Backups are encrypted with AES-256-GCM and stored in your R2 bucket.

---

## Using a custom domain

If you have a domain (or want to register one — Cloudflare Registrar is worth checking), you can point it at your Pages deployment:

1. Go to **Workers & Pages → your project → Custom domains**
2. Click **Set up a custom domain** and follow the prompts

If your domain's DNS is already managed by Cloudflare, this is nearly instant. Otherwise, add a CNAME record with your DNS provider pointing at your `.pages.dev` subdomain.

---

## Project Galileo

If your organization works on civil liberties, human rights, journalism, or activist organizing, you may qualify for [Project Galileo](https://www.cloudflare.com/galileo/) — Cloudflare's program that provides enterprise-grade security to at-risk organizations at no cost. This includes advanced DDoS protection, WAF rules, and bot management. Applying is worth it — activist infrastructure is a frequent target and this protection matters.

---

## Keeping your fork up to date

When updates land in the upstream repo, you can sync them from GitHub's web UI — go to your fork and click **Sync fork**. Cloudflare Pages picks up the changes and redeploys automatically.

---

## Local development

If you want to hack on the code before deploying:

```bash
git clone https://github.com/YOUR_USERNAME/resist-events.git
cd resist-events
npm install
npm run db:migrate   # sets up local D1
npm run db:seed      # loads Camelot-themed demo data
npm run dev          # starts local server at http://localhost:8788
```

> Note: `wrangler pages dev` and `wrangler d1 execute` use separate local state directories. If the database looks empty after starting the dev server, stop it, delete `.wrangler/`, and run `npm run db:reset` followed by `npm run dev`.

---

## Getting help

Open an issue at [github.com/cityresist-events/resist-events/issues](https://github.com/cityresist-events/resist-events/issues). Include your Cloudflare Pages deployment logs (found under **Deployments → your deployment → View details**) — they'll usually tell you exactly what went wrong.