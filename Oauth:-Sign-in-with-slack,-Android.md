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
 - Code: User will get this from redirect url.

- Url
 - Authorization url:
   - https://slack.com/oauth/authorize?scope=identity.basic&client_id=your_client_id 
    - https://slack.com/oauth/authorize?scope=identity.basic,identity.email,identity.avatar&client_id=your_client_id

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

At `onCreate` method, load the auth url: `webView.loadUrl('Authorize url')`

Inside `shouldOverrideUrlLoading`:

        @Override
        public boolean shouldOverrideUrlLoading(WebView view, String url) {
            if (url.startsWith("http://localhost:8000/")) {

                UrlQuerySanitizer urlQuerySanitizer = new UrlQuerySanitizer(url);
                String codeParams = urlQuerySanitizer.getValue("code");
                Log.e(TAG, "shouldOverrideUrlLoading: " + codeParams);
                // use api call here
                return true;
            } else {
                view.loadUrl(url);
                return true;
            }
        }

To access token, our service will be:
        
        public interface LoginService {
            @GET("api/oauth.access")
            Call<LoginResponse> loginUser(@QueryMap HashMap<String, String> params);
        }

Use LoginApiClient:

    public class LoginApiClient {
        private static LoginService loginService;

        public static LoginService getLoginService() {
            Retrofit retrofitClient = new Retrofit.Builder()
                .baseUrl("base url")
                .addConverterFactory(GsonConverterFactory.create())
                .build();
            loginService = retrofitClient.create(LoginService.class);
            return loginService;
        }
    }

Make the api call, create pojo class of json response:

        final LoginService loginService = LoginApiClient.getLoginService();
        HashMap<String, String> urlParameter = new HashMap<>();
        urlParameter.put("client_id", s"et_client_id_here");
        urlParameter.put("client_secret", "set_client_secret_here");
        urlParameter.put("code", "codeParamObtainedFromRedirectUrl");
        Call<LoginResponse> call = loginService.loginUser(urlParameter);
        call.enqueue(new Callback<LoginResponse>() {
            @Override
            public void onResponse(Call<LoginResponse> call, Response<LoginResponse> response) {
                if (response.isSuccessful()){
                    LoginResponse result = response.body();
                    if (result.getAccessToken() != null){
                    // save token and move to next activity    
                    }
                }else {
                    Snackbar.make(findViewById(android.R.id.content), response.message(), Snackbar.LENGTH_LONG).show();
                }
            }

            @Override
            public void onFailure(Call<LoginResponse> call, Throwable t) {
                loginPresenter.onNetworkError();
            }
        });


Pojo class for Json Response:

    public class LoginResponse {
        @SerializedName("ok")
        @Expose
        private Boolean ok;
        @SerializedName("access_token")
        @Expose
        private String accessToken;
        @SerializedName("scope")
        @Expose
        private String scope;
        @SerializedName("user")
        @Expose
        private User user;
        @SerializedName("team")
        @Expose
        private Team team;

        public Boolean getOk() {
            return ok;
        }

        public void setOk(Boolean ok) {
            this.ok = ok;
        }

        public String getAccessToken() {
            return accessToken;
        }

        public void setAccessToken(String accessToken) {
            this.accessToken = accessToken;
        }

         public String getScope() {
            return scope;
         }

         public void setScope(String scope) {
            this.scope = scope;
        }

         public User getUser() {
            return user;
        }

        public void setUser(User user) {
            this.user = user;
        }

        public Team getTeam() {
            return team;
        }

        public void setTeam(Team team) {
            this.team = team;
        }

    }
###References
- [Sign in with Slack](https://api.slack.com/docs/sign-in-with-slack)
