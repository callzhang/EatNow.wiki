## Intro
We want to share restaurants to Wechat, iMessenger and Facebook messenger, but each platform has different constraints, this doc describes the differences and try to figure out a better solution.
## UIActivityViewController
It's very easy to share links, images and text with UIActivityViewController. The iOS has integrated Facebook, twitter, Sina weibo, as long as you enter accounts on iPhone settings, and then you pass the urls, images or text to UIActivityViewController, the sharing is done. But it cannot meet our requirements.
## Requirements
Share a text, image and a deep link that when a user click our sharing, it can show the restaurant on our app or download our app from App Store. 
## Wechat issues
1. When we use custom url scheme to share the restaurant, it can not link back to our app since Wechat disables custom url scheme for security reason. 
2. We cannot link user to AppStore when a user does not install our app.

## Facebook messenger issue

1. Facebook messenger does not allow pre-fill text( Facebook policy(https://developers.facebook.com/policy/#control), we cannot share the text by default.
2. Facebook messenger does not allow to share image and url together, it parse url content to generate the share message instead. Therefore, we cannot share useful information to messenger.

## What we want the we api done
1. We need a website to display restaurants' information. When we sharing, we share an URL to represent a restaurant. e.g. (http://eatnow.cc/restaurant/xxxx) .
2. The web page should be compatible with Facebook messenger that it can generate the share information.
3. The web page should return App Links[http://applinks.org/] information, when user open it in safari, it can return to our app.
4. We need an server api to get restaurant json by restaurant id.