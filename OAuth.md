If your bot is going to be published and used in other teams publicly you need to use [OAuth](https://api.slack.com/docs/oauth). There is a class called `src/Slackbot/OAuth.php` to handle OAuth functionalities.

### Add to Slack button
In order to generate an [Add to Slack](https://api.slack.com/docs/slack-button) button use this:

```
$oAuth = new OAuth();
$addButtonHtml = $oAuth->generateAddButton();
```