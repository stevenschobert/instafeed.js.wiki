# Adding Instafeed.js to your web page

Here's how to quickly add instafeed.js to your web page. This guide assumes:

 - You have your [Facebook app](Managing-Access-Tokens) already, 
 - That you're using [Instagram Token Agent](https://github.com/companionstudio/instagram-token-agent) and its simple script include

## Simple HTML: 

Add your `Instagram Token Agent's` script tag to your page:

```html
<script src='https://(your-token-app-name).herokuapp.com/token.js'></script>
```

Copy `instafeed.min.js` to your web server, and include a script tag in your page, below the token agent script.

```html
<script src="path/to/instafeed.min.js"></script>
```

Call Instafeed with your access token:

```html
<script type="text/javascript">
    var feed = new Instafeed({
      accessToken: InstagramToken
    });
    feed.run();
</script>

<div id="instafeed"></div>
```

That's it! The most recent of your posted media will be displayed inside the `#instafeed` div.

## NPM/Bower:

_@TODO: Instructions for other JS package managers, CDNs etc_

**Next: [Customizing with options](Options-Reference)**