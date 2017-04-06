|   Name    | Type | Required | Description |
|:----------|:-----|:---------|:------------|
| baseUrl | string | Yes | Base URL for the listener. value: `http://localhost:8888` |
| timezone | string | Yes | Time zone of the framework. Default value: `Australia/Melbourne` |
| accessToken | string | Yes | Your access key which can be found at Custom Integrations -> Bots -> Edit configuration ([here](https://codejetter.slack.com/apps/manage/custom-integrations)). This is required for outgoing webhook listeners |
| channel | string | No | Default channel if no channel is specified in `send` function. Default value: `#general` |
| botUserId | string | No | Bot id |
| botUsername | string | No | Bot username |
| verificationToken | string | Yes |Slack verification token which can be found at Custom Integrations settings. This is required for outgoing webhook and event listeners. This also can be used for slash commands as well. For Event listeners and can be found at [here](https://api.slack.com/apps) |
| chatLogging | boolean | Yes | If `true`, all the conversations are logged in a simple text file |
| tmpFolderName | string | Yes | Temporary folder for the log file |
| chatLoggingFileName | Yes | string | Log file name |
| iconURL | string | Yes | Bot image URL |
| asUser | boolean | Yes | Whether the bot responds as a user or not |
| response | string | Yes | Response type. Possible values: `slack`, `json`, `slashCommand` |
| defaultCommand | string | Yes | Default command if no command has been specified in the message |
| commandPrefix | string | Yes | Command prefix. Default value: `/` |
| noCommandMessage | string | Yes | Message in case no command found in the message |
| unknownCommandMessage | string | Yes | Message in case the command in the message is unknown |
| confirmReceivedMessage | string | Yes | Message in case a message is received by the bot |
| listenerType | string | Yes | Type of the listener for Slack requests. Possible values: `webhook`, `event`. Find more at [here](https://github.com/iranianpep/slackbot/wiki/Listener-Types) |
| clientId | string | Yes | App credential: client id - This is required for Event listeners and can be found at https://api.slack.com/apps |
| clientSecret | string | Yes | App credential: client secret - This is required for Event listeners and can be found at https://api.slack.com/apps |
| scopes | array | Yes | App credential: permission scopes - This is required for Event listeners and can be found at https://api.slack.com/apps |
| apiAppId | string | Yes | The unique identifier for the application. This is required for Event listeners and can be found at https://api.slack.com/apps and your app url |
| respondOk | boolean | Yes | Whether the bot responds with `200 OK` on receiving a request from Slack or not. Must be `true` all the time except for testing |