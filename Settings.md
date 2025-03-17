# Environment (.env) Configuration

## General Settings ⚙️

- **`SUBSCRIPTION_NAME`**: Your Subscription Name used in bot messages.

- **`CHECK_HOURS`**: Time in hours that the function should run for checking subscription status.<br><br>


> ⚠️ This settings above only apply if you're running Stripe Cord V2.

- **`DEFAULT_LANGUAGE`**: Controls the language of the messages. Default, `en` — corresponding to `config/lang/en.js`.

- **`CHECK_STATUS`**: Controls whether roles are revoked when subscriptions are marked as `past_due` or any non-active.

- **`SAFETY_CHECK_ENABLED`**: Enables or disables the safety check to remove roles from users not found in the database.

---

### Optional Command Names 🔧

Command names can be customized via `.env` variables.

- **`COMMAND_NAME_LINK`**: The name of the command used to link a user’s email.

- **`COMMAND_NAME_STATUS`**: The name of the command used by admins to check a specific user subscription status.

- **`COMMAND_NAME_ADMIN_LINK`**: The name of the command used by admins to force link a user’s email.

- **`COMMAND_NAME_ADMIN_DROP`**: The name of the command used by admins to delete users for the DB.

- **`COMMAND_NAME_ADMIN_SYNC`**: The name of the command used by admins to force sync checks.<br><br>

> ⚠️ This commands above only apply if you're running Stripe Cord V2.

- **`COMMAND_NAME_UNLINK`**: Customizes the name of the `/unlink` command.
  
- **`COMMAND_NAME_BUTTON`**: Sends an embed message with buttons to easily link or manage subscriptions.

- **`COMMAND_NAME_ADMIN_INACTIVITY`**: Customizes the command that removes inactive users from the database.

---

## MongoDB Configuration 🗄️

- **`DATABASE_URL`**: Your MongoDB URL (e.g., `mongodb+srv://user:password@cluster.mongodb.net`).

- **`DATABASE_NAME`**: Your database name.

- **`DATABASE_COLLECTION_NAME`**: Your sub-category database name (also known as the collection name).

---

## Stripe Configuration 💳

- **`STRIPE_API_KEY`**: Your Stripe API Key.

- **`STRIPE_PAYMENT_LINK`**: Payment link for users to subscribe.

- **`STRIPE_PORTAL_LINK`**: Portal/User dashboard link for users to manage their subscriptions.

---

## Discord Configuration 💬

- **`DISCORD_CLIENT_TOKEN`**: Your Discord Bot's token. [Check here where to get it](https://discord.com/developers/applications).

- **`CLIENT_ID`**: Your Discord bot's ID.

- **`GUILD_ID`**: The ID of the Discord guild where the bot operates.

- **`LOGS_CHANNEL_ID`**: The channel ID in your Discord guild where the bot sends admin logs.

- **`PAYING_ROLE_ID`**: Role ID assigned to users with an active subscription, if you only have one role to assign (LEGACY).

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

## Language and Text files 🌐

> ⚠️ This system only applies if you're running Stripe Cord V2.

The `en.js` file only needs to be configured if you want to change the text messages sent by the bot.
If you will add another language please create another file with your country language code and make a PR.

> Don't change the name of the {} and ${} variables, it will break the code.