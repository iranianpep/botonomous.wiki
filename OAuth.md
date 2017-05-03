If your bot is going to be published and used by other teams publicly you need to use [OAuth](https://api.slack.com/docs/oauth). To handle OAuth functionalities use a class called `src/Botonomous/OAuth.php`.

### Add to Slack button
In order to generate an [Add to Slack](https://api.slack.com/docs/slack-button) button use this:

```
$addButtonHtml = (new OAuth())->generateAddButton();
```