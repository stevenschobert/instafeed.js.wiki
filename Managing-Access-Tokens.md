The Instagram Basic Display API requires access tokens be refreshed at least every 60 days. **You can't create a token and paste it into your Instafeed option anymore** - it will stop working when the token expires. Instafeed.js needs to be paired with a service which will keep your access token fresh. There are various ways to do this, depending on your skill level and environment.

## Instagram Token Agent

A free, set-and-forget option is [Instagram Token Agent](https://github.com/companionstudio/instagram-token-agent), an app which can be deployed to the Heroku hosting platform with a couple of clicks.

You'll also need to set up a Facebook app to get your initial access token:

- Follow steps 1 - 3 here: [Facebook Basic Display API guide](https://developers.facebook.com/docs/instagram-basic-display-api/getting-started)
- Use the [User Token Generator](https://developers.facebook.com/docs/instagram-basic-display-api/overview#user-token-generator) to create a starting access token.
- Deploy the [Instagram Token Agent](https://github.com/companionstudio/instagram-token-agent) app, providing the starting token
- Follow the token agent's instructions to make the token value available to Instafeed.js in your website.


**Next: [Adding Instafeed.js to your web page](Basic-Usage)**