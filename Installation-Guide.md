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
2. Click **Create application**
3. A window will pop up that is focused on **Workers** - but this site is using **Pages**. At the bottom of the screen is a line of text that talks about Pages - click on that - do not use the other buttons.

<img width="1554" height="1070" alt="Screenshot -  Firefox - 2026-02-21 at 11 13 13@2x" src="https://github.com/user-attachments/assets/4114cc98-e412-4410-b4e7-90e677322ccf" />

4. Click **Get Started** next to **Import an Existing Git Repository**
5. Authorize Cloudflare to access your GitHub account and select your forked repo

> Note: If you do not see your repo listed, you may need to authorize it in Github. Go to Github's website, then your **profile**. On the left navigation, under **Integrations** click **Applications**, then click **Configure** next to Cloudflare. Change **Repository access** to All or select your forked repository. Once you hit **Save** you can go back to Cloudflare and it should refresh and show your repository. The integration will not be visible in your Github Integration list until you authorize Cloudflare in step 5.

<img width="1043" height="428" alt="Screenshot -  Firefox - 2026-02-21 at 11 02 59@2x" src="https://github.com/user-attachments/assets/978be222-8746-4625-938c-17beca1eb609" />

4. Leave everything else as default.
5. Hit **Save and Deploy**

In about a minute you'll have a live URL at something like `resist-events-abc.pages.dev`. Feel free to click the **Continue to project** button.

---

## Create the D1 database

In the Cloudflare dashboard, go to **Build → Storage & databases → D1 SQL database** and click **Create database**. Name it something like `city-resist-events-db` and hit **Create**. 

<img width="472" height="862" alt="D1 Creation" src="https://github.com/user-attachments/assets/ba8ab3cc-0485-4512-9184-2304731096ee" />


---

## Set up R2 for flyer and backup storage

Generated flyers and automated backups are stored in Cloudflare R2. In the Cloudflare dashboard, go to **Build → Storage & databases → R2 object storage → Overview** and select **Create bucket** and name it `city-resist-events-flyers`.

## Bind the R2 Bucket and D1 Database to your application

Go to **Build  → Workers & Pages → your project → Settings → Bindings** and add an R2 binding:

- Variable name: `FLYER_BUCKET`
- R2 bucket: `city-resist-events-flyers`

Then hit **Add Binding**. The app will automatically use R2 for all new flyer uploads and backup storage.

Add another binding, but this time select **D1 database**.

- Variable name: `RESIST_DB`
- D1 database: `city-resist-events-flyers`

Then hit **Add Binding**. The app will now use D1 for it's database storage.

---

## Lock down the admin with Cloudflare Access

Your admin panel shouldn't be accessible to the open internet. Cloudflare Access is a free zero-trust authentication layer that sits in front of your site and requires login before anyone can get through.

For the full setup walkthrough, see the [Authentication: Cloudflare Access Setup](https://github.com/cityresist-events/resist-events/wiki/Authentication:-Cloudflare-Access-Setup) wiki page.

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

1. Go to **Workers & Pages → your project → Settings**
2. Click **+ Add** button in the section titled **Domains & Routes**, and select **Custom domain**
3. Type in the domain name, IE: `cityresist.events`, then hit **Add domain** 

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