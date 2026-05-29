# Environment (.env) Configuration

## General Settings ⚙️

- `SUBSCRIPTION_NAME`: Your Subscription Name used in bot messages.
- `CHECK_HOURS`: Time in hours that the function should run for checking subscription status.<br><br>


> ⚠️ This settings below only apply if you're running Stripe Cord V2.

- `DEFAULT_LANGUAGE`: Controls the language of the messages. Default, `en` — corresponding to `config/lang/en.js`.
- `CHECK_STATUS`: Controls whether roles are revoked when subscriptions are marked as `past_due` or any non-active.
- `SAFETY_CHECK_ENABLED`: Enables or disables the safety check to remove roles from users not found in the database.

---

### Optional Command Names 🔧

Command names can be customized via `.env` variables.

- `COMMAND_NAME_LINK`: The name of the command used to link a user’s email.
- `COMMAND_NAME_STATUS`: The name of the command used by admins to check a specific user subscription status.
- `COMMAND_NAME_ADMIN_LINK`: The name of the command used by admins to force link a user’s email.
- `COMMAND_NAME_ADMIN_DROP`: The name of the command used by admins to delete users for the DB.
- `COMMAND_NAME_ADMIN_SYNC`: The name of the command used by admins to force sync checks.<br><br>

> ⚠️ This commands below only apply if you're running Stripe Cord V2.

- `COMMAND_NAME_UNLINK`: Customizes the name of the `/unlink` command.
- `COMMAND_NAME_BUTTON`: Sends an embed message with buttons to easily link or manage subscriptions.
- `COMMAND_NAME_ADMIN_INACTIVITY`: Customizes the command that removes inactive users from the database.

---

## MongoDB Configuration 🗄️

- `DATABASE_URL`: Your MongoDB URL (e.g., `mongodb+srv://user:password@cluster.mongodb.net`).
- `DATABASE_NAME`: Your database name.
- `DATABASE_COLLECTION_NAME`: Your sub-category database name (also known as the collection name).

---

## Stripe Configuration 💳

- `STRIPE_API_KEY`: Your Stripe API Key.
- `STRIPE_PAYMENT_LINK`: Payment link for users to subscribe.
- `STRIPE_PORTAL_LINK`: Portal/User dashboard link for users to manage their subscriptions.

---

## Discord Configuration 💬

- `DISCORD_CLIENT_TOKEN`: Your Discord Bot's token. [Check here where to get it](https://discord.com/developers/applications).

- `CLIENT_ID`: Your Discord bot's ID.
- `GUILD_ID`: The ID of the Discord guild where the bot operates.
- `LOGS_CHANNEL_ID`: The channel ID in your Discord guild where the bot sends admin logs.
- `PAYING_ROLE_ID`: Role ID assigned to users with an active subscription, if you only have one role to assign (LEGACY).

---

## Multiple Roles/Plans Support 🎭

> ⚠️ This system only applies if you're running Stripe Cord V2.

The `plans.js` file only needs to be configured if there is more than one role/plan available in your configuration.

**Example configuration**:
```js
    planRoles: {
         'price_1AbCdEfGhIjKlMnOpQrStUvW': '123456789012345678', // Basic Tier
         'price_2BcDeFgHiJkLmNoPqRsTuVwX': '234567890123456789', // Premium Tier
         'price_3CdEfGhIjKlMnOpQrStUvWx': '345678901234567890'  // Enterprise Tier
    }
```

## Sync modes (`SYNC_MODE`), only works in v3 branch!

Choose how subscription changes reach Discord roles via the `SYNC_MODE` environment variable:

| Mode | Behaviour |
|------|-----------|
| `webhook` | Instant updates driven by Stripe events only. No periodic cron. |
| `cron` | Legacy v2 behaviour: full database sweep every `CHECK_HOURS`. |
| `both` | **Recommended.** Webhooks for instant updates **+** cron as a safe guard. |

**Webhook setup:**

1. Set `SYNC_MODE` to `webhook` or `both`.
2. In your Stripe Dashboard go to **Developers > Webhooks**, add an endpoint pointing to `http(s)://<your-host>:<WEBHOOK_PORT>/webhook`.
3. Subscribe the endpoint to the `customer.subscription.*` and `invoice.*` events.
4. Copy the endpoint's **signing secret** (`whsec_...`) into `STRIPE_WEBHOOK_SECRET`.
5. Set `WEBHOOK_PORT` (default `3000`) and make sure it is reachable from Stripe (directly or behind a reverse proxy / tunnel).

> [!NOTE]
> Webhooks only act on customers already linked in the database. New members must run `/link` once; from then on their roles update automatically.
> **Hosting:** webhook mode needs an inbound HTTP port reachable by Stripe. On platforms that only expose bots without a public port (e.g. Discloud's `bot` type), either expose `WEBHOOK_PORT` / use a tunnel, or run `SYNC_MODE="cron"`. A `/health` endpoint is available for uptime checks.

## Language and Text files 🌐

> ⚠️ This system only applies if you're running Stripe Cord V2.

The `en.js` file only needs to be configured if you want to change the text messages sent by the bot.
If you will add another language please create another file with your country language code and make a PR.

> Don't change the name of the {} and ${} variables, it will break the code.