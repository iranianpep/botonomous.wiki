Send a message to Slack (make sure response is set to `slack` in the config):
```
(new Slackbot())->getSender()->send('#general', 'Hello Slack!');
```