## Introduction: Sign in with Slack, Api

Sign in with Slack, let the user sign in using the Slack. Slack apply the Oauth application approval method for secure and simplify login user to web, mobile app, website, or service.

###Oauth flow

![Oauth flow](https://a.slack-edge.com/bfaba/img/api/slack_oauth_flow_diagram@2x.png)

### Token Negotiation

- User click the `Sign in with Slack` button
- User arrives via `slack.com/oauth/authorize?client_id=CLIENT_ID&scope=identity.basic`
 - For approved user, the url will redirect app.
 - Otherwise approved the app first.
- From redirect url the `code` parameter is accessed.
- Server use `code` parameter to access token.
- Server use token to request user and team details `slack.com/api/users.identity?token=awarded_token`

### Fundamental

- Required parameter:
 - Client_Id: User will get client id after approval of the app.
 - Client_Secret: User will get client secret after approval of the app.

- Url
 - Authorization url:
   - https://slack.com/oauth/authorize?scope=identity.basic&client_id=your_client_id"; 
    - https://slack.com/oauth/authorize?scope=identity.basic,identity.email,identity.avatar&client_id=your_client_id";

 - Base url:
   - https://slack.com/

- To access token:
 - method:  GET
 - url: https://slack.com/api/oauth.access?client_id=CLIENT_ID&client_secret=CLIENT_SECRET&code=XXYYZZ

- Response:


        {
          "ok": true,
          "user": {
            "name": "Sonny Whether",
            "id": "U0G9QF9C6"
          },
          "team": {
            "id": "T0G9PQBBK"
          }
        }

###Webview implementation:

###References
- [Sign in with Slack](https://api.slack.com/docs/sign-in-with-slack)
