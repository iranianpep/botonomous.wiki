Depending on the way that the framework interacts with Slack the right configurations need to be set in `src/Slackbot/Config.php`. Currently, the following methods are supported:
* Slash Commands
* Events API

### Slash Command Configurations
If you have chosen [Slash Commands](https://api.slack.com/slash-commands) to create your application you need to set the following configurations:
* `listenerType` -> `slashCommand`
* `response` -> `slashCommand`
* `verificationToken` -> This can be found at `https://api.slack.com/apps/YOUR_APP_ID_GOES_HERE/general`

### Events API Configurations
* `listenerType` -> `slashCommand`
* `response` -> `slack`
* `verificationToken` -> This can be found at `https://api.slack.com/apps/YOUR_APP_ID_GOES_HERE/general`
* `clientId` -> This can be found at `https://api.slack.com/apps/YOUR_APP_ID_GOES_HERE/general`
* `clientSecret` -> This can be found at `https://api.slack.com/apps/YOUR_APP_ID_GOES_HERE/general`
* `apiAppId` -> This can be found in the this URL: `https://api.slack.com/apps/YOUR_APP_ID_GOES_HERE/general`
* `apiToken` -> This can be found at `https://api.slack.com/apps/YOUR_APP_ID_GOES_HERE/oauth`