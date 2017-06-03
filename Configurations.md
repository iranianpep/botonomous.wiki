|   Name    | Type | Required | Description |
|:----------|:-----|:---------|:------------|
| timezone | string | Yes | Time zone of the framework. Default value: `Australia/Melbourne` |
| oAuthToken | string | Yes | OAuth Access Token |
| botUserToken | string | No | Bot User OAuth Access Token |
| botUserId | string | Yes | Bot id |
| botUsername | string | No | Bot username |
| verificationToken | string | Yes | The token to verify that the requests come from Slack. It can be found at [here](https://api.slack.com/apps) |
| logger | array | No | Includes logger configurations: 
|   Name    | Type | Required | Description |
|:----------|:-----|:---------|:------------|
|-|-|-|-|
|
| logFile | string | No | Log file name |
| iconURL | string | No | Bot image URL |
| asUser | boolean | No | Whether the bot responds as a user or not |
| defaultCommand | string | Yes | Default command if no command has been specified in the message |
| commandPrefix | string | Yes | Command prefix. Default value: `/` |
| listener | string | Yes | Type of the listener for Slack requests. Possible values: `slashCommand`, `event`. Find more at [here](https://github.com/iranianpep/botonomous/wiki/Listener-Types) |
| clientId | string | Yes | App credential: client id - This is required for Event listeners and can be found [here](https://api.slack.com/apps) |
| clientSecret | string | Yes | App credential: client secret - This is required for Event listeners and can be found at https://api.slack.com/apps |
| scopes | array | Yes | App credential: permission scopes - This is required for Event listeners and can be found at https://api.slack.com/apps |
| appId | string | Yes | The unique identifier for the application. This is required for Event listeners and can be found at https://api.slack.com/apps and your app url |
| accessControlEnabled | boolean | Yes | Whether access control is enabled or not |