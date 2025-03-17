# Environment (.env) Configuration

## General Settings

- **`SUBSCRIPTION_NAME`**: Your Subscription Name used in bot messages.

- **`CHECK_HOURS`**: Time in hours that the function should run for checking subscription status.<br><br>


> ⚠️ This commands above only apply if you're running Stripe Cord V2.

- **`DEFAULT_LANGUAGE`**: Controls the language of the messages. The default is `en`, corresponding to `config/lang/en.js`.

- **`CHECK_STATUS`**: Controls whether roles are revoked when subscriptions are marked as `past_due` or any non-active status.

- **`SAFETY_CHECK_ENABLED`**: Enables or disables the safety check to remove roles from users not found in the database.

---

### Optional Command Names

Command names can be customized via `.env` variables.

- **`COMMAND_NAME_LINK`**: The name of the command used to link a user’s email.

- **`COMMAND_NAME_STATUS`**: The name of the command used by admins to check a specific user subscription status.

- **`COMMAND_NAME_ADMIN_LINK`**: The name of the command used by admins to force link a user’s email.

- **`COMMAND_NAME_ADMIN_DROP`**: The name of the command used by admins to delete users for the DB.

- **`COMMAND_NAME_ADMIN_SYNC`**: The name of the command used by admins to force sync (permsCheck / and safetyCheck if enabled).<br><br>

> ⚠️ This commands above only apply if you're running Stripe Cord V2.

- **`COMMAND_NAME_UNLINK`**: Customizes the name of the `/unlink` command.
  
- **`COMMAND_NAME_BUTTON`**: Sends an embed message with buttons to easily link or manage subscriptions.

- **`COMMAND_NAME_ADMIN_INACTIVITY`**: Customizes the command that removes inactive users from the database.

---

### MongoDB Configuration

- **`DATABASE_URL`**: Your MongoDB URL (e.g., `mongodb+srv://user:password@cluster.mongodb.net`).

- **`DATABASE_NAME`**: Your database name.

- **`DATABASE_COLLECTION_NAME`**: Your sub-category database name (also known as the collection name).

---

### Stripe Configuration

- **`STRIPE_API_KEY`**: Your Stripe API Key.

- **`STRIPE_PAYMENT_LINK`**: Payment link for users to subscribe.

- **`STRIPE_PORTAL_LINK`**: Portal/User dashboard link for users to manage their subscriptions.

---

### Discord (Bot, Roles, Logs) Configuration

- **`DISCORD_CLIENT_TOKEN`**: Your Discord Bot's token. [Check here where to get it](https://discord.com/developers/applications).

- **`CLIENT_ID`**: Your Discord bot's ID.

- **`GUILD_ID`**: The ID of the Discord guild where the bot operates.

- **`LOGS_CHANNEL_ID`**: The channel ID in your Discord guild where the bot sends logs (successful email links and canceled subscriptions).

- **`PAYING_ROLE_ID`**: The role ID assigned to users with an active subscription.

---

## config/plans.js File

> ⚠️ This system only applies if you're running Stripe Cord V2.

The `plans.js` file only needs to be configured if there is more than one role/plan available in your configuration.

Example configuration
```js
    planRoles: {
         'price_1AbCdEfGhIjKlMnOpQrStUvW': '123456789012345678', // Basic Tier
         'price_2BcDeFgHiJkLmNoPqRsTuVwX': '234567890123456789', // Premium Tier
         'price_3CdEfGhIjKlMnOpQrStUvWx': '345678901234567890'  // Enterprise Tier
    }
```

## config/lang/en.js File

> ⚠️ This system only applies if you're running Stripe Cord V2.

The `en.js` file only needs to be configured if you want to change the text messages sent by the bot.
If you will add another language please create another file with your country language code and make a PR.

> Don't change the name of the {} and ${} variables, it will break the code.






## Enviroment (.env) Configuration

1. As said, you need to change the default enviroment file to .env (default is .env.example)

`SUBSCRIPTION_NAME`: Your Subscription Name to use in some Messages of the Bot.

`DISCORD_CLIENT_TOKEN:` Your Discord Bot's token [Check here where to get it](https://discord.com/developers/applications).

`DATABASE_URL:` Your Mongo DB URL (something like this: mongodb+srv://user:password@cluster.mongodb.net).

`DABASE_NAME`: Your database name.

`DATABASE_COLLECTION_NAME`: Your sub category database name, known as collection name.

`CHECK_HOURS`: Time in hours that the function check should be activated.

DEFAULT_LANGUAGE: Controls the language of the messages, default is en, corresponds to config/lang/en.js.
CHECK_STATUS: Controls whether roles are revoked when subscriptions are marked as past_due or any non-active status.
SAFETY_CHECK_ENABLED: Enable or disable safety check to remove roles from users not in database.

Optional Command Names
Commands' names can now be optional configured via .env variables.

COMMAND_NAME_UNLINK: Allows customization of the /unlink command name.
COMMAND_NAME_BUTTON: Sends an embed message with buttons to customers easily link or manage their subscriptions.
COMMAND_NAME_ADMIN_INACTIVITY: Run a function to remove inactive users from the database.
`COMMAND_NAME_STATUS`: Name of the administration verification command user status should be called.
`COMMAND_NAME_LINK`: Name of the user link/email command should be called.
`COMMAND_NAME_ADMIN_LINK`: Name of the admin force link/email command should be called.

`STRIPE_API_KEY`: API Key from Stripe.

`STRIPE_PAYMENT_LINK`: Payment Link that users should use to get a subscription.
`STRIPE_PORTAL_LINK`: Portal/User Dashboard Link that users should use to go to the configuration portal of the subscriptions.

`PAYING_ROLE_ID`: Role id that should be given to the user that has an active subscription.

`GUILD_ID`: Guild id that the bot should work.

`CLIENT_ID`: Discord bot id. (id of the bot itself)

`LOGS_CHANNEL_ID`: Channel Id in the guild id provided for the bot sends logs (sucessfull e-mail links and cancelled subscriptions).

 config/plans.js File

Plans file only needs to be configured if there are more than one role/plan available in your configuration.