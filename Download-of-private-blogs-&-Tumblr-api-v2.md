Newly registered applications using the version 2 api are rate limited to 250 requests per hour, and 5,000 requests per day. I've applied for rate limit removal, but it looks like they won't so it, which isn't too surprising. There might still be the option to login via the webpage, parse everything and use the cookies for authentication since the webpage itself is probably not limited in anyway, but it that's probably too much work for me right now.

Another option is that everyone who needs private blog downloads can at least register their own application. Then you can have the 5000 requests/day for you alone and won't have to share it with other people. 

# How to register your application and modify TumblThree
If you create a tumblr.com account, under _account -> settings -> apps_ you can register your own developed application at the bottom. Enter everything as you want, but make sure the _default Callback url_ ends with _tumblthree_. It can be a random url which does not have to exist, like _http://www.tumblrxzy.com/tumblthree_. You get a OAuth consumer key and a OAuth consumer secret. Note down those three things, the consumer secret, the consumer key and the callback url.

You must have opened TumblThree at least once. It will have written its settings to _C:\Users\"Username"\AppData\Local\TumblThree_, where _username_ is your windows account name. Open the _Settings\Settings.xml_ when TumblThree is not running, otherwise it will overwrite your changes.

Change these settings:
* ApiKey == OAuth consumer key
* SecretKey == OAuth consumer secret
* OAuthCallbackUrl == Default callback url

and save the file. Now TumblThree is basically your developed app and you can register it via the Settings window. After entering your tumblr account credentials, you should have your registered application popping up under _My Apps_ in your tumblr.com account.