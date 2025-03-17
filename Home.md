## ⚙️ Technical Requirements

- **Node.js:** v18.0.0+
- **npm:** v6.0.0+
- **MongoDB**: You can go self-hosted or cloud based with a free tier.
- **pm2 (Optional, Recommended):** Process manager for Node.js applications

# 🚀 Installation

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

4. Configure the necessary environment variables in `.env` and plans.js (if applicable) — check below to more config information.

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

## 🛠️ Discord Setup

Enable Privileged Gateway Intents in your bot’s settings: https://discord.com/developers/applications/.
Invite bot using: https://discordapi.com/permissions.html#1095216660479

Recommendation: Disable “Public Bot” for added security in your Developer Discord Bot Settings.

## 🗄️ Mongo DB Atlas Setup

1. StripeCord storage 3 types of information in MongoDB (Atlas or not).
2. E-mail, Discord User ID, or hadActiveSubscription (boolean).
3. You can create a free cluster with Database name you choose in DATABASE_NAME in `.env`
4. You will also need to create a Collection from a name you choose in DATABASE_COLLECTION_NAME in `.env`
5. It's needed a Mongo DB Connection URL you can create a profile for that URL from `Database Access` tab.
6. It's also recommended to limit Network Access for certain IPs (your server machine) in `Network Access` tab.


## Stripe Configuration

1. Firstly you should get a Stripe API Key from "Developers" Tab.
2. You can generate a Stripe Restricted Key with the needed permissions (e.g view only)
3. You probably need to change Stripe API version (default one is from 2019), go to latest.