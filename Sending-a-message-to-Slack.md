Send a message to Slack (make sure response is set to slack in the config):
```
$slackbot = new Slackbot();
$slackbot->getSender()->send('#general', 'Hello Slack!');
```