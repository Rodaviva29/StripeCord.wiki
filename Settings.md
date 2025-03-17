## Enviroment (.env) Configuration

1. As said, you need to change the default enviroment file to .env (default is .env.example)

`SUBSCRIPTION_NAME`: Your Subscription Name to use in some Messages of the Bot.

`DISCORD_CLIENT_TOKEN:` Your Discord Bot's token [Check here where to get it](https://discord.com/developers/applications).

`DATABASE_URL:` Your Mongo DB URL (something like this: mongodb+srv://user:password@cluster.mongodb.net).

`DABASE_NAME`: Your database name.

`DATABASE_COLLECTION_NAME`: Your sub category database name, known as collection name.

`CHECK_HOURS`: Time in hours that the function check should be activated.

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