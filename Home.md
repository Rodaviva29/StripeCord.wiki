## ⚙️ Technical Requirements

- **Node.js:** v18.0.0 or up.
- **npm:** v6.0.0 or up.
- **MongoDB**: You can go self-hosted or cloud based with a free tier.
- **pm2 (Optional, Recommended):** Process manager for Node.js applications.

## 🛠️ Discord Setup

1. Enable Privileged Gateway Intents in your bot’s settings: https://discord.com/developers/applications/.

2. Recommendation, but optional: Disable “Public Bot” for added security in your Developer Discord Bot Settings.

3. Invite bot using: https://discordapi.com/permissions.html#1095216660479

## 🗄️ Mongo DB Setup

StripeCord storage the discordId, email, plans and the date of the last sync for the customers linked.
> Skip this process if you already know how to configure a DB correctly.<br>
> This section was made for Mongo DB Cloud Hosted version (Atlas).<br>

1. **Create a MongoDB Atlas Account:**
   - Sign up for a [free MongoDB Atlas account](https://www.mongodb.com/en/cloud/atlas/register).
   - Fill in the registration form with your information and click "Sign up".

2. **Create a New Cluster:**
   - After signing in, click "Build a Cluster".
   - Choose the free tier and your preferred cloud provider and region.
   - Click "Create Cluster" to get your free Database.
   - Wait for the cluster to be created; this may take a few minutes.

3. **Create a New Database:**
   - Click in the cluster created and go to "Browse Collections"
   - Click "Create Database" and choose a name of your choice, ex: discord.

   - Copy the name of your new Database and insert into the `DATABASE_NAME`.
   - You need to also insert into the `DATABASE_COLLECTION_NAME` the collection name of your choice, ex: stripe_customers.

4. **Create a New Database User:**
   - Navigate to the "Database Access" section.
   - Click "Add New Database User".
   - Enter a username and password.
   - Assign the user "Read and write" privileges to the database created.

5. **Configure Network Access:**
   - Go to the "Network Access" section.
   - Click "Add IP Address".

   - Recommended: Allow access from your machine IP `xxx.xxx.xx.xx` — only if your machine IP is static.
   - Not recommended: Allow access from anywhere, enter `0.0.0.0/0` — only if your machine IP is dynamic.

6. **Connect to Your Cluster:**
   - In the "Clusters" section, click "Connect".
   - Choose "Connect to your application", "Drivers".
   - Copy the connection string provided.
   - Replace `<username>` and `<password>` with your database user's credentials.
   - Replace `<dbname>` with your desired database name.

   - Copy the edited string with your credentials and insert into the `DATABASE_URL`.

## 💳 Stripe Configuration

1. **Obtain a Stripe API Key:**
   - After logging in, navigate to the "Developers" section.
   - Under "API keys", obtain your secret key.
   - For enhanced security, consider creating a restricted key with only the __viewing permissions of customers and subscriptions__.

2. **Update API Version:**
   - Ensure you're using the latest Stripe API version, default is old.
   - Navigate to "Developers" > "API keys" and confirm the version.
   - If the current one is not up to date, update to the latest version.

## 🚀 Self Hosted Installation

1. **Clone repository:**
   ```bash
   git clone https://github.com/Rodaviva29/StripeCord.git
   cd StripeCord
   ```

2. **Install all dependencies:**
   ```bash
   npm install
   ```

3. **Rename environment file:**
   ```bash
   mv .env.example .env
   ```

4. **Configure the environment variables** in `.env` & plans.js (if applicable) — check [here](https://github.com/Rodaviva29/StripeCord/wiki/Settings) to more information.

5. **Start the discord bot (or use pm2 below, recommended):**
   ```bash
   npm start or node index.js
   ```

6. **Start the discord bot with pm2 (skip if you follow step 5):**
   ```bash
   pm2 start index.js --name name_of_your_choice
   ```

Some important commands to be ready to go with pm2: pm2 logs/list/start/stop/restart <name_of_your_choice>.
Also you can simple install pm2 with the command: `npm install pm2 -g`.


## 🚀 Cloud Hosted Installation

This is the easiest way possible to host this Discord bot. You can host StripeCord in [Discloud](https://discloud.com) for free.
Check their docs / tutorial how to host in under 5 minutes your Discord bot, https://docs.discloud.com/en/suport/host.

> Discloud, Discord Bot hosting offers a Free Tier with 100 MB RAM, 0.25 vCPU, not sure if it's able to keep up with Free Tier, but you can try. You'll still need to make a Mongo DB Atlas account to have a Cloud Hosted Database for free, you need to follow every step except Self Hosted installation method.