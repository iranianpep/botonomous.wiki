Depending on the way that the framework interacts with Slack the right configurations need to be set in `src/Slackbot/Config.php`. Currently, the following methods are supported:
* Webhook
* Slash Command
* Events API

### Outgoing Webhook Configurations
If you have chosen [webhooks](https://api.slack.com/custom-integrations/outgoing-webhooks) to create your application you need to set the following configurations:
* listenerType -> `webhook`

### Slash Command Configurations

### Events API Configurations
